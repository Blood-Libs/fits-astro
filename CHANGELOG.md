# Changelog

All notable changes to `fits_astro` (`Blood-Libs/fits-astro`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Checked Binary/ASCII Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `FitsError` taxonomy covering header, card syntax,
    dimension/overflow bounds, table schemas, heap bounds, and writer constraints.
  - Checked `u64` arithmetic (`checked_add_u64`, `checked_mul_u64`, `div_ceil_u64`, `align_up_2880`),
    indexed keyword matcher (`match_indexed_keyword`), and zero-alloc FITS integer/float parsers
    supporting Fortran `D`/`d` exponents (`parse_fits_i64`, `parse_fits_f64`).
- **FITS 4.0 Cards, Headers & HDU Streaming (`header.blood`):**
  - `@derive(Copy)` zero-allocation `FitsView`, `HduIter`, `HduView`, `HeaderView`, `CardIter`,
    `CardView`, `CardValue`, and `FitsStringView`.
  - Complete 80-byte card parser (`Logical`, `Int`, `Float` with Fortran `D`/`d`, `String` with
    `''` unescaping & FITS blank-string trimming, `Complex(f64, f64)`, `Undefined`, `COMMENT`,
    `HISTORY`, blank cards, OGIP/FITS 4.0 `CONTINUE` long strings, and `END`).
  - Typed HDU classification (`Primary`, `Image`/`IUEIMAGE`, `BinTable`, `AsciiTable`) and
    single-pass extraction of structural keywords (`SIMPLE`, `BITPIX`, `NAXIS`, `NAXIS1..n`,
    `PCOUNT`, `GCOUNT`, `BSCALE`, `BZERO`, `TFIELDS`, `THEAP`, `EXTEND`, `TFORMn`, `TTYPEn`,
    `TUNITn`, `TBCOLn`, `CHECKSUM`, `DATASUM`).
- **Zero-Copy Image Decoding (`image.blood`):**
  - `@derive(Copy)` big-endian pixel iterators for all 6 `BITPIX` types (`ImageU8Iter`,
    `ImageI16Iter`, `ImageI32Iter`, `ImageI64Iter`, `ImageF32Iter`, `ImageF64Iter`), tagged
    `ImagePixels`, random-access `.get(idx)`, optional `BSCALE`/`BZERO` physical scaling, and
    zero-alloc `ImageView.decode_f64_into`.
- **Zero-Alloc Binary & ASCII Table Decoders (`table.blood`):**
  - Full `BINTABLE` `TFORMn` parser (`L`, `X`, `B`, `I`, `J`, `K`, `A`, `E`, `D`, `C`, `M`,
    repeat counts `rT`, and `P`/`Q` 32-bit/64-bit variable-length heap descriptors).
  - Single-pass zero-alloc `BinTableSchema` (up to 64 columns inline) + `parse_schema_vec` (up to
    999 columns), `BinTableView`, `BinTableRowIter`, and typed `BinTableRow` cell readers with
    checked heap resolution (`read_var_array_desc`, `read_var_array_bytes`).
  - Complete `TABLE` ASCII Table parser (`TBCOLn` + `TFORMn` `Aw`/`Iw`/`Fw.d`/`Ew.d`/`Dw.d`),
    `AsciiTableView`, `AsciiTableSchema`, `AsciiTableRowIter`, and `AsciiTableRow` with Fortran
    `D`/`d` exponents and FITS 4.0 §7.2.5 implied decimals.
- **FITS 4.0 Checksums & Multi-HDU Writer (`writer.blood`):**
  - FITS 4.0 §4.4.2.7 32-bit 1's-complement `DATASUM` (`fits_checksum_u32`,
    `fits_checksum_accumulate`), Seaman/Pence/Rots 16-char ASCII `CHECKSUM` encoder
    (`encode_checksum_ascii`), and HDU verifiers (`verify_hdu_datasum`, `verify_hdu_checksum`).
  - `FitsHeaderBuilder` & `FitsWriter` emitting 2,880-byte-aligned multi-HDU FITS 4.0 files
    (Primary Image, Image Extension, Binary Table, ASCII Table) with automatic `''` escaping,
    `CONTINUE` long-string splitting, and optional `DATASUM`/`CHECKSUM` cards.
- **Verification Suite (`header_image_tests.blood`, `table_writer_tests.blood`, `property_tests.blood`):**
  - Unit tests, `@budget(max_heap_allocs: 0)` proofs across every reader/decoder/checksum path,
    `std.Tape` round-trip property tests across all 6 `BITPIX` types, and zero-trap fuzzing.
