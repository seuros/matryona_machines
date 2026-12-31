# Changelog

## [0.8.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.7.0...matryona-machines-v0.8.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* the `ruby` feature now exposes magnus 0.10 types. Gems must move their own magnus dependency to 0.10 at the same time.

### Features

* update magnus to 0.10 ([1183abd](https://github.com/seuros/matryona_machines/commit/1183abd8f83eabe4cb49a2d8e1809ccb1bfa3cc0))

## [0.7.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.6.0...matryona-machines-v0.7.0) (2026-11-19)


### Features

* add optional_instant, nil or a full-range instant ([6d73c7f](https://github.com/seuros/matryona_machines/commit/6d73c7f753496a9dfe654cb479b9b90d48cec813))

## [0.6.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.5.0...matryona-machines-v0.6.0) (2026-11-16)


### Features

* fix wrapped types' classes at init with Class::resolve_wrapped and Class::pin_wrapped ([b10e16b](https://github.com/seuros/matryona_machines/commit/b10e16b2b0253f0948f78ed7dda684581cde45e5))

## [0.5.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.4.0...matryona-machines-v0.5.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* refusal reasons, fencing and numeric helpers, registry! and sized!

### Features

* refusal reasons, fencing and numeric helpers, registry! and sized! ([36173f1](https://github.com/seuros/matryona_machines/commit/36173f1d4f08382dbf73d1d0455730e0b3efdce4))

## [0.4.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.3.0...matryona-machines-v0.4.0) (2026-11-14)


### Features

* unit-variant readback for mixed tables, symbol-or-struct and which_fields readers, optional_typed, lazy String and array messages, own_or_sibling, and delegating table arms ([6a94489](https://github.com/seuros/matryona_machines/commit/6a94489f1fff01ffc866cd7008a5bcb64e4210f7))

## [0.3.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.2.0...matryona-machines-v0.3.0) (2026-11-14)


### Features

* lazy-message exact readers, real/finite/boolean/integer_in/optional readers, which, Symbols::variant, names-only symbol tables for data variants, and exact String readers ([df63af2](https://github.com/seuros/matryona_machines/commit/df63af29b381563cac9f28e287ca27873da31d5e))

## [0.2.0](https://github.com/seuros/matryona_machines/compare/matryona-machines-v0.1.0...matryona-machines-v0.2.0) (2026-11-14)


### Features

* positive, optional and instant converters, exact readers for arrays, fields and typed data, Class::pin, same_class, a compiler-checked symbols! table and testing::unchanged ([31e936b](https://github.com/seuros/matryona_machines/commit/31e936b3d98366aa38a1467257c3f3ce743e749e))

## 0.1.0 (2026-11-14)


### Features

* shared binding glue and test support for the machines fleet ([fbbe25b](https://github.com/seuros/matryona_machines/commit/fbbe25b89352ac5dc4e7f8aaa2ced65e32bece3a))
