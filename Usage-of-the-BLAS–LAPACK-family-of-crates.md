This page explains how the [BLAS]–[LAPACK] family of crates is supposed to be used.

There are three types of crates:

* wrappers,
* bindings, and
* implementations.

Wrappers operate on Rust types, such as `isize` and `f32`, whereas bindings operate on C types from `libc`, such as `c_int` and `c_float`. Internally, wrappers invoke the corresponding bindings, which has no significant overhead in practice. Implementations compile (if needed) and link to particular implementations of BLAS and LAPACK.

In order to be able to work with the chosen wrapper/binding crate, one has to choose an implementation crate as well and add it to the `dependencies` section in `Cargo.toml` along with the wrapper/binding crate. For instance, `Cargo.toml` might look as follows:

```toml
[dependencies]
blas = "0.19"
openblas-src = "0.5"
```

Remember to mention the implementation crate in the source code as well. For instance, `lib.rs` or `main.rs` might look as follows: 

```rust
extern crate blas;
extern crate openblas_src;
```

The following three sections list the available wrapper, binding, and implementation crates.

# Wrappers

The following crates provide wrappers for BLAS and LAPACK:

* [blas][blas-repository-url] [![Package][blas-package-img]][blas-package-url] [![Documentation][blas-documentation-img]][blas-documentation-url] [![Build][blas-build-img]][blas-build-url] (Fortran)

* [cblas][cblas-repository-url] [![Package][cblas-package-img]][cblas-package-url] [![Documentation][cblas-documentation-img]][cblas-documentation-url] [![Build][cblas-build-img]][cblas-build-url] (C)

* [lapack][lapack-repository-url] [![Package][lapack-package-img]][lapack-package-url] [![Documentation][lapack-documentation-img]][lapack-documentation-url] [![Build][lapack-build-img]][lapack-build-url] (Fortran)

* [lapacke][lapacke-repository-url] [![Package][lapacke-package-img]][lapacke-package-url] [![Documentation][lapacke-documentation-img]][lapacke-documentation-url] [![Build][lapacke-build-img]][lapacke-build-url] (C)

The `blas` and `cblas` crates contain BLAS functions, whereas `lapack` and `lapacke` contain LAPACK functions. The `blas` and `lapack` crates contain Fortran functions, whereas `cblas` and `lapacke` contain C functions.

# Bindings

The following crates provide bindings to BLAS and LAPACK:

* [blas-sys][blas-sys-repository-url] [![Package][blas-sys-package-img]][blas-sys-package-url] [![Documentation][blas-sys-documentation-img]][blas-sys-documentation-url] [![Build][blas-sys-build-img]][blas-sys-build-url] (Fortran)

* [cblas-sys][cblas-sys-repository-url] [![Package][cblas-sys-package-img]][cblas-sys-package-url] [![Documentation][cblas-sys-documentation-img]][cblas-sys-documentation-url] [![Build][cblas-sys-build-img]][cblas-sys-build-url] (C)

* [lapack-sys][lapack-sys-repository-url] [![Package][lapack-sys-package-img]][lapack-sys-package-url] [![Documentation][lapack-sys-documentation-img]][lapack-sys-documentation-url] [![Build][lapack-sys-build-img]][lapack-sys-build-url] (Fortran)

* [lapacke-sys][lapacke-sys-repository-url] [![Package][lapacke-sys-package-img]][lapacke-sys-package-url] [![Documentation][lapacke-sys-documentation-img]][lapacke-sys-documentation-url] [![Build][lapacke-sys-build-img]][lapacke-sys-build-url] (C)

The separation here is analogous to the one described in the previous section.

# Implementations

The following crates provide implementations of BLAS and LAPACK:

* [accelerate-src][accelerate-src-repository-url] [![Package][accelerate-src-package-img]][accelerate-src-package-url] [![Build][accelerate-src-build-img]][accelerate-src-build-url] ([Apple][accelerate], macOS only, no LAPACKE)

