# Kestrel Lab: third-party source kept by the project

Kestrel Lab (iPhone, Android and Windows) ships a few third-party files as they are, not built by its own CI. Their
licences ask for the corresponding source to be available, so a copy of that source is kept here: the original archives,
unchanged, attached to this repository's releases. The licence of each archive is inside it.

## touchHLE guest libraries (release `touchhle-guest-libs`)

touchHLE (as iDared 32bit ships it, MPL-2.0) runs old iPhone OS apps. Its emulated CPU runs two libraries from Apple's
iPhone OS 4.0 SDK that can't practically be rebuilt today, so Kestrel Lab ships them as they are, with their licences:

| Shipped file | Licence | Source | Archive in the release |
|---|---|---|---|
| `libstdc++.6.0.9.dylib` | GPL v2 or later (with the libstdc++ exception) | [apple-oss-distributions/libstdcxx `libstdcxx-39`](https://github.com/apple-oss-distributions/libstdcxx/tree/libstdcxx-39) | `libstdcxx-39.tar.gz` |
| `libgcc_s.1.dylib` | GPL v2 or later (with the GCC runtime exception) | [apple-oss-distributions/gcc `gcc-5664`](https://github.com/apple-oss-distributions/gcc/tree/gcc-5664) | `gcc-5664.tar.gz` |

Each archive is GitHub's archive of that tag, downloaded on 2026-12-13. Their SHA-256 sums are in `SHA256SUMS`.

The other guest libraries (zlib, SQLite, libxml2) are built from source by Kestrel Lab's CI; see
`emulators/build-touchhle-guest-libs.sh` in [kestrel-windows](https://github.com/kestrellab/kestrel-windows) and
`cores/build-touchhle-guest-libs.sh` in [kestrel-android](https://github.com/kestrellab/kestrel-android).

Apple's own notice for these libraries: "You may obtain a complete machine-readable copy of the source code for the FSF
software under the terms of GNU General Public License (GPL) ... upon written request to Apple." This repository makes
the same source available without a request.

No games, BIOS, firmware or keys are kept here.
