# rrule (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rrule/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rrule/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rrule@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/rrule/](https://blood-libs.github.io/rrule/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.527 ms | 1.900 ms | **Blood 3.60× faster** |
| WASM32 `Oz` gz | 68.2 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 416.1 KiB / 1884 KiB | 3285.4 KiB / 5136 KiB | -87% ELF |
| LLVM Tests | 72/72 passed (2.52s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood iCalendar **RFC 5545** recurrence rule engine (`RRULE`, `EXRULE`, `RDATE`, `EXDATE`,
`RRuleSet`) for **Blood v0.0.26**, ported from [`rrule-rs/rrule`](https://github.com/rrule-rs/rrule)
(Apache-2.0).

- **`caps: []` & `0 unsafe`**: 100% pure library with zero I/O, zero FFI, and zero runtime
  dependencies (only `pkg/verify` in `test_deps`).
- **Target portability**: works identically on native, Blood VM (`--engine vm`), and
  `wasm32-unknown-unknown`.
- **Zero-regex hand-written parser**: strict RFC 5545 §3.1 line unfolding, typed errors
  (`fails { RRuleError }`), and faithful string round-trip serialization.
- **Full timezone & DST support without host syscalls**: UTC, floating time, fixed offsets,
  built-in IANA registry (with historical + modern DST transition regimes), arbitrary POSIX TZ
  strings (`Tz.from_posix`), and pure RFC 8536/9636 TZif v1–v4 binary parsing (`Tz.from_tzif`).

## Installation

Add via Blood package manager from a local path or Git repository:

```sh
blood pkg add github:Blood-Libs/rrule@v0.2.0
```

Or in `package.blood`:

```blood
Package {
    name: "my-calendar"
    deps: [
        Dep { name: "rrule", source: .Git { url: "https://github.com/Blood-Libs/rrule.git", tag: "v0.2.0" } }
    ]
}
```

## Quick Start

### Parsing and iterating an `RRuleSet`

```blood
namespace example

test "last business day of each month" {
    let set: rrule.RRuleSet = rrule.RRuleSet.parse(
        "DTSTART;TZID=America/New_York:20240101T090000\nRRULE:FREQ=MONTHLY;COUNT=4;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1"
    )?
    let res: rrule.RRuleResult = set.all(100u64)
    assert res.dates.len() == 4u64
    assert !res.limited
    assert res.dates[0u64].to_rfc3339_offset() == "2024-01-31T09:00:00-05:00"
    assert res.dates[1u64].to_rfc3339_offset() == "2024-02-29T09:00:00-05:00"
    assert res.dates[2u64].to_rfc3339_offset() == "2024-03-29T09:00:00-04:00"
    assert res.dates[3u64].to_rfc3339_offset() == "2024-04-30T09:00:00-04:00"
}
```

### Building programmatically & querying (`between`, `after`, `before`, `for`)

```blood
namespace example

test "programmatic builder and range queries" {
    let start: rrule.DateTime = rrule.DateTime.utc(2024i32, 1u8, 1u8, 9u8, 0u8, 0u8)?
    let rule: rrule.ValidatedRRule = rrule.RRule.new(.Weekly)
        .with_interval(2u16)
        .with_count(6u32)
        .with_week_start(.Sun)
        .with_by_weekday([.Every(.Mon), .Every(.Fri)])
        .validate(start)?

    let set: rrule.RRuleSet = rrule.RRuleSet.new(start)
        .add_rrule(move rule)
        .add_exdate(rrule.DateTime.utc(2024i32, 1u8, 5u8, 9u8, 0u8, 0u8)?)

    let lo: rrule.DateTime = rrule.DateTime.utc(2024i32, 1u8, 1u8, 0u8, 0u8, 0u8)?
    let hi: rrule.DateTime = rrule.DateTime.utc(2024i32, 1u8, 20u8, 0u8, 0u8, 0u8)?
    let window: Vec<rrule.DateTime> = set.between(lo, hi, true)
    assert window.len() == 3u64

    // Pull occurrences lazily with `std.Iter<DateTime>`
    for dt in set.iter() {
        let _iso: str = dt.to_rfc3339()
    }
}
```

## RFC 5545 & Upstream `rrule-rs` Parity Table

| Feature | RFC 5545 | `rrule-rs` (`0.14.0`) | `rrule` (Blood) | Notes |
|---|---|---|---|---|
| `FREQ` (`YEARLY`..`SECONDLY`, all 7) | §3.3.10 | Full | Full | Exact civil calendar (`std.time` Neri-Schneider arithmetic, `-10000..=10000`) |
| `INTERVAL` | §3.3.10 | Full | Full | Rejects `INTERVAL=0` |
| `COUNT` & `UNTIL` | §3.3.10 | Partial | **Full** | Enforces RFC 5545 mutual exclusion (`COUNT` + `UNTIL` rejected) |
| `WKST` (`MO`..`SU`) | §3.3.10 | Full | Full | Affects `WEEKLY` periods and `BYWEEKNO` |
| `BYMONTH` (`1..=12`) | §3.3.10 | Full | Full | Sorted & deduplicated |
| `BYMONTHDAY` (`-31..-1`, `1..31`) | §3.3.10 | Full (lost `-N` on Display) | **Full** | Preserves negative values on serialization round-trip |
| `BYYEARDAY` (`-366..-1`, `1..366`) | §3.3.10 | Full | Full | Leap-year aware (`366` / `-366`) |
| `BYWEEKNO` (`-53..-1`, `1..53`) | §3.3.10 | Full (Jan spillover bug) | **Full** | Fixes previous-year spillover length calculation |
| `BYDAY` (plain + ordinals `2MO`, `-1FR`, `1SU`) | §3.3.10 | Partial (`1MO`->`MO`, no union) | **Full** | Preserves `1MO` vs `MO`; supports mixed plain+ordinal union and `-5MO` |
| `BYHOUR`, `BYMINUTE`, `BYSECOND` | §3.3.10 | Full | Full | O(1)-memory cyclic-group loop detection for unreachable intervals |
| `BYSETPOS` (`-366..-1`, `1..366`) | §3.3.10 | Full | **Full** | Exact integer math (no float floor); validated before default fill |
| `BYEASTER` (extension) | Non-RFC | Feature-gated | Full | Always available via Gauss/Meeus algorithm |
| `DTSTART`, `RDATE`, `EXDATE`, `EXRULE` | §3.8.5 | Full (`exrule` feature) | **Full** | Always enabled; CRLF + RFC 5545 §3.1 line unfolding + quoted params |
| `RRuleSet` k-way merge | §3.8.5 | Merge (allows dups) | **Full** | Strictly ascending, deduplicated merge subtracting `EXDATE` & `EXRULE` with O(1) per-rule memory |
| Operations: `all`, `between`, `after`, `before`, `iter` | — | `all`, `after`/`before` filters | **Full** | Both point queries (`after`/`before`/`between`) and builder filters (`with_after`/`with_before`) + `std.Iter<DateTime>` |
| Timezones & DST | §3.3.5 | `chrono-tz` + system `Local` | **Full** | UTC, Floating, FixedOffset, built-in IANA DB (100+ zones w/ historical regimes), POSIX TZ, pure TZif v1–v4 binary parser |
| `RDATE;VALUE=PERIOD` | §3.8.5.2 | Not supported | Not supported | Documented limitation (same as upstream) |
| Serde / CLI binary | — | Optional features | N/A | Pure library package (`caps: []`) |

## Known Limitations

- **`RDATE;VALUE=PERIOD`:** Explicit duration/end-time period values in `RDATE` are not parsed
  (matches upstream `rrule-rs`).
- **Built-in IANA coverage:** The zero-I/O built-in registry covers ~120 widely used IANA zones and
  legacy aliases with accurate historical (e.g., US pre-2007 vs 2007+, EU 1981–1995 vs 1996+, Brazil
  historical vs post-2019) and modern DST transition rules. For obscure historical transitions or
  unlisted zones, callers can construct a `Tz` directly from a POSIX TZ string (`Tz.from_posix`) or
  any standard zoneinfo TZif v1–v4 binary payload (`Tz.from_tzif`) without leaving `caps: []`.
- **Host system `Local` timezone:** Because `rrule` is strictly `caps: []` (zero I/O and
  `wasm32-unknown-unknown` compatible), `Tz.local()` aliases RFC 5545 floating wall-clock time
  (`Tz.floating()`) rather than querying OS environment/files.

## Architecture

| File | Responsibility |
|---|---|
| `src/error.blood` | Typed `RRuleError`, `ParseError`, and `ValidationError` enums |
| `src/types.blood` | `Frequency`, `Weekday`, `NWeekday`, `TimeOfDay`, strict ASCII scanners |
| `src/tz.blood` | Pure `Tz`, `ZoneInfo`, `LocalResolve`, POSIX TZ evaluator, TZif v1–v4 decoder, built-in IANA DB |
| `src/datetime.blood` | Zoned `DateTime`, proleptic Gregorian helpers, strict & DST-lenient constructors, RFC 3339 / iCalendar formatters |
| `src/rrule.blood` | `RRule`, `ValidatedRRule`, fluent builder API, RFC 5545 serializer |
| `src/validator.blood` | RFC 5545 §3.3.10 semantic validation & `DTSTART` finalization |
| `src/parser.blood` | Zero-regex RFC 5545 content-line parser, line unfolder, parameter parser |
| `src/iter.blood` | `YearInfo`, `MonthInfo`, `CounterDate`, `BYSETPOS`, Gauss Easter, `RRuleIter` (`std.Iter<DateTime>`) |
| `src/rruleset.blood` | `RRuleSet`, `RRuleSetIter` (sorted deduplicated k-way merge), `all`/`between`/`after`/`before` |
| `src/lib.blood` | Top-level `parse_rule` and `parse_set` convenience functions |

## Running Checks & Tests

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rrule-rs/rrule` 0.14.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`18275278854181473741`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse 36 RFC 5545 `RRuleSet` definitions (UTC + `America/New_York`, `Europe/Berlin`, `America/Sao_Paulo` DST, `EXDATE`/`RDATE`, `BYSETPOS`, `BYWEEKNO`) and materialize up to 200 occurrences each.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.527 ms/call | 1.900 ms/call | **Blood 3.60× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `2.334 ms` → **`0.527 ms`** | — | **4.43× faster** (4.60× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1884 KiB | 5136 KiB | -63% |
| **Native ELF binary** (stripped release) | 416.1 KiB | 3285.4 KiB | -87% |
| **Release build time** (cold) | 4.3s | 13.0s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.044 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 291.4 KiB / **93.1 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 179.8 KiB / **68.2 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=72 executed=72 passed=72 failed=0 skipped=0 refused=0` (2.52s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, zero-alloc `TzKind.Builtin(u8)`, a 32-byte `Copy` `TzYearCache`, and stack `BitSet384` delivered a **4.43× speedup** (`2.334 ms` → `0.527 ms`), putting Blood **3.60× faster than Rust natively** with 87% smaller ELF (`416 KiB` vs `3.28 MB`) and 63% lower RSS, plus freestanding WASM32 (`68.2 KiB` Oz gz, `0` imports vs Rust's 11 `wasm-bindgen` imports).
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

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream `rrule-rs/rrule` attribution and copyright notices.
