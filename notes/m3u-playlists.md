# M3U (and PLS) playlists — how the code handles them

Audio only: playlists appear under the `MUSIC_PLIST_ID` container (`1$F`, "Playlists") in [scanner.h](../scanner.h). There are no video/image playlists (`VIDEO_PLIST_ID`/`IMAGE_PLIST_ID` are defined but never populated).

## Two-phase pipeline

1. **Registration** (`insert_playlist()`, [playlist.c](../playlist.c)) — called by `insert_file()` in [scanner.c](../scanner.c) when `is_playlist()` ([utils.c](../utils.c): `.m3u`/`.pls` extension) → `TYPE_PLAYLIST`.
   - Does a first parsing pass only to **count** the entries (`ITEMS`) and to reject "bad" files (non-printable characters → return 2).
   - Container name = the `#PLAYLIST:<title>` of the extended M3U, if present and non-empty (read by `plist_get_title()` in [tagutils-plist.c](../tagutils/tagutils-plist.c), with `escape_tag()`); otherwise the file name without extension (and always for `.pls`). If a playlist with the same name already exists → `(N)` suffix.
   - The title ends up in `PLAYLISTS.NAME` and from there in `DETAILS.TITLE`/`OBJECTS.NAME` (= `dc:title`). Playlists already indexed are not updated until the DB is rebuilt (`-R`).
   - `INSERT INTO PLAYLISTS (NAME, PATH, ITEMS, TIMESTAMP)`; `FOUND` stays 0. It does **not** create any `OBJECTS` rows yet.
2. **Resolution** (`fill_playlists()`) — run *after* the full scan (`start_scanner()`), because the tracks must already be in the DB. It processes the playlists with `ITEMS > FOUND`.
   - Creates the container `1$F$<plID hex>` (class `container.playlistContainer`, DETAILS via `GetFolderMetadata`).
   - For each entry it resolves the path → `DETAILS.ID` and inserts an object `1$F$<plID>$<track#>` with `REF_ID` = that track's object in the browse-by-folder branch (`64$...`) (same `DETAIL_ID`). So the entries are *references*, not copies.
   - Updates `PLAYLISTS.FOUND` with the number of resolved entries (entries not found are left out → `FOUND < ITEMS`, and are retried at every `fill_playlists()`).
   - Disabled with `-L` (`NO_PLAYLIST_MASK`).

## Parser ([tagutils/tagutils-plist.c](../tagutils/tagutils-plist.c))
`start_plist()` / `next_plist_track()`, a single parser `_m3u_pls_next_track()` for both m3u and pls. Static state (only one file open at a time → not reentrant).
- M3U: skips empty lines and `#` comments (so `#EXTM3U`/`#EXTINF` are ignored: **EXTINF title/duration are not used**; `#PLAYLIST:` is read separately by `plist_get_title()`, which opens the file with a local `FILE*` and stops at the first track line), skips the UTF-8 BOM, track number = progressive count of valid lines. Strips `\r\n`.
- PLS: requires `[playlist]`, reads only the `FileN=` lines (N = track number); `TitleN`/`LengthN` are ignored.
- A line whose first character is non-printable → "bad playlist" error (e.g. an M3U in UTF-16/Latin-1 with high bytes at the start of a line).

## Path resolution (`fill_playlists()`)
No `realpath` is done: the DB is searched with `DETAILS.PATH like '%<fname>'` (suffix match!).
- A name with no `/` or `\` → the playlist's directory is prepended.
- Leading backslashes are removed; if not found, `\` → `/` and retry; if still not found, the first path component is progressively dropped (`a/b/c.mp3` → `b/c.mp3` → `c.mp3`) until a match or the end.
- Optimization: if the next entry is in the same directory as the previously found one, it looks up `last_dir/basename` directly.
- Consequences: absolute/relative paths with `..` or Windows drives work "by suffix"; but same-named files in different folders can produce a wrong match (the first `ID` is taken). An entry that is already present (existing `OBJECT_ID`) is only counted.

## inotify monitor ([monitor.c](../monitor.c))
- New playlist: `insert_file()` returns 1 → `next_pl_fill = now+120s`; when the poll times out `fill_playlists()` is called (the delay lets the tracks arrive first).
- Removal (`monitor_remove_file()`): deletes the `PLAYLISTS` row, the `DETAILS` row and the `OBJECTS` of the container and its children. If a *track* is removed, `FOUND` is decremented for each of its `1$F$...` parents.
- There is no handling of the **modification** of an existing playlist: `TIMESTAMP` is only referenced in sql.c (DB migration) — to be checked whether it is needed.

## Browse/Search ([upnpsoap.c](../upnpsoap.c))
- The content of `1$F` is ordered by `d.TITLE`; the content of a playlist is ordered by `length(OBJECT_ID), OBJECT_ID` (= playlist order, because the last segment is the track number).
- For items under `1$F$...`, `upnp:originalTrackNumber` = last segment of the ID (position in the playlist), not the TRCK tag.
