# SQLite DB → DLNA/UPnP object mapping

How `OBJECTS` / `DETAILS` rows become the DIDL-Lite returned to clients (code analysis, not verified with a real client). Examples refer to an MP3, see also [mp3-metadata.md](mp3-metadata.md).

## Where it happens

- **Browse**: `BrowseContentDirectory()` in [upnpsoap.c](../upnpsoap.c) runs
  `SELECT o.OBJECT_ID, o.PARENT_ID, o.REF_ID, <COLUMNS> FROM OBJECTS o LEFT JOIN DETAILS d ON d.ID = o.DETAIL_ID WHERE PARENT_ID = '<id>' <order> LIMIT ...`
  (`BrowseMetadata`: `WHERE OBJECT_ID = '<id>'`). The `COLUMNS` list (line ~830) is the only set of columns read.
- **XML construction**: `callback()` (line ~837) receives one row at a time and writes the DIDL-Lite (already escaped so it can sit inside the SOAP `<Result>`, hence all the `&lt;`/`&gt;` in the source). If `o.CLASS` starts with `item` it emits `<item>`, if it starts with `container` it emits `<container>`.
- **Filter**: almost every element/attribute is emitted only if the client asks for it in the `Filter` parameter (`set_filter_flags()`, `FILTER_*` flags) and if the value is not NULL. `Filter="*"` enables `STANDARD_FILTER_MASK`.
- **Streaming**: `/MediaItems/<DETAIL_ID>.<ext>` in [upnphttp.c](../upnphttp.c) (`SendResp_dlnafile`, dispatch ~line 982).

## `<item>` (MP3 track)

| DIDL-Lite element / attribute | DB source | Notes |
|---|---|---|
| `item@id` | `o.OBJECT_ID` | |
| `item@parentID` | `o.PARENT_ID` | |
| `item@restricted` | — | always `"1"` |
| `item@refID` | `o.REF_ID` | only if filtered. Copies in virtual containers point to the original object in the folder branch |
| `dc:title` | `d.TITLE` | |
| `upnp:class` | `"object." + o.CLASS` | MP3 → `object.item.audioItem.musicTrack` |
| `dc:description` | `d.COMMENT` | truncated to 384 characters |
| `dc:creator` | `d.CREATOR` | |
| `dc:date` | `d.DATE` | `YYYY-01-01` |
| `upnp:artist` | `d.CREATOR` for audio tracks (fallback `d.ARTIST`); `d.ARTIST` for video/images | (`upnp:actor` = `d.ARTIST` for video). For containers see below |
| `upnp:album` | `d.ALBUM` | |
| `upnp:genre` | `d.GENRE` | |
| `upnp:originalTrackNumber` | `d.TRACK` | only if ≠ 0 and audio MIME. In the playlist container (`1$F`) it is the last component of `OBJECT_ID` |
| `upnp:albumArtURI` | `d.ALBUM_ART` (→ `ALBUM_ART` table) | only if ≠ 0: `http://IP:PORT/AlbumArt/<ALBUM_ART>-<DETAIL_ID>.jpg`; with `dlna:profileID="JPEG_TN"` if requested |
| `res@size` | `d.SIZE` | |
| `res@duration` | `d.DURATION` | |
| `res@bitrate` | `d.BITRATE` | emitted as is (bit/s); divided by 8 for Microsoft PlaysForSure clients |
| `res@sampleFrequency` | `d.SAMPLERATE` | |
| `res@nrAudioChannels` | `d.CHANNELS` | |
| `res@protocolInfo` | `d.MIME` + `d.DLNA_PN` | `http-get:*:<MIME>:DLNA.ORG_PN=<DLNA_PN>;DLNA.ORG_OP=01;DLNA.ORG_CI=0;DLNA.ORG_FLAGS=<flags>` (see below) |
| `res` (URL) | `o.DETAIL_ID` + `d.MIME` | `http://IP:PORT/MediaItems/<DETAIL_ID>.<ext>`; `<ext>` from `mime_to_ext()` ([utils.c](../utils.c)): `audio/mpeg` → `mp3` |

Not mapped to DIDL for audio: `d.PATH` (used only to serve the file and for sorting), `d.TIMESTAMP` (used by the "recent" containers), `d.DISC` (sorting only; in DIDL it appears as `episodeSeason` only for video), `o.NAME` (used only by the container-creation logic).

### protocolInfo and DLNA flags

- For audio, `DLNA.ORG_FLAGS` = `DLNA_FLAG_DLNA_V1_5 | HTTP_STALLING | TM_B | TM_S` (images: `TM_I` instead of `TM_S`), followed by 24 hex zeros.
- `DLNA.ORG_OP=01` (byte-range seek) and `DLNA.ORG_CI=0` (not transcoded) are fixed.
- If `d.DLNA_PN` is NULL (or the client has `FLAG_SKIP_DLNA_PN`): for DLNA clients `DLNA.ORG_PN` is omitted, otherwise the fourth field is `*`.
- Per-client adjustments ([clients.c](../clients.c) → flags in `passed_args->flags`): `audio/x-flac` → `audio/flac` (`FLAG_MIME_FLAC_FLAC`), `audio/x-wav` → `audio/wav` (`FLAG_MIME_WAV_WAV`). Most of the other hacks (LG, Samsung, Sony, Hyundai…) only concern video.

## `<container>` (folder or virtual container)

