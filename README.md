# `heck_case` — Pure Blood Zero-Alloc Unicode & ASCII Case Conversion Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/heck-case/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/heck-case/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/heck-case@v0.1.0 --name heck_case`
> **Docs & Benchmarks:** [blood-libs.github.io/heck-case/](https://blood-libs.github.io/heck-case/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 6.218 ms | 20.564 ms | **Blood 3.31× faster** |
| WASM32 `Oz` gz | 9.9 KiB | 18.5 KiB | -46% |
| Native ELF / RSS | 178.6 KiB / 2128 KiB | 333.0 KiB / 2124 KiB | -46% ELF |
| LLVM Tests | 64/64 passed (0.95s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Unicode & ASCII case conversion library** in pure
**Blood `v0.0.26`** with 100% semantic parity against
[`withoutboats/heck`](https://github.com/withoutboats/heck)
(`heck 0.5.0`, 1.85B+ downloads, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **All 8 Canonical Casings + 3 Aliases (`types.blood`, `convert.blood`):**
  - `snake_case` (`to_snake_case`, `to_snake_case_into`) + `snek_case` alias (`to_snek_case`, `to_snek_case_into`)
  - `SHOUTY_SNAKE_CASE` (`to_shouty_snake_case`, `to_shouty_snake_case_into`) + `SHOUTY_SNEK_CASE` alias (`to_shouty_snek_case`, `to_shouty_snek_case_into`)
  - `kebab-case` (`to_kebab_case`, `to_kebab_case_into`)
  - `SHOUTY-KEBAB-CASE` (`to_shouty_kebab_case`, `to_shouty_kebab_case_into`)
  - `UpperCamelCase` (`to_upper_camel_case`, `to_upper_camel_case_into`) + `PascalCase` alias (`to_pascal_case`, `to_pascal_case_into`)
  - `lowerCamelCase` (`to_lower_camel_case`, `to_lower_camel_case_into`)
  - `Title Case` (`to_title_case`, `to_title_case_into`)
  - `Train-Case` (`to_train_case`, `to_train_case_into`)
  - Dynamic dispatch: `CaseKind` enum (`@derive(Copy, Eq, Hash, Show)`), `convert(kind, s)`, `convert_into(kind, input, mut out)`, `converted_len(kind, input)`.
- **Zero-Allocation Word Segmentation (`words.blood`):**
  - `WordIter` (`words(s)` implementing `std.Iter<WordSpan>` + `WordIter.next_view()` returning zero-copy `view str` slices), `next_word_span(input, mut cursor)`, `words_views(s)`, `split_words(s)`, and `word_count(input)`.
  - Exact `heck 0.5.0` `WordMode` boundary semantics (`XMLHttpRequest` -> `XML|Http|Request`, `ABC123dEEf456FOO` -> `ABC123d|E|Ef456|FOO`, `99BOTTLES` -> `99bottles`).
- **Single-Pass ASCII Fast Path & Full Unicode Engine (`unicode.blood`, `convert.blood`):**
  - **Pure ASCII fast path:** single-pass byte engine driven by a 256-byte `ASCII_CLS` LUT with compile-time `(sep, word_mode)` specialization — zero UTF-8 decoding, zero pre-scans, zero heap allocations.
  - **Full Unicode parity:** O(1) 2-bit table (`304 B`) for Latin-1, Latin Ext-A/B, IPA, Greek & Cyrillic (`U+0080..=U+052F`) + checkpointed delta-varint range tables (`1.6 KiB`) covering all 1,112,064 scalars, Greek final sigma (`XΣXΣ` -> `xσxς`), Turkish `İ` (`U+0130` -> `i\u{0307}`), and all 102 unconditional `SpecialCasing.txt` multi-scalar uppercase expansions (`ß` -> `SS`, `baﬄe` -> `BAFFLE`, polytonic Greek, Armenian ligatures).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** every `*_into` function (ASCII, Unicode, and tight-buffer `CaseError` paths), `convert_into`, `converted_len`, `next_word_span`, `word_count`, and `WordIter` pass `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Verified & fuzz-hardened:** 64 tests across `heck_case_tests.blood` and `budget_property_tests.blood` porting 100% of upstream `heck 0.5.0` unit tests and doc examples, 5 `@budget(max_heap_allocs: 0)` proofs, 8 `std.Tape` property tests (including fast-path vs Unicode-path bit-exact equivalence), and 3 zero-trap fuzz suites validating UTF-8 output on arbitrary raw bytes.

## Installation

Add `heck_case` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "heck_case", git: "https://github.com/Blood-Libs/heck-case", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Owned String Conversions

```blood
assert heck_case.to_snake_case("XMLHttpRequest") == "xml_http_request"
assert heck_case.to_shouty_snake_case("XΣXΣ baﬄe") == "XΣXΣ_BAFFLE"
assert heck_case.to_kebab_case("MixedUP CamelCase") == "mixed-up-camel-case"
assert heck_case.to_upper_camel_case("snake_case") == "SnakeCase"
assert heck_case.to_lower_camel_case("SHOUTY_SNAKE_CASE") == "shoutySnakeCase"
assert heck_case.to_title_case("hello_world") == "Hello World"
assert heck_case.to_train_case("hello_world") == "Hello-World"
```

### Zero-Alloc Buffer Conversions & Word Iteration

```blood
let buf: [u8; 64] = [0u8; 64]
let n: u64 = heck_case.to_snake_case_into("HTTP2ServerConfig", mut buf)?
assert std.bytes.eq(buf[0u64..n], "http2_server_config")

let it: heck_case.WordIter = heck_case.words("XMLHttpRequest")
assert it.next_view() == .Some("XML")
assert it.next_view() == .Some("Http")
assert it.next_view() == .Some("Request")
assert it.next_view() == .None
```

## Parity & Coverage vs Upstream `heck 0.5.0`

| Capability | Upstream `heck 0.5.0` | `heck_case` `v0.1.0` |
|---|---|---|
| `snake_case` / `snek_case` | Yes (`ToSnakeCase`, `AsSnakeCase`, `ToSnekCase`) | Yes (`to_snake_case`, `to_snake_case_into`, `to_snek_case`) |
| `SHOUTY_SNAKE_CASE` / `SHOUTY_SNEK_CASE` | Yes (`ToShoutySnakeCase`, `AsShoutySnakeCase`, `ToShoutySnekCase`) | Yes (`to_shouty_snake_case`, `to_shouty_snake_case_into`, `to_shouty_snek_case`) |
| `kebab-case` & `SHOUTY-KEBAB-CASE` | Yes (`ToKebabCase`, `ToShoutyKebabCase`) | Yes (`to_kebab_case*`, `to_shouty_kebab_case*`) |
| `UpperCamelCase` / `PascalCase` & `lowerCamelCase` | Yes (`ToUpperCamelCase`, `ToPascalCase`, `ToLowerCamelCase`) | Yes (`to_upper_camel_case*`, `to_pascal_case*`, `to_lower_camel_case*`) |
| `Title Case` & `Train-Case` | Yes (`ToTitleCase`, `ToTrainCase`) | Yes (`to_title_case*`, `to_train_case*`) |
| Unicode word boundaries, final sigma `ς`, `SpecialCasing.txt` | Yes (`core::char`) | Yes (100% parity, 3 KiB tables, O(1) Latin/Greek/Cyrillic) |
| Zero-alloc output without `fmt::Formatter` | `As*Case` + `fmt::Write` | Direct `to_*_into` (`@budget(max_heap_allocs: 0)`) + `converted_len` |
| Zero-alloc word segmentation iterator | Internal `transform` only | Public `WordIter`, `next_word_span`, `words_views`, `word_count` |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `heck` 0.5.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`14176857851892108746`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 275-heck-case Benchmark Workload (8-Mode Unicode & ASCII Identifier Case Conversion)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 6.218 ms/call | 20.564 ms/call | **Blood 3.31× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2128 KiB | 2124 KiB | 0% |
| **Native ELF binary** (stripped release) | 178.6 KiB | 333.0 KiB | -46% |
| **Release build time** (cold) | 2.2s | 2.6s | 1.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 7.564 ms/call | 41.181 ms/call | **Blood 5.44× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 39.4 KiB / **10.5 KiB** | 53.6 KiB / 19.8 KiB | -47% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 29.6 KiB / **9.9 KiB** | 41.7 KiB / 18.5 KiB | -46% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=64 executed=64 passed=64 failed=0 skipped=0 refused=0` (0.95s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.31× faster natively** (`6.218 ms` vs `20.564 ms`) and **Blood is 5.44× faster in WASM32** (-46% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and 0% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
