# `rubbl_core`

This crate defines some core types used by the Rubbl framework:

- I/O helpers
- Error handling
- Numeric array types

# Crate Duplication

This crate depends on several foundational crates that your upstream project may
also explicitly depend on:

- [`anyhow`] 1.0 (optionally)
- [`byteorder`] 1.5
- [`clap`] 4.6 (optionally)
- [`ndarray`] 0.17.2
- [`num-complex`] 0.4.6
- [`termcolor`] 1.4 (optionally)
- [`thiserror`] 2.0

[`anyhow`]: https://crates.io/crates/anyhow/
[`byteorder`]: https://crates.io/crates/byteorder/
[`clap`]: https://crates.io/crates/clap/
[`ndarray`]: https://crates.io/crates/ndarray/
[`num-complex`]: https://crates.io/crates/num-complex/
[`termcolor`]: https://crates.io/crates/termcolor/
[`thiserror`]: https://crates.io/crates/thiserror/

If your project depends on a version of one of these crates that is not
compatible with the version required by *this* crate, Cargo will include
multiple versions of it in your build. These duplicates have the same name but
cannot be intermixed. *This is especially relevant for the pre-1.0
dependencies,* because according to [semver], versions `0.X` and `0.(X+1)` of a
crate are *not* considered compatible. (Technically, even `0.X.Y` and
`0.X.(Y+1)` are not considered compatible, but Rust relaxes this constraint.)

Unfortunately, due to [limitations in Cargo's current resolver][1], this crate
has to specify a narrow compatibility range for these dependencies. So, be
careful to match your version requirements to the ones appropriate to the
version of `rubbl_core` that you are using. The command [`cargo tree -d`][2]
will display any duplicates in your dependency tree. If absolutely necessary,
this crate re-exports some of its key dependencies, which can be used to “name”
them in a reliable way even if they are duplicated elsewhere.

[semver]: https://semver.org/
[1]: https://github.com/rust-lang/cargo/issues/9029
[2]: https://doc.rust-lang.org/cargo/commands/cargo-tree.html