Containers also have a `DETAILS` row, created by `GetFolderMetadata()` ([metadata.c:280](../metadata.c#L280)) with `TITLE`, `PATH`, `CREATOR`, `ARTIST`, `GENRE`, `ALBUM_ART`. That is why the same query and the same column list work for both items and containers.

| Element / attribute | Source |
|---|---|
| `container@id`, `@parentID` | `o.OBJECT_ID`, `o.PARENT_ID` |
| `container@searchable` | 0 for "magic containers", otherwise 1 (only if filtered) |
| `container@childCount` | `SELECT count(*) FROM OBJECTS WHERE PARENT_ID = '<id>'` (or the magic container's query) |
| `dc:title` | `d.TITLE` (folder name, album, artist, genre…) |
| `upnp:class` | `"object." + o.CLASS` (`container.album.musicAlbum`, `container.person.musicArtist`, `container.genre.musicGenre`, `container.storageFolder`…) |
| `upnp:storageUsed` | `d.SIZE` or `-1` |
| `dc:creator`, `upnp:artist`, `upnp:genre` | the container's `d.CREATOR`, `d.ARTIST`, `d.GENRE` |
| `upnp:albumArtURI` | the container's `d.ALBUM_ART` |
| `upnp:searchClass` | only for `BrowseMetadata` on root `0` |

## How an MP3 generates the object hierarchy

`insert_file()` and `insert_containers()` in [scanner.c](../scanner.c) (same paths used by the inotify monitor):

1. One `OBJECTS` row in the folder branch: `OBJECT_ID = 64$<parent>$<n>`, `CLASS = item.audioItem.musicTrack`, `DETAIL_ID` = the file's `DETAILS` row, `NAME` = file name without extension. Likewise the directory containers under `1$14` (Music › Folders).
2. One reference row (`REF_ID` = original object, same `DETAIL_ID`) in each of:
   - **Album** `1$7$<n>` (from `d.ALBUM`; `album.musicAlbum` container)
   - **Artist** `1$6$<a>` → `- All Albums -` and `<album>`. The artist `<a>` is the **track artist** `d.CREATOR` (TPE1), not `d.ARTIST`: Sting is listed under "Sting" even if the album is "Various Artists" (`scanner.c`, `track_artist`). The album inside the artist is the copy (`REF_ID`) of the `1$7` container, which instead groups by `d.ARTIST` (album artist)
   - **Genre** `1$5$<g>` → `- All Artists -` and `<artist>` (again `d.CREATOR`) → album (from `d.GENRE`)
   - **All Music** `1$4`
3. "Magic" containers in [containers.c](../containers.c) (they have no rows of their own, they are queries: e.g. recent audio from the last 90 days via `d.TIMESTAMP`, ordered by `TIMESTAMP DESC`, max 50).

The fixed IDs (`1$4`, `1$5`, `1$6`, `1$7`, `1$14`, `64`…) are in [scanner.h](../scanner.h). The "Genre/Artist/Album" labels of the root containers are translated with gettext.

## Search and SortCriteria → SQL columns

`SearchContentDirectory()` translates the properties of the search criteria into columns (`parse_search_criteria()`, upnpsoap.c ~line 1537):

| UPnP property | Column |
|---|---|
| `@id`, `@parentID`, `@refID` | `OBJECT_ID`, `PARENT_ID`, `REF_ID` |
| `upnp:class` | `o.CLASS` (`derivedfrom` → `like 'object.xxx%'`) |
| `dc:title`, `dc:creator`, `dc:date` | `d.TITLE`, `d.CREATOR`, `d.DATE` |
| `upnp:artist` | `CASE WHEN d.MIME LIKE 'audio/%' THEN d.CREATOR ELSE d.ARTIST END` (consistent with what is emitted; for containers MIME is NULL and `CREATOR`=`ARTIST`) |
| `upnp:actor` | `d.ARTIST` |
| `upnp:album`, `upnp:genre` | `d.ALBUM`, `d.GENRE` |

`parse_sort_criteria()` (~line 599) accepts only: `upnp:class` → `o.CLASS`; `dc:title` → `d.TITLE`; `dc:date` → `d.DATE`; `upnp:album` → `d.ALBUM`; `upnp:originalTrackNumber`/`upnp:episodeNumber` → `d.DISC, d.TRACK`; `path` → `d.PATH`. Any other property gives error 709 for DLNA clients (or with `enable_dlna_strict`). The search and sort capabilities advertised to clients are listed in `GetSearchCapabilities()`/`GetSortCapabilities()`.

## HTTP streaming (`/MediaItems/<id>.<ext>`)

`SELECT PATH, MIME, DLNA_PN FROM DETAILS WHERE ID = <id>` →
- `Content-Type` = `d.MIME`;
- `contentFeatures.dlna.org` header with `DLNA.ORG_PN=<d.DLNA_PN>;` (if present) and `DLNA.ORG_OP/FLAGS`;
- `transferMode.dlna.org`: `Streaming` for audio/video, `Interactive` for images, `Background` if requested by the client;
- `Content-Length`/`Content-Range` computed from the **real** file size (`lseek`), not from `d.SIZE`;
- byte-range support (hence `DLNA.ORG_OP=01`).

`GetProtocolInfo` (ConnectionManager), on the other hand, returns the static list `RESOURCE_PROTOCOL_INFO_VALUES` in [upnpglobalvars.h](../upnpglobalvars.h), which for MP3 contains `http-get:*:audio/mpeg:DLNA.ORG_PN=MP3`.

## Escaping

Text fields are already stored escaped (`escape_tag()`), so `callback()` writes them into the DIDL without further conversion.
