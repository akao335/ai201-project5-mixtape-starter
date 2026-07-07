# Mixtape Bugfix Submission

## AI Usage

I used Claude throughout this project as a code-reading and tracing assistant, not as a bug-finder. My workflow for each bug was: read the relevant service file myself first, form a hypothesis about what looked off, then ask Claude to explain or confirm the mechanism before touching any code.

Specific ways I used it:
- **Codebase orientation:** Pasted in `models.py`, `feed_service.py`, and `streak_service.py` and asked for a summary of what each module is responsible for, and to help trace the data flow from a listening event through to a streak update.
- **Explaining suspicious code:** For Issue #5, I'd already noticed the `songs[:-1]` slice looked wrong; I asked Claude to walk through exactly what that slice does to an ordered list, which confirmed it always drops the most-recently-added song.
- **Comparing two similar code paths:** For Issue #4, I asked Claude to compare `add_to_playlist()` and `rate_song()` in `notification_service.py` side by side, which made it obvious `rate_song` was missing the `create_notification` call that `add_to_playlist` has.
- **Explaining a SQL mechanism:** For Issue #3, I asked Claude to explain what an outer join to a many-to-many association table (`song_tags`) does to row count when a song has multiple tags. That explained why "Crown Heights Anthem" (3 tags) came back 3 times while single-tag songs came back once.
- **Verification:** In every case, I ran the actual reproduction steps against my local server (via browser and curl) both before and after the fix, using real seeded IDs pulled from `flask shell`. Claude did not run these for me — I confirmed each root cause and each fix against real request/response data myself before writing it up here.

