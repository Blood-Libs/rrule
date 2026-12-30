# Changelog

All notable changes to `rrule` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Performance
- **Zero-allocation built-in IANA timezones (`src/tz.blood`)**: replaced heap-allocated
  `Vec<TzRegime>` + repeated POSIX string parsing with a compact static `TzKind.Builtin(u8)`
  registry covering all historical and modern Northern/Southern hemisphere DST rules, eliminating
  per-occurrence heap clones on `DateTime`.
- **Per-year DST transition cache (`TzYearCache`)**: cached the active year's spring-forward and
  fall-back boundaries inside `RRuleIter`, resolving lenient DST occurrences in 3–4 integer
  comparisons instead of recomputing 5-year POSIX transition tables per occurrence.
- **O(log N) TZif local-time resolution**: switched `tzif_resolve_local` to binary search over
  sorted transition timestamps and deferred `ZoneInfo` clones until matched.
- **Zero-allocation `YearInfo` & `MonthInfo` (`src/cal_tables.blood`, `src/iter.blood`)**:
  replaced per-year `Vec` calendar masks with static lookup tables (`MONTH_MASK_*`,
  `MONTH_DAY_MASK_*`, `NEG_MONTH_DAY_ABS_*`, `WD_LUT`) and 48-byte `BitSet384` stack bitsets;
  added precomputed `RuleMasks` bitmasks, reusable `dayset`/`timeset` buffers, fast same-year
  calendar stepping, and `BYMONTH`/`BYEASTER` range narrowing.
- **Single-rule `RRuleSet.all` fast path & cached merge timestamps (`src/rruleset.blood`)**:
  bypassed k-way merge overhead when `rrules.len() == 1 && exrules.is_empty() && rdates.is_empty()`,
  cached UTC timestamps alongside buffered occurrences across `RRuleIter` and `RRuleSetIter`,
  and pre-sized output vectors.
- **Zero-split RFC 5545 parser fast paths (`src/parser.blood`, `src/validator.blood`)**:
  added SIMD `std.bytes.find_byte` unfolding detection and single-pass `[u8]` scanning for rule
  parameters and comma-separated value lists without intermediate `Vec<str>` / `Vec<KvEntry>` allocations.

### Added
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native
  test suites, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Regression tests covering built-in historical & Southern hemisphere DST transitions,
  single-rule `RRuleSet.all` fast-path parity (including DST gap deduplication, `EXDATE`,
  `with_after`/`with_before`, and `limit=0`), cross-year weekly boundaries, and single-pass parsing.

## [0.1.0] - 2026-12-29

### Added
- Initial pure-Blood RFC 5545 recurrence rule engine (`RRULE`, `EXRULE`, `RDATE`, `EXDATE`,
  `RRuleSet`) ported from `rrule-rs/rrule` with full POSIX TZ, RFC 8536/9636 TZif v1–v4, and
  built-in IANA timezone support (`caps: []`, zero `unsafe`, wasm32-compatible).
