<!-- Release title: unkernel 0.2.0-261127-3b71fa5 source -->
<!-- Tag: v0.2.0-261127-3b71fa5 -->

The complete corresponding source of **unkernel 0.2.0-261127-3b71fa5** as Linux on notsogames.com and in NotSoBot's
Discord Activity serves it: the Linux 7.3.4 kernel with unkernel's patches, BusyBox 1.37.0, the GPL packages in Alpine
Linux 3.24.4's base image, and the source of unkernel's GL and Vulkan helpers.

### What we serve, and its source

All unmodified, from unkernel's npm package and GitHub release:

| Served file | What it is | Source here |
| --- | --- | --- |
| `unkernel.wasm` | Linux 7.3.4 (GPL-2.0-only) with unkernel's patches, its emulator kwemu and guest tools (GPL-2.0-or-later), and a base system with BusyBox 1.37.0 | `unkernel-0.2.0-261127-3b71fa5.tar.gz`, `linux-7.3.4.tar.xz` (and kernel.org's `.tar.sign`), `busybox-1.37.0.tar.bz2`, `aports-v3.24.4-main-busybox.tar.gz` |
| `alpine.erofs` | Alpine Linux 3.24.4's aarch64 base system | its GPL packages, each with Alpine's recipe (`aports-v3.24.4-main-*.tar.gz`): BusyBox, `apk-tools-v3.0.9.tar.gz`, `pax-utils-1.3.9.tar.xz` (scanelf), alpine-baselayout, and `musl-1.2.6.tar.gz` for musl-utils' ldconfig |
| `virgl.mjs` | the guest GL renderer's loader: Emscripten's runtime with unkernel's glue (MIT) | `emscripten-6.0.13.tar.gz`, `unkernel-0.2.0-261127-3b71fa5.tar.gz` |
| `kwvk-naga.wasm` | the guest Vulkan translator (GPL-2.0-or-later) with naga (MIT OR Apache-2.0) | `unkernel-0.2.0-261127-3b71fa5.tar.gz`, `naga-crates.tar` (every crate `vk/naga/Cargo.lock` pins) |

`virglrenderer-1.3.0.tar.gz` is here for `virgl.wasm`, which our build doesn't serve today; we keep it for when it does.

`README.txt` says what each of the 15 archives is, its licence, which served file it's the source of, and how it's
built (`README.md`, "Building from source", in the unkernel archive). `SHA256SUMS` lists every file and each crate
inside `naga-crates.tar`. Check a download with:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Upstream: https://github.com/pithings/unkernel/releases/tag/v0.2.0-261127-3b71fa5

The packages added to Alpine for Linux's apps image have their own release, one per image (the `apps-…` tags in this
repo).

### Written offer

For at least 3 years after the last day we serve this version, Not So LLC will give anyone who asks a complete
machine-readable copy of the corresponding source code of the GPL-licensed software above, under the terms of its
licence, as a download at no charge, or on a physical medium for no more than what it costs us to make and send it.
Write to copyright@notsocompany.com and name this version (unkernel 0.2.0-261127-3b71fa5).
