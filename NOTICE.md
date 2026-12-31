# NOTICE

`heck_case` (`Blood-Libs/heck-case`) is an independent, clean-room pure Blood
implementation of Unicode and ASCII case conversion and word-boundary
segmentation.

## Upstream Reference Studied

- **Project:** `withoutboats/heck` (crate `heck` `0.5.0`, 1.85B+ downloads on crates.io)
  - **Repository:** <https://github.com/withoutboats/heck>
  - **Crates.io `heck 0.5.0` VCS SHA (`.cargo_vcs_info.json`):** `070693322aee7c5c7fbee7c9964bf8d7d3a29c96`
  - **Original Authors / Maintainers:** Without Boats (`withoutboats`), Pascal Hertleif (`killercup`), and `heck` contributors
  - **Original License:** Dual-licensed under MIT OR Apache-2.0 (`MIT OR Apache-2.0`)

## Semantics Implemented

- **Word boundary segmentation (`words.blood`):** exact `WordMode` (`Boundary`,
  `Lowercase`, `Uppercase`) state machine matching `heck 0.5.0`: non-alphanumeric
  scalars separate words (folded; leading/trailing dropped), lowercase-mode
  followed by uppercase splits after the current scalar, and consecutive uppercase
  followed by lowercase splits before the final uppercase scalar
  (`XMLHttpRequest` -> `XML|Http|Request`).
- **All 8 canonical casings + aliases (`types.blood`, `convert.blood`):**
  `snake_case` (`snek_case`), `SHOUTY_SNAKE_CASE` (`SHOUTY_SNEK_CASE`),
  `kebab-case`, `SHOUTY-KEBAB-CASE`, `UpperCamelCase` (`PascalCase`),
  `lowerCamelCase`, `Title Case`, and `Train-Case`.
- **Full Unicode case properties & `SpecialCasing.txt` (`unicode.blood`):**
  exact Unicode `Alphabetic | Number`, `Lowercase`, and `Uppercase` classification
  across all 1,112,064 scalars, Greek final sigma (`Σ` -> `ς` at word end),
  Turkish `İ` (`U+0130` -> `i\u{0307}`), and all 102 unconditional multi-scalar
  `SpecialCasing.txt` uppercase expansions (including `ß` -> `SS`, `ﬀ..ﬆ`,
  Greek polytonic, and Armenian ligatures).

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
