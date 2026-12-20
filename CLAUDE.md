# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MiniDLNA 1.3.0 (`minidlnad`): a single-process C daemon that serves media over UPnP-A/V / DLNA. This is a git repository based on the upstream 1.3.0 release, with local commits on top. The autotools output (`configure`, `Makefile.in`, `aclocal.m4`, `config.h`, …) is **not** in the tree (it is in [.gitignore](.gitignore)). All sources live in the top-level directory (plus `tagutils/`); there is no `src/` dir.

## Architecture

**Process model** ([minidlna.c](minidlna.c)). `main()` runs a single-threaded `select()`/kqueue event loop ([select.c](select.c) or [kqueue.c](kqueue.c), chosen in Makefile.am by `HAVE_KQUEUE`; events are `struct event` with an `.process` callback, see [event.h](event.h)) handling SSDP (UDP multicast), the HTTP listener, and optionally TiVo beacons and the monitor socket. Two helpers run beside it:
- **Scanner**: `check_db()` decides whether a (re)scan is needed (new/removed `media_dir`, `DB_VERSION` mismatch, `-r`) and, when `USE_FORK` is set (see [upnpglobalvars.h](upnpglobalvars.h)), forks a child that runs `start_scanner()` in [scanner.c](scanner.c) while the parent keeps serving (`SCANNING_MASK` flag). On DB version mismatch the DB and `art_cache` are deleted and rebuilt.
- **inotify monitor thread**: `start_inotify()` in [monitor.c](monitor.c) (a pthread; [monitor_kqueue.c](monitor_kqueue.c) on BSD) picks up filesystem changes and inserts/removes rows live.

**HTTP + UPnP stack**. [upnphttp.c](upnphttp.c) parses requests, serves media streams (range requests, DLNA transfer headers, thumbnails/album art/subtitles) and dispatches SOAP to [upnpsoap.c](upnpsoap.c) (ContentDirectory `Browse`/`Search`, ConnectionManager, X_MS_MediaReceiverRegistrar; this is where the SQL for browse/search is built). Device/service XML descriptions are generated in [upnpdescgen.c](upnpdescgen.c) from static tables; [upnpevents.c](upnpevents.c) handles GENA subscriptions; [minissdp.c](minissdp.c) does SSDP discovery. [minixml.c](minixml.c) / [upnpreplyparse.c](upnpreplyparse.c) are the (miniupnp-derived) XML parsers. [clients.c](clients.c) identifies client devices by User-Agent/IP (`client_types[]`, flags in [clients.h](clients.h)) to apply per-device quirks — new device workarounds go there. TiVo support (`tivo_*.c`, `avahi.c`) is compiled only with `--enable-tivo` (`TIVO_SUPPORT`).

**Media database** (SQLite, `files.db` in `db_path`; schema in [scanner_sqlite.h](scanner_sqlite.h), helpers in [sql.c](sql.c)). Two core tables: `OBJECTS` (the browsable ContentDirectory tree: `OBJECT_ID` like `1$6$12`, `PARENT_ID`, `REF_ID`, `CLASS`, `DETAIL_ID`) and `DETAILS` (per-file metadata: path, size, duration, DLNA profile `DLNA_PN`, `MIME`, …), plus `ALBUM_ART`, `CAPTIONS`, `BOOKMARKS`, `PLAYLISTS`, `SETTINGS`. The fixed container IDs (`MUSIC_ID "1"`, `MUSIC_ARTIST_ID "1$6"`, `VIDEO_ID "2"`, `IMAGE_ID "3"`, `BROWSEDIR_ID "64"`, …) are in [scanner.h](scanner.h) and are used throughout the SOAP code. **If you change the schema, bump `DB_VERSION`** in [upnpglobalvars.h](upnpglobalvars.h) so existing DBs are rebuilt.

**Scanning pipeline**. [scanner.c](scanner.c) walks `media_dirs` and, per file, calls `GetAudioMetadata` / `GetImageMetadata` / `GetVideoMetadata` in [metadata.c](metadata.c), which insert `DETAILS` rows and compute the DLNA profile name and MIME type (large `if` chains per codec/container), then `insert_directory()`/`insert_file()` build the `OBJECTS` rows (virtual containers by artist/album/genre/date, etc. — [containers.c](containers.c)). Audio tags are parsed by [tagutils/](tagutils/) (one `tagutils-<format>.c` per format, dispatched from `tagutils.c`); video metadata comes from libavformat via [libav.h](libav.h); images via libjpeg/libexif ([image_utils.c](image_utils.c), thumbnails cached under `art_cache/`); cover art lookup in [albumart.c](albumart.c); playlists (`.m3u`/`.pls`) in [playlist.c](playlist.c) + [tagutils/tagutils-plist.c](tagutils/tagutils-plist.c) (two phases: `insert_playlist()` registers the file in `PLAYLISTS`, `fill_playlists()` resolves entries to tracks after the scan; an M3U `#PLAYLIST:<title>` line overrides the file name as title — see [notes/m3u-playlists.md](notes/m3u-playlists.md)). Both the scanner and the inotify monitor reuse these insert paths, so changes to metadata/object creation must work for both.

