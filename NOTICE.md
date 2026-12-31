# NOTICE

`fits_astro` (`Blood-Libs/fits-astro`) is an independent, clean-room pure Blood implementation of
the NASA Flexible Image Transport System (**FITS Standard Version 4.0**) container, image,
binary table, ASCII table, checksum, and writer codec.

## Upstream Reference Studied

- **Project:** `cds-astro/fitsrs` (crate `fitsrs` `0.4.1`)
  - **Repository:** <https://github.com/cds-astro/fitsrs>
  - **Commit SHA studied:** `f7b493292da0d581a32ed4365e1176cb75dfd9d6` (alongside the published crates.io `fitsrs 0.4.1` release)
  - **Original Author:** Matthieu Baumann (CDS — Centre de Données astronomiques de Strasbourg)
  - **Original License:** `Apache-2.0 OR MIT`

## Specifications Implemented

- **NASA FITS Standard Version 4.0** (IAU FITS Working Group, July 2016):
  - **§§4.1–4.4 (Header & Keyword Records):** 2,880-byte logical blocks (`36 × 80`-byte ASCII cards),
    `SIMPLE`/`XTENSION`/`END` structure, typed values (`Logical` `T`/`F`, `Int`, `Float` with
    Fortran `D`/`d` exponents, `String` with `''` quote escaping and trailing blank trimming,
    `Complex(f64, f64)`, `Undefined`), `COMMENT`, `HISTORY`, blank cards, and OGIP/FITS 4.0
    `CONTINUE` long-string continuation convention (§4.2.1.2).
  - **§4.4.2.7 (Checksum Convention):** 32-bit 1's-complement `DATASUM` accumulation and Seaman/Pence/Rots
    16-character ASCII `CHECKSUM` encoding and full-HDU verification.
  - **§5 & §7.1 (Primary & Image Extension HDUs):** Big-endian decoding for all six `BITPIX` types
    (`8`, `16`, `32`, `64`, `-32`, `-64`) with optional `BSCALE`/`BZERO` physical value scaling.
  - **§7.2 (ASCII Table Extension `TABLE`):** Fixed-width rows with `TBCOLn` and `TFORMn`
    (`Aw`, `Iw`, `Fw.d`, `Ew.d`, `Dw.d`), Fortran `D`/`d` exponents, implied decimals, and `0x20`
    data block padding.
  - **§7.3 (Binary Table Extension `BINTABLE`):** Fixed-width rows with full `TFORMn` repeat/type
    grammar (`L`, `X` MSB-first bits, `B`, `I`, `J`, `K`, `A`, `E`, `D`, `C`, `M`) and `P`/`Q`
    32-bit/64-bit variable-length array heap descriptors with `THEAP` / `PCOUNT` bounds checking.

## Notable Clean-Room Improvements vs `fitsrs 0.4.1`

- **True zero-allocation parsing & decoding:** `FitsView`, `HduIter`, `CardIter`, `HeaderView`,
  `ImageView` (all 6 `BITPIX` iterators + `decode_f64_into`), `BinTableView`/`BinTableRowIter`,
  `AsciiTableView`/`AsciiTableRowIter`, and `DATASUM`/`CHECKSUM` perform **0 heap allocations**
  (proven by `@budget(max_heap_allocs: 0)` in the Blood BIR VM).
- **FITS 4.0 §7.3.3.1 Logical (`L`) column fidelity:** `BinTableRow.read_logical` distinguishes
  `'T'` (`0x54` -> `.Some(true)`), `'F'` (`0x46` -> `.Some(false)`), and `0x00` (null -> `.None`),
  whereas `fitsrs 0.4.1` interprets `L` cells as `byte != 0`.
- **Full Complex header values, `DATASUM`/`CHECKSUM`, and Canonical Multi-HDU Writer:**
  `fits_astro` supports `(real, imag)` complex header values, FITS 4.0 checksum computation and
  verification, and full multi-HDU FITS writing (`FitsWriter`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
