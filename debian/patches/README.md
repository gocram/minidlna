# Local patches for the Debian minidlna package

These patches are written against the Debian package `minidlna`
version 1.3.0+dfsg-2.2+deb12u1, i.e. against the Debian orig tarball
`minidlna-1.3.0+dfsg` with all the patches of that package's own
`debian/patches/series` already applied. The Debian `series` file itself is
not kept here.

## Patches and order of application

Apply them in this order, after the Debian patches, with `patch -p1`:

1. `use-track-artist-for-artist-containers.patch`: use the track artist
   (TPE1) for `upnp:artist` and for the artist containers. It also restores
   the artist match in `insert_container()` that the Debian patch
   `07-fix-multi-artist-album-handling.patch` removes, so it must be applied
   after that patch.
2. `m3u-playlist-tag-as-title.patch`: use the `#PLAYLIST:` tag of extended
   M3U files as the playlist title.

The two patches touch different files and are independent of each other.
The order above is the one they were written and tested in.
