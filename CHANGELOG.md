# Changelog

All notable changes to `ar_cpio_archive` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `ArchiveError` covering magic validation, truncated headers/entries,
    Unix `ar` `` `\n `` terminators, numeric fields, alignment padding, GNU `//` offsets, BSD
    `#1/<len>` bounds, symbol tables, `cpio` NUL-terminated names, CRC mismatches, missing
    `TRAILER!!!`, and writer bounds.
- **Unix `ar` codec (`ar.blood`):**
  - Zero-allocation `@derive(Copy)` `ArIter` and `ArEntryView` supporting **Common / Debian `.deb`**,
    **GNU SVR4** (`/` short names, `//` long-name table with `/\n`, `\n`, and MS `.lib` `\0`
    terminators, `-1` mtime, blank UID/GID, `0o` octal prefix), and **BSD / Darwin** (`#1/<len>`
    inline NUL-padded filenames and spaces).
  - Zero-allocation `@derive(Copy)` `ArSymbolIter`, `ArSymbolView`, and `scan_ar_symbols` covering
    GNU 32-bit (`/`), GNU 64-bit (`/SYM64/`), and BSD (`__.SYMDEF` / `__.SYMDEF SORTED`) symbol
    lookup tables.
  - `ArHeader`, `ArBuilder` (auto Common/BSD and strict Common `.deb` modes), and `GnuArBuilder`
    (automatic deduplicated `//` string table for names `> 15` bytes or containing spaces).
- **Linux `cpio` codec (`cpio.blood`):**
  - Zero-allocation `@derive(Copy)` `CpioIter` and `CpioEntryView` supporting **SVR4 Newc (`070701`)**,
    **SVR4 CRC (`070702`)** with strict or optional 32-bit wrapping byte-sum checksum verification
    (`cpio_checksum`), and **Portable ASCII ODC (`070707`)** (76-byte octal header with 33-bit
    `mtime`/`filesize`).
  - Support for dracut-cpio multi-NUL name padding, `CpioModeFileType` (`S_IFMT` decoding/encoding),
    and concatenated initramfs streams (`CpioIter.advance_concatenated`).
  - Streaming `CpioBuilder` and `CpioEntryMeta` emitting Newc (`070701`), CRC (`070702` with
    automatic checksums), and ODC (`070707`) archives terminated with canonical `TRAILER!!!`.
- **Verification suite (43 tests):**
  - 21 tests in `ar_tests.blood`, 15 tests in `cpio_tests.blood`, and 7 tests in
    `property_tests.blood` including three `@budget(max_heap_allocs: 0)` proofs, three `std.Tape`
    round-trip property suites, and zero-trap fuzzing.
