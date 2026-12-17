# vfnv

Verified 64-bit FNV-1a for `fnv` 1.0.7. The native crate retains the upstream
hasher and builder, plus the map and set aliases under the default `std` feature.
The indexed loop replaces the upstream iterator. Proofs erase from native builds.

Verus checks `Default`, `with_key`, `Hasher::write` and `Hasher::finish` on
`FnvHasher` itself via `#[verus_verify]` and `#[verus_spec]`. The loop invariant
relates each consumed prefix to the XOR-then-multiply fold modulo 2⁶⁴ defined in
`src/lib.rs`. For every initial state, `lemma_streaming` proves that two writes
equal one concatenated write. `lemma_upstream_vectors` proves the empty, `a` and
`foobar` vectors by computation. There are no crate-local trust exceptions.

With a Rust/Verus toolchain on `PATH` (or configured via `VERIKIT_VERUS_BIN` and
`VERIKIT_RUSTC_TOOLCHAIN`):

```sh
cargo vk check-all
cargo vk test --no-default-features
```

`cargo vk` pulls [verikit](https://github.com/StellunaCitron/verikit) automatically
via `xtask/Cargo.toml` (no sibling checkout or Python required). `check-all` runs
native tests, full verification, audit, coverage and defect checks. Reports are in
`reports/`. Inline `#[cfg(test)]` suites are stripped from the mainline line budget
and run natively via `cargo vk test`.
