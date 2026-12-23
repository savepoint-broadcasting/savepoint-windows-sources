# SavePoint Windows Sources

The source code of the free programs that come with [SavePoint Station Manager](https://savepoint.fm) for Windows. Other people made these programs, and their licenses ask us to share the source code with everyone who receives them.

**You do not need anything from this page to use SavePoint.** To install SavePoint, use the [download page](https://savepoint.fm/download).

## Programs

| Program | What SavePoint uses it for | License |
|---|---|---|
| FFmpeg, with x264 and Opus | Reading, mixing and creating sound and video | GPL 2.0 or later (Opus: BSD) |
| rsync 3.4.1 | Copying your station to your server | GPL 3.0 or later |
| Cygwin 3.6.5, with libiconv and gettext | Running rsync on Windows | LGPL 3.0 and LGPL 2.1, or later |

They are separate programs that SavePoint starts when it needs them.

## Release files

Each [release](https://github.com/savepoint-broadcasting/savepoint-windows-sources/releases) is named after the SavePoint version whose installer it belongs to.

| File | Contents |
|---|---|
| `ffmpeg-368f58109e.tar.gz` | FFmpeg, before our changes: a development version from after 8.0 |
| `x264-0480cb05.tar.gz`, `opus-1.5.2.tar.gz` | The two libraries built into FFmpeg |
| `rsync-3.4.1.tar.gz` | rsync |
| `cygwin-3.6.5.tar.gz`, `libiconv-1.17-1-src.tar.xz`, `gettext-0.22.5-1-src.tar.xz` | Cygwin and its two libraries |
| `SHA256SUMS` | The checksum of each file |

## Our changes

We changed FFmpeg in two ways, both for Windows. The other programs are unchanged.

| File in this repository | Contents |
|---|---|
| `patches/0001-fix-windows-file-url-parsing.patch` | FFmpeg understands Windows file addresses that start with `file:///` |
| `patches/0002-win32-bypass-file-cache-no-buffering.patch` | FFmpeg reads files straight from the disk, past the copies Windows keeps in memory |
| `build-ffmpeg.yml` | The complete build of our FFmpeg, from source to program |
| `LICENSES/` | The full license texts |

The FFmpeg in SavePoint 1.91.0 was built on April 5, 2026, with x264 at its newest commit of that day. The rsync and Cygwin programs come from cwRsync 6.4.6.

## FAQ

**How is this different from savepoint-renderer?**\
This page holds source code for people who want to read or build it. [savepoint-renderer](https://github.com/savepoint-broadcasting/savepoint-renderer) holds a program that SavePoint downloads to Linux servers.

**Is SavePoint's own source code here?**\
No. Only the programs in the table above, and our two changes to FFmpeg.

**May I use these programs myself?**\
Yes, under their own licenses. For everyday use, get them from the projects that make them, where they also receive updates.

## Licenses

Each program keeps its own license, and SavePoint adds no terms of its own.

## Contact

Use the [contact page](https://savepoint.fm/contact-privacy), or read the [SavePoint guides](https://savepoint.fm/documentation).
