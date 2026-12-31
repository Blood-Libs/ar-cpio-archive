# NOTICE

`ar_cpio_archive` (`Blood-Libs/ar-cpio-archive`) is an independent, clean-room pure Blood
implementation of Unix `ar` (Common / Debian `.deb`, GNU SVR4, BSD / Darwin) and Linux `cpio`
(SVR4 Newc `070701`, SVR4 CRC `070702`, Portable ASCII ODC `070707`) archive codecs, featuring
zero-allocation streaming readers and complete archive builders.

## Upstream References Studied

- **Project:** `mdsteele/rust-ar` (crate `ar` `0.9.0`)
  - **Repository:** <https://github.com/mdsteele/rust-ar>
  - **Commit SHA studied:** `755fc742a292a84fc267b79ae349877dd23a40e7`
  - **Original Copyright:** Matthew D. Steele <mdsteele@alum.mit.edu>
  - **Original License:** `MIT`
- **Project:** `jcreekmore/cpio-rs` (crate `cpio` `0.5.0`)
  - **Repository:** <https://github.com/jcreekmore/cpio-rs>
  - **Commit SHA studied:** `53eae65ad8a7047f3eed3614c543e8834a9be68a` (tag `v0.5.0`)
  - **Original Copyright:** Jonathan Creekmore <jonathan@thecreekmores.org>
  - **Original License:** `MIT`

## Specifications Implemented

- **Unix `ar` archive format** — Common / Debian `.deb`, GNU SVR4 (`//` extended filename table, `/` 32-bit symbol table, `/SYM64/` 64-bit symbol table, Microsoft `.lib` NUL-terminated `//` & blank UID/GID compatibility), and BSD / Darwin (`#1/<len>` inline extended filenames, `__.SYMDEF` and `__.SYMDEF SORTED`).
- **Linux `cpio` archive formats** — SVR4 Newc (`070701`, Linux initramfs & RPM payload format), SVR4 CRC (`070702`, 32-bit wrapping byte-sum checksum), and POSIX.1-1988 Portable ASCII ODC (`070707`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
MIT License (see `LICENSE`).