* [netlib-src][netlib-src-repository-url] [![Package][netlib-src-package-img]][netlib-src-package-url] [![Build][netlib-src-build-img]][netlib-src-build-url] ([Netlib])

* [openblas-src][openblas-src-repository-url] [![Package][openblas-src-package-img]][openblas-src-package-url] [![Build][openblas-src-build-img]][openblas-src-build-url] ([OpenBLAS])

In addition, the following crates are meant to simplify the selection of an implementation:

* [blas-src][blas-src-repository-url] [![Package][blas-src-package-img]][blas-src-package-url] [![Build][blas-src-build-img]][blas-src-build-url]

* [lapack-src][lapack-src-repository-url] [![Package][lapack-src-package-img]][lapack-src-package-url] [![Build][lapack-src-build-img]][lapack-src-build-url]

[blas]: https://en.wikipedia.org/wiki/BLAS
[lapack]: https://en.wikipedia.org/wiki/LAPACK

[blas-build-img]: https://travis-ci.org/blas-lapack-rs/blas.svg?branch=master
[blas-build-url]: https://travis-ci.org/blas-lapack-rs/blas
[blas-documentation-img]: https://docs.rs/blas/badge.svg
[blas-documentation-url]: https://docs.rs/blas
[blas-package-img]: https://img.shields.io/crates/v/blas.svg
[blas-package-url]: https://crates.io/crates/blas
[blas-repository-url]: https://github.com/blas-lapack-rs/blas

[cblas-build-img]: https://travis-ci.org/blas-lapack-rs/cblas.svg?branch=master
[cblas-build-url]: https://travis-ci.org/blas-lapack-rs/cblas
[cblas-documentation-img]: https://docs.rs/cblas/badge.svg
[cblas-documentation-url]: https://docs.rs/cblas
[cblas-package-img]: https://img.shields.io/crates/v/cblas.svg
[cblas-package-url]: https://crates.io/crates/cblas
[cblas-repository-url]: https://github.com/blas-lapack-rs/cblas

[lapack-build-img]: https://travis-ci.org/blas-lapack-rs/lapack.svg?branch=master
[lapack-build-url]: https://travis-ci.org/blas-lapack-rs/lapack
[lapack-documentation-img]: https://docs.rs/lapack/badge.svg
[lapack-documentation-url]: https://docs.rs/lapack
[lapack-package-img]: https://img.shields.io/crates/v/lapack.svg
[lapack-package-url]: https://crates.io/crates/lapack
[lapack-repository-url]: https://github.com/blas-lapack-rs/lapack

[lapacke-build-img]: https://travis-ci.org/blas-lapack-rs/lapacke.svg?branch=master
[lapacke-build-url]: https://travis-ci.org/blas-lapack-rs/lapacke
[lapacke-documentation-img]: https://docs.rs/lapacke/badge.svg
[lapacke-documentation-url]: https://docs.rs/lapacke
[lapacke-package-img]: https://img.shields.io/crates/v/lapacke.svg
[lapacke-package-url]: https://crates.io/crates/lapacke
[lapacke-repository-url]: https://github.com/blas-lapack-rs/lapacke

[blas-sys-build-img]: https://travis-ci.org/blas-lapack-rs/blas-sys.svg?branch=master
[blas-sys-build-url]: https://travis-ci.org/blas-lapack-rs/blas-sys
[blas-sys-documentation-img]: https://docs.rs/blas-sys/badge.svg
[blas-sys-documentation-url]: https://docs.rs/blas-sys
[blas-sys-package-img]: https://img.shields.io/crates/v/blas-sys.svg
[blas-sys-package-url]: https://crates.io/crates/blas-sys
[blas-sys-repository-url]: https://github.com/blas-lapack-rs/blas-sys

[cblas-sys-build-img]: https://travis-ci.org/blas-lapack-rs/cblas-sys.svg?branch=master
[cblas-sys-build-url]: https://travis-ci.org/blas-lapack-rs/cblas-sys
[cblas-sys-documentation-img]: https://docs.rs/cblas-sys/badge.svg
[cblas-sys-documentation-url]: https://docs.rs/cblas-sys
[cblas-sys-package-img]: https://img.shields.io/crates/v/cblas-sys.svg
[cblas-sys-package-url]: https://crates.io/crates/cblas-sys
[cblas-sys-repository-url]: https://github.com/blas-lapack-rs/cblas-sys

