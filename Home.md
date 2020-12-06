This page gives an overview of the [BLAS][blas-wiki]–[LAPACK][lapack-wiki] family of packages.

There are three types of packages:

* wrappers,
* bindings, and
* sources.

Wrappers operate on Rust types, such as `isize` and `f32`, whereas bindings operate on C types from `libc`, such as `c_int` and `c_float`. Internally, wrappers invoke the corresponding bindings with as little overhead as possible. Sources compile (if needed) and link to particular implementations of BLAS and LAPACK.

In order to be able to work with the chosen wrapper/binding package, one has to choose a source package as well and add it to the `dependencies` section in `Cargo.toml` along with the wrapper/binding package. For instance, `Cargo.toml` might look as follows:

```toml
[dependencies]
blas = "0.20"
openblas-src = "0.9"
```

Remember to mention the source package in the code as well. For instance, `main.rs` might look as follows: 

```rust
extern crate blas;
extern crate openblas_src;
```

The following sections list the available wrapper, binding, and source packages.

# Wrappers

The following packages provide wrappers for BLAS and LAPACK:

* [blas] [![Package][blas-package-img]][blas-package-url] [![Documentation][blas-documentation-img]][blas-documentation-url] [![Build][blas-build-img]][blas-build-url] (Fortran)

* [cblas] [![Package][cblas-package-img]][cblas-package-url] [![Documentation][cblas-documentation-img]][cblas-documentation-url] [![Build][cblas-build-img]][cblas-build-url] (C)

* [lapack] [![Package][lapack-package-img]][lapack-package-url] [![Documentation][lapack-documentation-img]][lapack-documentation-url] [![Build][lapack-build-img]][lapack-build-url] (Fortran)

* [lapacke] [![Package][lapacke-package-img]][lapacke-package-url] [![Documentation][lapacke-documentation-img]][lapacke-documentation-url] [![Build][lapacke-build-img]][lapacke-build-url] (C)

The `blas` and `cblas` packages contain BLAS functions, whereas `lapack` and `lapacke` contain LAPACK functions. The `blas` and `lapack` packages contain Fortran functions, whereas `cblas` and `lapacke` contain C functions.

# Bindings

The following packages provide bindings to BLAS and LAPACK:

* [blas-sys] [![Package][blas-sys-package-img]][blas-sys-package-url] [![Documentation][blas-sys-documentation-img]][blas-sys-documentation-url] [![Build][blas-sys-build-img]][blas-sys-build-url] (Fortran)

* [cblas-sys] [![Package][cblas-sys-package-img]][cblas-sys-package-url] [![Documentation][cblas-sys-documentation-img]][cblas-sys-documentation-url] [![Build][cblas-sys-build-img]][cblas-sys-build-url] (C)

* [lapack-sys] [![Package][lapack-sys-package-img]][lapack-sys-package-url] [![Documentation][lapack-sys-documentation-img]][lapack-sys-documentation-url] [![Build][lapack-sys-build-img]][lapack-sys-build-url] (Fortran)

* [lapacke-sys] [![Package][lapacke-sys-package-img]][lapacke-sys-package-url] [![Documentation][lapacke-sys-documentation-img]][lapacke-sys-documentation-url] [![Build][lapacke-sys-build-img]][lapacke-sys-build-url] (C)

The separation here is analogous to the one described in the previous section.

# Sources

The following packages provide concrete implementations of BLAS and LAPACK:

* [accelerate-src] [![Package][accelerate-src-package-img]][accelerate-src-package-url] [![Documentation][accelerate-src-documentation-img]][accelerate-src-documentation-url] [![Build][accelerate-src-build-img]][accelerate-src-build-url] ([Apple][accelerate], macOS only, no LAPACKE)

* [blis-src] [![Package][blis-src-package-img]][blis-src-package-url] [![Documentation][blis-src-documentation-img]][blis-src-documentation-url] [![Build][blis-src-build-img]][blis-src-build-url] ([BLIS])

* [intel-mkl-src] [![Package][intel-mkl-src-package-img]][intel-mkl-src-package-url] [![Documentation][intel-mkl-src-documentation-img]][intel-mkl-src-documentation-url] [![Build][intel-mkl-src-build-img]][intel-mkl-src-build-url] ([Intel MKL])

* [netlib-src] [![Package][netlib-src-package-img]][netlib-src-package-url] [![Documentation][netlib-src-documentation-img]][netlib-src-documentation-url] [![Build][netlib-src-build-img]][netlib-src-build-url] ([Netlib])

* [openblas-src] [![Package][openblas-src-package-img]][openblas-src-package-url] [![Documentation][openblas-src-documentation-img]][openblas-src-documentation-url] [![Build][openblas-src-build-img]][openblas-src-build-url] ([OpenBLAS])

In addition, there are the following packages that aggregate the above source packages in order to provide a single access point to them:

* [blas-src] [![Package][blas-src-package-img]][blas-src-package-url] [![Documentation][blas-src-documentation-img]][blas-src-documentation-url] [![Build][blas-src-build-img]][blas-src-build-url]