**Misc**. [icons.c](icons.c) is generated data (embedded PNG/JPEG icon byte arrays) — don't hand-edit. [linux/](linux/) holds inotify syscall shims and the init script template (`linux/minidlna.init.d.script.tmpl`, rendered by the `.tmpl` suffix rule in Makefile.am). Logging uses `DPRINTF(level, facility, fmt, ...)` ([log.h](log.h)); `E_FATAL` exits. User-facing strings may be wrapped for gettext (`_()`), catalogs in [po/](po/). Config file options are parsed in [options.c](options.c)/[options.h](options.h) (adding one = new `enum upnpconfigoptions` entry + `optionids` table entry + handling in `init()` in [minidlna.c](minidlna.c)); sample config in [minidlna.conf](minidlna.conf).

## Debian patches

[debian/patches/](debian/patches/) holds our changes as patches for the Debian `minidlna` package (1.3.0+dfsg-2.2+deb12u1), written against the Debian orig `minidlna-1.3.0+dfsg` with the existing Debian patches already applied (the Debian `series` itself is not kept here). They mirror the local git commits that change behaviour. The patch names have no ordering prefix: the order of application (after the Debian patches) is given in [debian/patches/README.md](debian/patches/README.md), which must be updated whenever a patch is added, renamed or reordered. Current patches, in that order:
- `use-track-artist-for-artist-containers.patch` — track artist (TPE1) for `upnp:artist` and artist containers (`scanner.c`, `upnpsoap.c`). It also restores the `d.ARTIST` match in `insert_container()` that Debian's `07-fix-multi-artist-album-handling.patch` removes, so it must apply **after** patch 07.
- `m3u-playlist-tag-as-title.patch` — `#PLAYLIST:` as playlist title (`playlist.c`, `tagutils/`).

When you change those files in a way that affects these features, update the patches too. Keep DEP-3 headers (`Description`, `Author`, `Forwarded`, `Last-Update`), no `Bug-Debian`/template boilerplate. To check one, apply the Debian patches in order on `git archive 109d63c` (upstream 1.3.0) with `patch -p1` — note this tree already contains the `d.ARTIST` match that Debian patch 07 removes.

## Documentation reference

- [UPnP AV ContentDirectory:4 service specification](https://upnp.org/specs/av/UPnP-av-ContentDirectory-v4-Service.pdf)
- [Mp3tag tag field mapping](https://docs.mp3tag.de/mapping/) (how tag fields map across formats)
- [M3U (Wikipedia)](https://en.wikipedia.org/wiki/M3U) (M3U / extended M3U format)
- [ID3v2.4 specification](https://github.com/id3/ID3v2.4)

## Notes (wiki)

The [notes/](notes/) directory is a project wiki of code-analysis notes (in English). Consult it before re-analyzing the code, and add or update a note there when you work out something non-obvious. Current notes:
- [notes/mp3-metadata.md](notes/mp3-metadata.md) — which MP3 tags/technical info are stored in the SQLite `DETAILS`/`OBJECTS` tables, how each column is derived, and what is read but discarded.
- [notes/id3-to-didl-mapping.md](notes/id3-to-didl-mapping.md) — end-to-end ID3 frame → DB column → DIDL-Lite element table for MP3, including the CREATOR/ARTIST selection rule.
- [notes/db-to-dlna-mapping.md](notes/db-to-dlna-mapping.md) — how `OBJECTS`/`DETAILS` columns map to DIDL-Lite elements, `res`/protocolInfo/DLNA flags, virtual container hierarchy, Search/Sort property → column mapping, HTTP streaming.

- [notes/m3u-playlists.md](notes/m3u-playlists.md) — how `.m3u`/`.pls` playlists are registered, parsed, resolved to DB tracks (`insert_playlist`/`fill_playlists`), monitored, and browsed.

## Conventions

Tab-indented, BSD/Allman-style braces on function definitions with the return type on its own line (`static void\nfoo(...)`); GPLv2 header comment at the top of each file.
