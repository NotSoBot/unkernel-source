# unkernel-source

The source code of the open-source software in **Linux on notsogames.com** (and in NotSoBot's Discord Activity),
which runs [unkernel](https://github.com/pithings/unkernel), the Linux kernel compiled to WebAssembly, in your browser.

Not So LLC serves unkernel's files and Alpine's packages unmodified. Some of them are under the GNU General Public
License or a similar copyleft licence, which asks whoever distributes them to make their complete corresponding source
available. This repo is that copy:
one release per unkernel version we've served, and one per apps image (Alpine packages we add to Linux, such as
Python, GCC and ffmpeg), each kept for at least three years after we stop serving it.

**Nothing here is ours.** Each archive is the upstream project's own, unmodified, under its own licence: the Linux
kernel and BusyBox (GPL-2.0-only), unkernel (GPL-2.0-or-later and MIT), Alpine Linux's packages (each its own),
virglrenderer and musl (MIT), Emscripten (MIT and University of Illinois/NCSA, with LLVM's Apache-2.0 WITH
LLVM-exception), and naga and its Rust crates (MIT OR Apache-2.0, a few others). The licence texts and notices are
inside each archive. Linux is a registered trademark of Linus Torvalds; Alpine Linux, BusyBox and the other names
belong to their projects. This repo isn't affiliated with any of them.

## What's in a release

- every source archive, as a release asset (the Rust crates bundled as `naga-crates.tar`);
- `README.txt`: what each archive is, its licence and which of our served files it's the source of, how it's built,
  and how to get a copy;
- `SHA256SUMS`: the SHA-256 of every asset, and of each crate inside `naga-crates.tar`.

Check a download with `shasum -a 256 -c SHA256SUMS --ignore-missing`.

## Releases

| Release | unkernel | Linux | Served from |
| --- | --- | --- | --- |
| `v0.2.0-261127-3b71fa5` | [0.2.0-261127-3b71fa5](https://github.com/pithings/unkernel/releases/tag/v0.2.0-261127-3b71fa5) | 7.3.4 | 2026-11-28 |

Apps images: the image itself (in parts, with `alpine-apps.json`), `APPS.txt` listing every package, and the source of
each package under a copyleft licence, with `README.txt` and `SHA256SUMS`.

| Release | Based on | Packages | Served from |
| --- | --- | --- | --- |
| `apps-alpine-3.24.4-93ad57964db113e1-nsg-cdd4b88287f8adb8` | unkernel 0.2.0-261127-3b71fa5's Alpine 3.24.4 | 180 (73 with source here) | 2026-11-28 |

## Asking for a copy

If a release is ever missing, write to copyright@notsocompany.com and name the version. We'll send you a link to
download a complete copy of its source at no charge.