[lapack-sys-build-img]: https://travis-ci.org/blas-lapack-rs/lapack-sys.svg?branch=master
[lapack-sys-build-url]: https://travis-ci.org/blas-lapack-rs/lapack-sys
[lapack-sys-documentation-img]: https://docs.rs/lapack-sys/badge.svg
[lapack-sys-documentation-url]: https://docs.rs/lapack-sys
[lapack-sys-package-img]: https://img.shields.io/crates/v/lapack-sys.svg
[lapack-sys-package-url]: https://crates.io/crates/lapack-sys
[lapack-sys-repository-url]: https://github.com/blas-lapack-rs/lapack-sys

[lapacke-sys-build-img]: https://travis-ci.org/blas-lapack-rs/lapacke-sys.svg?branch=master
[lapacke-sys-build-url]: https://travis-ci.org/blas-lapack-rs/lapacke-sys
[lapacke-sys-documentation-img]: https://docs.rs/lapacke-sys/badge.svg
[lapacke-sys-documentation-url]: https://docs.rs/lapacke-sys
[lapacke-sys-package-img]: https://img.shields.io/crates/v/lapacke-sys.svg
[lapacke-sys-package-url]: https://crates.io/crates/lapacke-sys
[lapacke-sys-repository-url]: https://github.com/blas-lapack-rs/lapacke-sys

[accelerate-src-build-img]: https://travis-ci.org/blas-lapack-rs/accelerate-src.svg?branch=master
[accelerate-src-build-url]: https://travis-ci.org/blas-lapack-rs/accelerate-src
[accelerate-src-package-img]: https://img.shields.io/crates/v/accelerate-src.svg
[accelerate-src-package-url]: https://crates.io/crates/accelerate-src
[accelerate-src-repository-url]: https://github.com/blas-lapack-rs/accelerate-src

[netlib-src-build-img]: https://travis-ci.org/cmr/netlib-src.svg?branch=master
[netlib-src-build-url]: https://travis-ci.org/cmr/netlib-src
[netlib-src-package-img]: https://img.shields.io/crates/v/netlib-src.svg
[netlib-src-package-url]: https://crates.io/crates/netlib-src
[netlib-src-repository-url]: https://github.com/cmr/netlib-src

[openblas-src-build-img]: https://travis-ci.org/cmr/openblas-src.svg?branch=master
[openblas-src-build-url]: https://travis-ci.org/cmr/openblas-src
[openblas-src-package-img]: https://img.shields.io/crates/v/openblas-src.svg
[openblas-src-package-url]: https://crates.io/crates/openblas-src
[openblas-src-repository-url]: https://github.com/cmr/openblas-src

[accelerate]: https://developer.apple.com/reference/accelerate
[netlib]: http://www.netlib.org/
[openblas]: http://www.openblas.net/

[blas-src-build-img]: https://travis-ci.org/blas-lapack-rs/blas-src.svg?branch=master
[blas-src-build-url]: https://travis-ci.org/blas-lapack-rs/blas-src
[blas-src-package-img]: https://img.shields.io/crates/v/blas-src.svg
[blas-src-package-url]: https://crates.io/crates/blas-src
[blas-src-repository-url]: https://github.com/blas-lapack-rs/blas-src

[lapack-src-build-img]: https://travis-ci.org/blas-lapack-rs/lapack-src.svg?branch=master
[lapack-src-build-url]: https://travis-ci.org/blas-lapack-rs/lapack-src
[lapack-src-package-img]: https://img.shields.io/crates/v/lapack-src.svg
[lapack-src-package-url]: https://crates.io/crates/lapack-src
[lapack-src-repository-url]: https://github.com/blas-lapack-rs/lapack-src