* [lapack-src] [![Package][lapack-src-package-img]][lapack-src-package-url] [![Documentation][lapack-src-documentation-img]][lapack-src-documentation-url] [![Build][lapack-src-build-img]][lapack-src-build-url]

The former is meant to be used with BLAS-related packages, whereas the latter is meant to be used with LAPACK-related packages. In this case, the desired implementation is selected by activating an appropriate feature, as in:

```toml
[dependencies]
blas-src = { version = "0.7", features = ["blis"] }
```

[blas-wiki]: https://en.wikipedia.org/wiki/BLAS
[lapack-wiki]: https://en.wikipedia.org/wiki/LAPACK

[accelerate]: https://developer.apple.com/reference/accelerate
[blis]: https://github.com/flame/blis
[intel mkl]: https://software.intel.com/en-us/mkl
[netlib]: http://www.netlib.org/
[openblas]: http://www.openblas.net/

[blas]: https://github.com/blas-lapack-rs/blas
[blas-build-img]: https://travis-ci.org/blas-lapack-rs/blas.svg?branch=master
[blas-build-url]: https://travis-ci.org/blas-lapack-rs/blas
[blas-documentation-img]: https://docs.rs/blas/badge.svg
[blas-documentation-url]: https://docs.rs/blas
[blas-package-img]: https://img.shields.io/crates/v/blas.svg
[blas-package-url]: https://crates.io/crates/blas

[cblas]: https://github.com/blas-lapack-rs/cblas
[cblas-build-img]: https://travis-ci.org/blas-lapack-rs/cblas.svg?branch=master
[cblas-build-url]: https://travis-ci.org/blas-lapack-rs/cblas
[cblas-documentation-img]: https://docs.rs/cblas/badge.svg
[cblas-documentation-url]: https://docs.rs/cblas
[cblas-package-img]: https://img.shields.io/crates/v/cblas.svg
[cblas-package-url]: https://crates.io/crates/cblas

[lapack]: https://github.com/blas-lapack-rs/lapack
[lapack-build-img]: https://travis-ci.org/blas-lapack-rs/lapack.svg?branch=master
[lapack-build-url]: https://travis-ci.org/blas-lapack-rs/lapack
[lapack-documentation-img]: https://docs.rs/lapack/badge.svg
[lapack-documentation-url]: https://docs.rs/lapack
[lapack-package-img]: https://img.shields.io/crates/v/lapack.svg
[lapack-package-url]: https://crates.io/crates/lapack

[lapacke]: https://github.com/blas-lapack-rs/lapacke
[lapacke-build-img]: https://travis-ci.org/blas-lapack-rs/lapacke.svg?branch=master
[lapacke-build-url]: https://travis-ci.org/blas-lapack-rs/lapacke
[lapacke-documentation-img]: https://docs.rs/lapacke/badge.svg
[lapacke-documentation-url]: https://docs.rs/lapacke
[lapacke-package-img]: https://img.shields.io/crates/v/lapacke.svg
[lapacke-package-url]: https://crates.io/crates/lapacke

[blas-sys]: https://github.com/blas-lapack-rs/blas-sys
[blas-sys-build-img]: https://travis-ci.org/blas-lapack-rs/blas-sys.svg?branch=master
[blas-sys-build-url]: https://travis-ci.org/blas-lapack-rs/blas-sys
[blas-sys-documentation-img]: https://docs.rs/blas-sys/badge.svg
[blas-sys-documentation-url]: https://docs.rs/blas-sys
[blas-sys-package-img]: https://img.shields.io/crates/v/blas-sys.svg
[blas-sys-package-url]: https://crates.io/crates/blas-sys

[cblas-sys]: https://github.com/blas-lapack-rs/cblas-sys
[cblas-sys-build-img]: https://travis-ci.org/blas-lapack-rs/cblas-sys.svg?branch=master
[cblas-sys-build-url]: https://travis-ci.org/blas-lapack-rs/cblas-sys
[cblas-sys-documentation-img]: https://docs.rs/cblas-sys/badge.svg
[cblas-sys-documentation-url]: https://docs.rs/cblas-sys
[cblas-sys-package-img]: https://img.shields.io/crates/v/cblas-sys.svg
[cblas-sys-package-url]: https://crates.io/crates/cblas-sys

[lapack-sys]: https://github.com/blas-lapack-rs/lapack-sys
[lapack-sys-build-img]: https://travis-ci.org/blas-lapack-rs/lapack-sys.svg?branch=master
[lapack-sys-build-url]: https://travis-ci.org/blas-lapack-rs/lapack-sys
[lapack-sys-documentation-img]: https://docs.rs/lapack-sys/badge.svg
[lapack-sys-documentation-url]: https://docs.rs/lapack-sys
[lapack-sys-package-img]: https://img.shields.io/crates/v/lapack-sys.svg
[lapack-sys-package-url]: https://crates.io/crates/lapack-sys

