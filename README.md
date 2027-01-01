# `ar_cpio_archive` — Pure Blood Zero-Alloc Unix `ar` & Linux `cpio` Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ar-cpio-archive/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ar-cpio-archive/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ar-cpio-archive@v0.1.0 --name ar_cpio_archive`
> **Docs & Benchmarks:** [blood-libs.github.io/ar-cpio-archive/](https://blood-libs.github.io/ar-cpio-archive/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.177 ms | 0.196 ms | **Blood 1.11× faster** |
| WASM32 `Oz` gz | 4.6 KiB | 20.3 KiB | -77% |
| Native ELF / RSS | 161.2 KiB / 1816 KiB | 315.6 KiB / 2212 KiB | -49% ELF |
| LLVM Tests | 43/43 passed (0.75s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary archive codec for **Unix `ar`** (static libraries `.a` and
Debian packages `.deb`) and **Linux `cpio`** (initramfs images and RPM payloads) in pure
**Blood `v0.0.26`**, inspired by `mdsteele/rust-ar` (`ar 0.9.0`) and `jcreekmore/cpio-rs`
(`cpio 0.5.0`).

Supported formats:

- **Unix `ar` (`ar.blood`):**
  - **Common / Debian `.deb`:** 8-byte `!<arch>\n` magic, 60-byte headers with `` `\n `` (`0x60 0x0A`) terminator, 2-byte `'\n'` alignment padding, short filenames up to 16 bytes.
  - **GNU SVR4 (and Microsoft `.lib`):** trailing `/` short names, `//` extended filename table (`/\n`, `\n`, and `\0` terminated), `/` 32-bit big-endian symbol lookup table, `/SYM64/` 64-bit symbol table, `-1` timestamps, blank UID/GID fields, and optional `0o` octal prefix.
  - **BSD / Darwin:** `#1/<len>` inline NUL-padded extended filenames (including filenames with spaces), `__.SYMDEF` and `__.SYMDEF SORTED` little-endian ranlib symbol lookup tables.
- **Linux `cpio` (`cpio.blood`):**
  - **SVR4 Newc (`070701`):** 110-byte 13×8 hex header, NUL-terminated names with 4-byte alignment, 4-byte aligned payloads, `TRAILER!!!` sentinel, dracut-cpio multi-NUL name padding, and concatenated initramfs streams.
  - **SVR4 CRC (`070702`):** identical to Newc with automatic 32-bit wrapping byte-sum checksum generation and configurable strict/relaxed verification.
  - **Portable ASCII ODC (`070707`):** POSIX.1-1988 76-byte octal header (including 33-bit `mtime` and `filesize`) with unpadded names and payloads.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation streaming readers:** `ArIter`, `ArEntryView`, `ArSymbolIter`, `ArSymbolView`, `CpioIter`, and `CpioEntryView` are all `@derive(Copy)` and perform **0 heap allocations** (proved by `@budget(max_heap_allocs: 0)` tests across GNU `//` long names, BSD `#1/<len>`, symbol tables, and `cpio` Newc/CRC/ODC — as well as across the full 240 KiB benchmark fixture).
- **Complete round-trip builders:** `ArBuilder` (Common `.deb` & BSD `#1/<len>`), `GnuArBuilder` (automatic deduplicated `//` long-name table for names `> 15` B or containing spaces), and `CpioBuilder` (`Newc`, `Crc` with automatic checksums, and `Odc` with canonical `TRAILER!!!`).

## Installation

Add `ar_cpio_archive` to your `package.blood`:

```blood
Package {
    name: "my_archive_tool"
    src: "."
    deps: [
        Dep { name: "ar_cpio_archive", git: "https://github.com/Blood-Libs/ar-cpio-archive", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Unix `ar` Reading (Common, GNU `//`, BSD `#1/<len>`, Symbol Tables)

```blood
let it: ar_cpio_archive.ArIter = ar_cpio_archive.ArIter.new(archive_bytes)?
loop {
    match it.next()? {
        .Some(ev) => {
            let name: [u8] = ev.identifier
            let payload: [u8] = ev.data
            let _ = (name.len(), payload.len(), ev.mode, ev.mtime)
        },
        .None => break,
    }
}
let variant: ar_cpio_archive.ArVariant = it.variant()
let sit: ar_cpio_archive.ArSymbolIter = it.symbols()?
```

### Building GNU & BSD `ar` Archives

```blood
let gb: ar_cpio_archive.GnuArBuilder = ar_cpio_archive.GnuArBuilder.new()
gb.append_str("init.o", "short")?
gb.append_str("very_long_object_module_identifier_exceeding_15_bytes.o", "payload")?
let gnu_archive: Vec<u8> = gb.finish()?

let bb: ar_cpio_archive.ArBuilder = ar_cpio_archive.ArBuilder.new_bsd()
bb.append_str("file with spaces.o", "bsd-payload")?
let bsd_archive: Vec<u8> = bb.finish()
```

### Zero-Alloc Linux `cpio` Reading & Writing (`070701`, `070702`, `070707`)

```blood
let b: ar_cpio_archive.CpioBuilder = ar_cpio_archive.CpioBuilder.new_crc()
b.append_str("bin", ar_cpio_archive.CpioEntryMeta.dir(1u32, 0x1EDu32), [])?
b.append_str("bin/init", ar_cpio_archive.CpioEntryMeta.file(2u32, 0x1EDu32), "#!/bin/sh\n")?
b.append_str("bin/sh", ar_cpio_archive.CpioEntryMeta.symlink(3u32), "init")?
let initramfs: Vec<u8> = b.finish()?

let it: ar_cpio_archive.CpioIter = ar_cpio_archive.CpioIter.new(initramfs.view_of())
loop {
    match it.next()? {
        .Some(ev) => {
            // CRC (070702) is verified automatically before yielding `ev`
            let _ = (ev.name.len(), ev.data.len(), ev.checksum)
        },
        .None => break,
    }
}
assert it.saw_trailer()
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `ArchiveError` taxonomy |
| `ar.blood` | `ArVariant`, `ArSymbolTableKind`, zero-alloc `ArIter` / `ArEntryView` / `ArSymbolIter` / `ArSymbolView`, `scan_ar_symbols`, `ArHeader`, `ArBuilder` (Common/BSD), `GnuArBuilder` (GNU SVR4) |
| `cpio.blood` | `CpioFormat`, `CpioModeFileType`, `cpio_checksum`, zero-alloc `CpioIter` / `CpioEntryView` (Newc `070701`, CRC `070702`, ODC `070707`, concatenated archives), `CpioEntryMeta`, `CpioBuilder` |
| `ar_tests.blood` | 21 Unix `ar` unit & regression tests (Common/`.deb`, GNU `//` 100+ chars, MS `.lib`, BSD `#1/<len>`, `/` + `/SYM64/` + `__.SYMDEF`, errors, builders) |
| `cpio_tests.blood` | 15 Linux `cpio` unit & regression tests (Newc, CRC + corruption rejection, ODC + 33-bit mtime, padding remainders, dracut-cpio, concatenated streams, errors) |
| `property_tests.blood` | 7 tests: `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property suites, and zero-trap fuzzing |

## Feature Parity vs Upstream (`mdsteele/rust-ar` `0.9.0` & `jcreekmore/cpio-rs` `0.5.0`)

| Feature | Status | Notes |
|---|---|---|
| `ar` Common / Debian `.deb` read & write | Full | Strict `!<arch>\n` magic, `` `\n `` terminator, 2-byte alignment |
| `ar` GNU SVR4 short (`/`) & long (`//`) filenames | Full | Zero-alloc resolution; handles `/\n`, `\n`, and MS `.lib` `\0` terminators |
| `ar` BSD / Darwin `#1/<len>` inline filenames | Full | NUL stripping, spaces in names, payload size adjustment |
| `ar` Symbol lookup tables (`/`, `/SYM64/`, `__.SYMDEF`, `__.SYMDEF SORTED`) | Beyond upstream | Zero-alloc `ArSymbolIter` including `/SYM64/` 64-bit tables (not in `ar 0.9.0`) |
| `ar` `ArBuilder` & `GnuArBuilder` | Full | Auto-generates deduplicated `//` table in `GnuArBuilder` without pre-declaring names |
| `cpio` SVR4 Newc (`070701`) read & write | Full | Strict hex header parsing, 4B alignment, dracut multi-NUL names, `TRAILER!!!` |
| `cpio` SVR4 CRC (`070702`) read & write | Beyond upstream | Built-in automatic CRC generation & strict/optional verification (`cpio 0.5.0` does not verify CRC automatically) |
| `cpio` Portable ASCII ODC (`070707`) read & write | Beyond upstream | Full 76-byte octal codec including 33-bit `mtime`/`filesize` (not in `cpio 0.5.0`) |
| Concatenated `cpio` initramfs streams (NUL padding skip) | Full | `CpioIter.advance_concatenated` matches `cpio-rs` `finish_with_archive_padding` |
| Zero-alloc streaming (`@budget(max_heap_allocs: 0)`) | Beyond upstream | Both `ar 0.9.0` and `cpio 0.5.0` allocate `Vec`/`String` per entry header |
| Filesystem helpers (`append_path`, `append_file`, `std::fs::Metadata`) | Out of scope | Pure `caps: []` core by design; host filesystem I/O belongs in caller layer |

## Known Limitations

- Pure in-memory slice (`[u8]`) codec (`caps: []`): direct filesystem streaming (`File`, `Metadata`) is intentionally excluded so the crate remains freestanding `wasm32-unknown-unknown` compatible.
- Legacy binary little/big-endian `cpio` (`070707` binary 26-byte header) and thin GNU `ar` archives (`!<thin>\n`) are not implemented in `v0.1.0`.
- `CpioEntryView` is 96 bytes (`@derive(Copy)` with all 15 metadata and slice fields directly accessible); `blood-lint.json` explicitly allows `large_copy_struct` for this view type.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

All **43 tests** pass with `0` failures, `0` refusals, and `0` lint findings, including three
`@budget(max_heap_allocs: 0)` proofs, three `std.Tape` round-trip property suites, and zero-trap
fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ar` 0.9.0 + `cpio` 0.5.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`16288180135146607302`), ABBA interleaving, and `5×` liveness gates. Full harness and all 148 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 144-ar-cpio-archive Benchmark Workload (Unix `ar` GNU + BSD + Linux `cpio` Newc + CRC Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.177 ms/call | 0.196 ms/call | **Blood 1.11× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1816 KiB | 2212 KiB | -18% |
| **Native ELF binary** (stripped release) | 161.2 KiB | 315.6 KiB | -49% |
| **Release build time** (cold) | 2.1s | 4.1s | 2.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.183 ms/call | 0.208 ms/call | **Blood 1.14× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 27.8 KiB / **8.2 KiB** | 49.5 KiB / 20.5 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 9.2 KiB / **4.6 KiB** | 44.5 KiB / 20.3 KiB | -77% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=43 executed=43 passed=43 failed=0 skipped=0 refused=0` (0.75s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.11× faster natively** (`0.177 ms` vs `0.196 ms`) and **Blood is 1.14× faster in WASM32** (-77% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -18% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)). Independent clean-room Blood
implementation referencing `mdsteele/rust-ar` (`ar 0.9.0`, MIT) and `jcreekmore/cpio-rs`
(`cpio 0.5.0`, MIT) — see [NOTICE.md](NOTICE.md).