Where I had to double check Claude: it initially reasoned about the streak/feed bugs (Issues #1 and #2) in the abstract before I'd traced them myself; I did not accept those explanations as final since I chose to fix #3, #4, and #5 instead and didn't need to verify that reasoning further.

---

## Codebase Map

**`models.py`** — Defines all SQLAlchemy models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`). Notably, `User` stores `listening_streak` and `last_listened_at` directly on the row rather than in a separate history table. `playlist_entries` includes an explicit `position` column, so playlist order is not insertion order — it's whatever `position` says. `Rating` has a unique constraint on `(user_id, song_id)`, so a user can only have one rating per song (re-rating updates it rather than creating a duplicate).

**`services/streak_service.py`** — Handles listening streak updates. `record_listening_event` creates a `ListeningEvent` and calls `update_listening_streak`, which compares `today` against the user's `last_listened_at` date and increments, resets, or leaves the streak unchanged based on days elapsed.

**`services/feed_service.py`** — Two related but distinct functions: `get_friends_listening_now` (filtered to a rolling 24-hour window) and `get_activity_feed` (last N events, no time filter). Both query `ListeningEvent` rows for the current user's friends and pair each with the corresponding `Song`.

**`services/notification_service.py`** — Central notification creation (`create_notification`) plus the two actions that should trigger notifications: `add_to_playlist` (adds a song to a playlist, then notifies the song's original sharer) and `rate_song` (saves/updates a rating). Also handles reading (`get_notifications`) and marking notifications read.

**`services/search_service.py`** — `search_songs` queries `Song` by title/artist match (case-insensitive `ilike`), joined against the `song_tags` association table.

**`services/playlist_service.py`** — Playlist creation and retrieval. `get_playlist_songs` queries songs in a playlist ordered by their `position` column ascending.

**`seed_data.py`** — Populates 5 users with friendships, 25 songs with varying tag counts (0, 1, 3+ — specifically to expose the search duplication bug), 3 playlists of 5–7 songs each, listening events spanning the past 2 weeks, and one pre-existing `song_added_to_playlist` notification to use as a working reference pattern.

**Data flow — user rates a song:**
`POST /songs/<id>/rate` → `rate_song(user_id, song_id, score)` in `notification_service.py` → looks up the `Song` and `User`, checks for an existing `Rating` (upserts if found), commits. Prior to my fix, the function returned here with no notification step. After my fix, it also calls `create_notification` for the song's sharer, mirroring the pattern already used in `add_to_playlist`.

**Pattern I noticed:** Every route delegates to a service function that does the actual database work; routes themselves just handle request parsing and response formatting. Two "sibling" functions in `notification_service.py` (`add_to_playlist` and `rate_song`) are meant to follow the same notify-the-sharer pattern, but only one of them actually did — which is exactly what Issue #4 turned out to be.

---

## Root Cause Analyses

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** Called `GET /playlists/496acc40-1465-4866-9283-7df4c5fac043/songs` (the seeded "Friday Energy" playlist, which `seed_data.py` populates with 7 songs) and received back only 6 results — the most recently added song was missing.

**How I found the root cause:** Opened `services/playlist_service.py` and read `get_playlist_songs` line by line. The query itself was correct — it filters by playlist ID and orders by `position` ascending. The issue was in the return statement, not the query.

**The root cause:** The function ended with `return [song.to_dict() for song in songs[:-1]]`. Since `songs` is already ordered by `position` ascending, `songs[:-1]` (which drops the last element of a list) always drops the most-recently-added song, regardless of which song that is. This matched darius's report exactly: adding a new song didn't create a new bug, it just moved which song got silently dropped.

**My fix and side-effect check:** Changed `songs[:-1]` to `songs`, so the full ordered list is returned. Re-ran the reproduction against the same playlist and confirmed all 7 songs now come back, in correct position order. Checked `get_playlist` and `get_user_playlists` — neither calls `get_playlist_songs`, so they were unaffected by this change.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** Called `POST /songs/b786f8c1-4512-4bac-b8f4-913105ebc505/rate` (Midnight Drive, shared by nova) with kenji's user_id and a score of 5, then checked `GET /users/d866f31b-2c06-4636-b4aa-ee9337f4cf4f/notifications` (nova's notifications). The rating call succeeded and the score saved, but nova's notification list did not include anything about the rating.

**How I found the root cause:** Compared `add_to_playlist()` and `rate_song()` side by side in `services/notification_service.py`, since both are meant to notify the original sharer of an interaction. `add_to_playlist` explicitly calls `create_notification(...)` after appending the song to the playlist. `rate_song` saves or updates the `Rating` object and commits — but at no point in the function does it call `create_notification`.

**The root cause:** `rate_song` was simply missing the notification step entirely. This wasn't a logic bug in the rating itself (scores saved and upserted correctly) — it was a missing function call, an omission rather than an incorrect condition.

**My fix and side-effect check:** Added a call to `create_notification` immediately after `db.session.commit()` in `rate_song`, guarded by `if song.shared_by != user_id` so a user rating their own shared song doesn't notify themselves (mirroring the same guard already used in `add_to_playlist`). Re-ran the reproduction: nova now receives a `song_rated` notification. Confirmed the pre-seeded `song_added_to_playlist` notification still appears alongside it, and confirmed rating your own song does not generate a self-notification.

---

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it:** Called `GET /songs/search?q=Anthem` and received "Crown Heights Anthem" back 3 times as identical entries in the results array.

**How I found the root cause:** Opened `services/search_service.py` and read `search_songs`. The function joins `Song` to the `song_tags` association table with `.outerjoin(song_tags, Song.id == song_tags.c.song_id)`, but the filter only checks `Song.title` and `Song.artist` — it never filters or groups by tag. Cross-referencing `seed_data.py`, "Crown Heights Anthem" has exactly 3 tags (`rap`, `hip-hop`, `boom bap`), which matched the 3x duplication exactly, while single-tag songs came back once and untagged songs also came back once.

**The root cause:** The outer join to `song_tags` produces one result row per matching tag, not one row per song — a many-to-many join without aggregation always multiplies rows this way. The join was also unnecessary in the first place, since the function doesn't filter by tag, and `Song.to_dict()` already loads tags separately through the model's own `tags` relationship.

**My fix and side-effect check:** Removed the `.outerjoin(song_tags, ...)` clause entirely, querying `Song` directly with the same title/artist `ilike` filter. Re-ran the reproduction: "Anthem" now returns Crown Heights Anthem exactly once. Confirmed songs with zero tags (e.g. Midnight Drive) still appear in search results and still have a correctly populated `tags: []` field via the relationship in `to_dict()`.

## Commit History

![alt text](image-1.png)