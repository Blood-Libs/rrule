# NOTICE

This package (`rrule` for Blood v0.0.26) is an independent clean-room Blood port derived from and
modeled after the Rust `rrule` library (`rrule-rs/rrule`) and the iCalendar RFC 5545 specification.

## Upstream Reference

- **Repository:** https://github.com/rrule-rs/rrule
- **Version studied:** `0.14.0`
- **Commit studied:** `7fd9b98b5ecf86bc5c88551bd350affdad7898a4` (`2026-12-23`, *"Use simpler constructor to cast from chrono_tz::Tz"*)
- **Upstream License:** Dual-licensed under `MIT OR Apache-2.0`
- **Upstream Authors / Copyright:**
  - Copyright 2021 Fredrik Meringdal
  - Copyright 2021 Ralph Bisschops (`ralph.bisschops.dev@gmail.com`)
  - and contributors to `rrule-rs/rrule`

## Specification Reference

- **RFC 5545:** *Internet Calendaring and Scheduling Core Object Specification (iCalendar)*,
  Sections §3.1 (Content Lines / Folding), §3.3.5 (Date-Time), §3.3.10 (Recurrence Rule),
  and §3.8.5 (Recurrence Component Properties).
- **RFC 8536 / RFC 9636:** *The Time Zone Information Format (TZif)* (used in the pure-Blood TZif
  v1–v4 decoder in `src/tz.blood`).

## License of This Port

Distributed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)), compatible with
upstream `rrule-rs/rrule`. Original copyright and attribution notices are preserved in full.
This is an independent Blood implementation with zero Rust FFI, zero `unsafe`, and `caps: []`.
