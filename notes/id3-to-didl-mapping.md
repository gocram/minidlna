# ID3 (MP3) tag → DB → DIDL-Lite mapping

Full path of each tag: ID3 frame → `DETAILS` column → DIDL-Lite element. Combines [mp3-metadata.md](mp3-metadata.md) (tag → DB) and [db-to-dlna-mapping.md](db-to-dlna-mapping.md) (DB → DIDL). Code analysis, not verified with a client.

Sources: `_get_mp3tags()` in [tagutils/tagutils-mp3.c](../tagutils/tagutils-mp3.c), `GetAudioMetadata()` in [metadata.c](../metadata.c), `callback()` in [upnpsoap.c](../upnpsoap.c).

## Tag → DB → DIDL

| ID3 tag | DB column | DIDL-Lite element | Notes |
|---|---|---|---|
| `TIT2` (title) | `TITLE` | `dc:title` | If missing: file name without extension. Always emitted |
| `TPE1` (artist) | `CREATOR` (and normally `ARTIST`) | `dc:creator`, `upnp:artist` | See "Artist rule" |
| `TPE2` (band / album artist) | `ARTIST` (if `TPE1` is also present) | `upnp:artist` of containers only | See "Artist rule" |
| `TPE3` (conductor) | `CREATOR` only as a fallback | `dc:creator` | Has no element of its own |
| `TCOM` (composer) | `CREATOR` only as a last fallback | `dc:creator` | Has no element of its own |
| `TALB` (album) | `ALBUM` | `upnp:album` | Also generates the Album/Artist containers |
| `TCON` (genre) | `GENRE` | `upnp:genre` | `(13)` or `13` → name from the Winamp table. Also generates the Genre containers |
| `COMM` (comment) | `COMMENT` | `dc:description` | Truncated to 384 characters. Comments whose description starts with `iTun` (iTunNORM etc.) are ignored |
| `TRCK` (track) | `TRACK` | `upnp:originalTrackNumber` | Only the part before `/`; not emitted if 0 |
| `TPOS` (disc) | `DISC` | — | Sorting only (`upnp:originalTrackNumber` sorts by `DISC, TRACK`); never emitted in audio DIDL |
| `TDRC` (date; v2.3 `TYER`) | `DATE` | `dc:date` | Year only (`atoi`), stored as `YYYY-01-01`. Stays NULL if missing |
| `TLEN` (duration, ms) | `DURATION` | `res@duration` | If missing: from the frame count (Xing/VBR) or from the size. Format `H:MM:SS.mmm` |
| `APIC` (JPEG) | `ALBUM_ART` → `ALBUM_ART` table | `upnp:albumArtURI` | The image is saved in `art_cache/`; JPEG only (`image/jpeg`, `image/jpg`, `jpeg`). Without `APIC`, a cover file in the folder is looked up |
| `TIT1` (grouping) | — | — | Read, not stored |
| `TBPM` | — | — | Read, not stored |
| `TCMP` / `YTCP` (compilation) | — | — | Read, not stored |

Frames the mp3 parser does not read (hence irrelevant): `TPE4`, `TEXT`, `USLT`, `TXXX` (including MusicBrainz and ReplayGain tags), `POPM`, etc.

## Technical data (not tags, they come from the MPEG header)

| Origin | DB column | DIDL-Lite element |
|---|---|---|
| MPEG header | `BITRATE` (bit/s) | `res@bitrate` |
| MPEG header | `SAMPLERATE` | `res@sampleFrequency` |
| MPEG header | `CHANNELS` (1 or 2) | `res@nrAudioChannels` |
| `stat()` | `SIZE` | `res@size` |
| `.mp3` extension | `MIME` = `audio/mpeg` | `res@protocolInfo` (MIME field), `.mp3` URL |
| Constant | `DLNA_PN` = `MP3` | `res@protocolInfo` (`DLNA.ORG_PN=MP3`) |
| `stat()` | `TIMESTAMP` | — ("recent" containers only) |

## Artist rule (CREATOR vs ARTIST)

The MP3 parser fills the roles: `TPE1`→artist, `TPE2`→band, `TPE3`→conductor, `TCOM`→composer. Then:

1. If `TPE1` is missing but `TPE2` and/or `TPE3` are present, `_make_composite_tags()` builds the composite artist `TPE2 - TPE3` (or just one of the two).
2. `CREATOR` = first non-empty role in this order: artist, trackartist, albumartist, band, conductor, composer (in MP3 only artist, band, conductor, composer are possible).
3. `ARTIST` = `CREATOR`, **except** if `CREATOR` comes from the artist/trackartist role and `TPE2` is non-empty: then `ARTIST` = `TPE2`. The comment in the code says: "use it for virtual containers".
4. In both cases a name longer than 48 characters becomes `"Various Artists"`.
5. **Emission** ([upnpsoap.c](../upnpsoap.c), `callback()`): for **audio tracks** `upnp:artist` = `CREATOR` (fallback `ARTIST`), so it equals `dc:creator`. For **containers** (Album, Artist, …) `upnp:artist` = `ARTIST` (= the container's `CREATOR`, i.e. `TPE2` if present). Video/images: `upnp:artist`/`upnp:actor` = `ARTIST`.

Examples:

| Tags present | track: `dc:creator` = `upnp:artist` | Artist/Album container: `upnp:artist` |
|---|---|---|
| only `TPE1`="A" | A | A |
| `TPE1`="A", `TPE2`="B" | **A** | **B** |
| only `TPE2`="B" | B | B |
| `TPE2`="B", `TPE3`="C" | B - C | B |
| only `TPE3`="C" | C | C |
| only `TCOM`="K" | K | K |

## Details

- **Multiple values**: for each text frame only the first string is read (`id3_field_getstrings(..., 0)`); the other NUL-separated ID3v2.4 values are ignored.
- **ID3 versions**: frame names are those of ID3v2.4. libid3tag converts v2.2/v2.3 frames and, as far as the code shows, the ID3v1 tag is also exposed as frames. The code does not handle `TYER`/`TDAT` directly, so the date depends on this conversion.
- **Escaping**: `&`, `<`, `>`, `"` are escaped before storing (`escape_tag()`) for title, artist, album, genre, comment; not for `DATE`/`DURATION`.
- **Filter**: every DIDL element above, except `dc:title` and `res`, appears only if the client asks for it in `Filter`; `*` (or a filter of length ≤ 1) enables `STANDARD_FILTER_MASK`.
- **No `@role`**: `upnp:artist` is emitted without attributes.