[lapacke-sys]: https://github.com/blas-lapack-rs/lapacke-sys
[lapacke-sys-build-img]: https://travis-ci.org/blas-lapack-rs/lapacke-sys.svg?branch=master
[lapacke-sys-build-url]: https://travis-ci.org/blas-lapack-rs/lapacke-sys
[lapacke-sys-documentation-img]: https://docs.rs/lapacke-sys/badge.svg
[lapacke-sys-documentation-url]: https://docs.rs/lapacke-sys
[lapacke-sys-package-img]: https://img.shields.io/crates/v/lapacke-sys.svg
[lapacke-sys-package-url]: https://crates.io/crates/lapacke-sys

[accelerate-src]: https://github.com/blas-lapack-rs/accelerate-src
[accelerate-src-build-img]: https://travis-ci.org/blas-lapack-rs/accelerate-src.svg?branch=master
[accelerate-src-build-url]: https://travis-ci.org/blas-lapack-rs/accelerate-src
[accelerate-src-documentation-img]: https://docs.rs/accelerate-src/badge.svg
[accelerate-src-documentation-url]: https://docs.rs/accelerate-src
[accelerate-src-package-img]: https://img.shields.io/crates/v/accelerate-src.svg
[accelerate-src-package-url]: https://crates.io/crates/accelerate-src

[blis-src]: https://github.com/blas-lapack-rs/blis-src
[blis-src-build-img]: https://github.com/blas-lapack-rs/blis-src/workflows/Rust/badge.svg
[blis-src-build-url]: https://github.com/blas-lapack-rs/blis-src/actions
[blis-src-documentation-img]: https://docs.rs/blis-src/badge.svg
[blis-src-documentation-url]: https://docs.rs/blis-src
[blis-src-package-img]: https://img.shields.io/crates/v/blis-src.svg
[blis-src-package-url]: https://crates.io/crates/blis-src

[intel-mkl-src]: https://github.com/termoshtt/rust-intel-mkl
[intel-mkl-src-build-img]: https://travis-ci.org/termoshtt/rust-intel-mkl.svg?branch=master
[intel-mkl-src-build-url]: https://travis-ci.org/termoshtt/rust-intel-mkl
[intel-mkl-src-documentation-img]: https://docs.rs/intel-mkl-src/badge.svg
[intel-mkl-src-documentation-url]: https://docs.rs/intel-mkl-src
[intel-mkl-src-package-img]: https://img.shields.io/crates/v/intel-mkl-src.svg
[intel-mkl-src-package-url]: https://crates.io/crates/intel-mkl-src

[netlib-src]: https://github.com/blas-lapack-rs/netlib-src
[netlib-src-build-img]: https://travis-ci.org/blas-lapack-rs/netlib-src.svg?branch=master
[netlib-src-build-url]: https://travis-ci.org/blas-lapack-rs/netlib-src
[netlib-src-documentation-img]: https://docs.rs/netlib-src/badge.svg
[netlib-src-documentation-url]: https://docs.rs/netlib-src
[netlib-src-package-img]: https://img.shields.io/crates/v/netlib-src.svg
[netlib-src-package-url]: https://crates.io/crates/netlib-src

[openblas-src]: https://github.com/blas-lapack-rs/openblas-src
[openblas-src-build-img]: https://travis-ci.org/blas-lapack-rs/openblas-src.svg?branch=master
[openblas-src-build-url]: https://travis-ci.org/blas-lapack-rs/openblas-src
[openblas-src-documentation-img]: https://docs.rs/openblas-src/badge.svg
[openblas-src-documentation-url]: https://docs.rs/openblas-src
[openblas-src-package-img]: https://img.shields.io/crates/v/openblas-src.svg
[openblas-src-package-url]: https://crates.io/crates/openblas-src

[blas-src]: https://github.com/blas-lapack-rs/blas-src
[blas-src-build-img]: https://travis-ci.org/blas-lapack-rs/blas-src.svg?branch=master
[blas-src-build-url]: https://travis-ci.org/blas-lapack-rs/blas-src
[blas-src-documentation-img]: https://docs.rs/blas-src/badge.svg
[blas-src-documentation-url]: https://docs.rs/blas-src
[blas-src-package-img]: https://img.shields.io/crates/v/blas-src.svg
[blas-src-package-url]: https://crates.io/crates/blas-src

[lapack-src]: https://github.com/blas-lapack-rs/lapack-src
[lapack-src-build-img]: https://travis-ci.org/blas-lapack-rs/lapack-src.svg?branch=master
[lapack-src-build-url]: https://travis-ci.org/blas-lapack-rs/lapack-src
[lapack-src-documentation-img]: https://docs.rs/lapack-src/badge.svg
[lapack-src-documentation-url]: https://docs.rs/lapack-src
[lapack-src-package-img]: https://img.shields.io/crates/v/lapack-src.svg
[lapack-src-package-url]: https://crates.io/crates/lapack-src