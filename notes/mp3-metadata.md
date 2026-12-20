# MP3 metadata stored in the SQLite database

Code analysis (not verified on a real `files.db`): which metadata of an `.mp3` file end up in the minidlna database.

## Flow

1. [scanner.c](../scanner.c) calls `GetAudioMetadata()` in [metadata.c](../metadata.c) (~line 298).
2. `readtags()` ([tagutils/tagutils.c](../tagutils/tagutils.c)) reads:
   - the ID3 tags with libid3tag in [tagutils/tagutils-mp3.c](../tagutils/tagutils-mp3.c) (`_get_mp3tags`);
   - the technical information with a hand-written MPEG header parser (same file, `_get_mp3fileinfo`).
3. `GetAudioMetadata()` does the INSERT into `DETAILS` (metadata.c ~line 482); then scanner.c inserts the row into `OBJECTS`.

## `DETAILS` columns set for an MP3

| Column | Origin |
|---|---|
| `PATH` | Full path of the file |
| `SIZE` | Size in bytes (`st_size`) |
| `TIMESTAMP` | File modification time (`st_mtime`) |
| `DURATION` | String `H:MM:SS.mmm`. From `TLEN`; if missing, computed from the frame count (Xing/VBR header) or from size / bitrate |
| `CHANNELS` | 1 or 2, from the MPEG header |
| `BITRATE` | Bit/s (`bitrate*1000`), from the MPEG header |
| `SAMPLERATE` | From the MPEG header |
| `DATE` | `TDRC` (year only), stored as `YYYY-01-01` (month and day are lost) |
| `TITLE` | `TIT2`; if missing or empty, file name without extension |
| `CREATOR` | First non-empty role among `TPE1` (artist), track artist, album artist, band (`TPE2`), conductor (`TPE3`), composer (`TCOM`) |
| `ARTIST` | Same as `CREATOR`, except when `CREATOR` comes from the artist role (`TPE1`, or the composite `TPE2 - TPE3` if `TPE1` is missing) and `TPE2` (band/album artist) exists: then `ARTIST` = `TPE2` (used by the virtual containers, see [id3-to-didl-mapping.md](id3-to-didl-mapping.md)) |
| `ALBUM` | `TALB` |
| `GENRE` | `TCON`; numeric values (`(13)`, `13`) are translated with the Winamp genre table |
| `COMMENT` | `COMM` |
| `DISC` | `TPOS`, only the part before `/` |
| `TRACK` | `TRCK`, only the part before `/` |
| `DLNA_PN` | Always `"MP3"` |
| `MIME` | `audio/mpeg` |
| `ALBUM_ART` | ID of a row of the `ALBUM_ART` table |

`RESOLUTION`, `THUMBNAIL`, `ROTATION` are not used for audio.

## Other stored data

- **Cover art**: if there is a JPEG `APIC` frame, the image is extracted into `art_cache/`; otherwise `find_album_art()` ([albumart.c](../albumart.c)) looks for a cover file in the directory. Only the ID goes into `DETAILS`; the path is in the `ALBUM_ART` table.
- **`OBJECTS`**: each file gets an `item.audioItem.musicTrack` entry with `NAME` = file name without extension, in the folder branch (`64$…`) and in the virtual Artist / Album / Genre / All Music containers (via `REF_ID`).

## Read but NOT stored

`TCOM` and `TPE3` (only as a fallback for `CREATOR`), `TIT1` (grouping), `TBPM`, `TCMP` (compilation), total tracks/discs (the part after `/`), tag version. MusicBrainz tags are not read by the MP3 parser.

## Details to remember

- **Escaping**: title, artist, album, genre and comment go through `escape_tag()` ([utils.c](../utils.c)): `&`, `<`, `>`, `"` are stored already in XML form (the DB contains `&amp;amp;` for an `&`; one more escape is applied in the SOAP response).
- **"Various Artists"**: an artist name longer than 48 characters is replaced with `"Various Artists"`.
- The MP3 type is recognized only by the `.mp3` extension.
- `TITLE`, `CREATOR`, `ARTIST`, `ALBUM`, `GENRE` have `COLLATE NOCASE` (schema in [scanner_sqlite.h](../scanner_sqlite.h)).

Check on a real DB: `sqlite3 files.db "select * from DETAILS where MIME='audio/mpeg' limit 5"`.
