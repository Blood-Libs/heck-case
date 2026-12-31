# Changelog

All notable changes to `heck_case` (`Blood-Libs/heck-case`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types (`types.blood`):** `CaseKind` enum (`Snake`, `ShoutySnake`, `Kebab`,
  `ShoutyKebab`, `UpperCamel`, `LowerCamel`, `Title`, `Train`, plus `pascal()`,
  `snek()`, `shouty_snek()`, `separator()`, `name()`), zero-allocation `CaseError` /
  `CaseErrorKind.BufferTooSmall`, and `WordSpan`.
- **Compact Unicode & ASCII Tables (`unicode.blood`):** 256-byte `ASCII_CLS` LUT,
  304-byte O(1) 2-bit table for `U+0080..=U+052F` (Latin, Greek, Cyrillic),
  16-checkpoint delta-varint `Lowercase` and `Uppercase` tables for `>= U+0530`,
  `U+0130` (`İ` -> `i\u{0307}`), and all 102 unconditional `SpecialCasing.txt`
  multi-scalar uppercase expansions (`ß` -> `SS`, `ﬀ..ﬆ`, polytonic Greek,
  Armenian ligatures).
- **Zero-Allocation Word Segmentation (`words.blood`):** `next_word_span`, `WordIter`
  (`std.Iter<WordSpan>`, `next_span`, `next_view`), `words`, `words_views`,
  `split_words`, and `word_count` matching `heck 0.5.0` `WordMode` rules.
- **High-Performance Dual API (`convert.blood`):** single-pass pure-ASCII fast path
  and full Unicode zero-allocation engine backing `to_snake_case_into`,
  `to_snek_case_into`, `to_shouty_snake_case_into`, `to_shouty_snek_case_into`,
  `to_kebab_case_into`, `to_shouty_kebab_case_into`, `to_upper_camel_case_into`,
  `to_pascal_case_into`, `to_lower_camel_case_into`, `to_title_case_into`,
  `to_train_case_into`, `convert_into`, `converted_len`, and owned `str` wrappers.
- **Verification Suite:** 64 tests across `heck_case_tests.blood` and
  `budget_property_tests.blood` porting 100% of `heck 0.5.0` upstream unit tests,
  5 `@budget(max_heap_allocs: 0)` proofs, 8 `std.Tape` property tests, and 3
  zero-trap fuzz suites.
