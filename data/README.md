# games/quake/data — id's shareware Quake, not in the repository

`make quake-data` puts id Software's shareware package here, `quake106.zip`, as it
was distributed (checked by its SHA-256, from `$QUAKE_ZIP` or the mirrors in
`MIRRORS`), and takes `pak0.pak` out of it: its `resource.1` is an LHA archive,
whose `-lh5-` member `ID1\PAK0.PAK` is at offset 29041, 8,612,632 bytes packed and
18,689,235 unpacked (`../tools/unlh5.c`). Neither file is ever committed.

## Why the site carries the zip, not pak0.pak

The shareware's licence is its own, `SLICNSE.TXT`, which is in the package (in
`resource.1`, with the game). It lets the shareware be passed on free of charge
and electronically, but only compressed, with the licence accompanying it, and by
an end user only as a whole; and it forbids modifying it. `pak0.pak` on its own is
a part of the package without its licence.

So the site's disks carry the package itself, whole and unmodified, licence and
all: c4's site build sets `QUAKE_AS_ZIP=1`, and `make c4bb-images` then puts
`quake106.zip` where `pak0.pak` went (the games disk, C4IX's disk, the page's C4DOS
and ladder disks), with a recipe beside it, `pak0.pak.unpack`: the zip, the member,
where the lh5 stream is, and the SHA-256 of what it makes. (It is
`../c4/pak0-unpack.json` here: the game's text files go on C4IX's disk too, as the
IDE's sources, where a `NAME.unpack` would be a recipe.) No disk has a
`pak0.pak`, but every listing names it (C4DOS's `c4dos.dir`, C4IX's `c4ix.sizes`,
the page's `index.json`; c4's `src/c4bb/tests/unpacked.py`). When the game first
opens it, c4's libjs makes it in the browser, or under node: it inflates
`resource.1` out of the zip (fflate), decodes the lh5 member (`libjs/lh5.js`,
`../tools/unlh5.c` in JS), refuses it unless its SHA-256 is the recipe's, and
keeps it, in memory and in the page's cache, so the next visit has it at once
(`libjs/unpack.js`).

That takes about half a second, during which the machine waits for its open: on
Helios under node, 0.46 s (inflating 0.06, lh5 0.25, the SHA-256 0.16). In the page
(Chrome 151, on a Chromebook, 2026-11-21) 1.0 s, fetching the zip's 9 MB included;
the next visit fetches neither and makes nothing (c4's
`libjs/tests/web-quake-zip.mjs`).

Without `QUAKE_AS_ZIP` the disks carry `pak0.pak` as before. `make test-quake-zip`
builds them with it, checks that, and plays demo3's timedemo from the zip-only
disks, held to the frames gcc's build shows from `pak0.pak` itself.
