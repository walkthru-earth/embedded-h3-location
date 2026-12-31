# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). The public API is
`include/embedded_h3/location.h`.

## Unreleased

Development and CI only. The library source, the vendored H3, `CMakeLists.txt`,
`Kconfig` and the component manifest are the same as in v2.1.0.

### Changed

- The `dev` and `release` presets and `tools/mutation_test.sh` use Clang by
  default on macOS and Linux. The presets ignore `CC` and `CXX` from the shell,
  see the README.
- CI builds the example on ESP-IDF 6.1.1, the firmware pin, and on 6.1, the
  oldest version the manifest allows. The reproducible image check runs on
  both.
- CI moves from Ubuntu 24.04 to Ubuntu 26.04. The host tests run with GCC 13,
  14 and 15 in place of GCC 14 alone, and the mutation proof moves from GCC 14
  to GCC 15.
- A new push to a pull request cancels its older CI run.

### Added

- CI runs both presets with Xcode 27 and on Ubuntu 26.04.
- The README lists the packages for macOS, Fedora and Ubuntu, and the local
  ESP-IDF build commands.

## [2.1.0] - 2026-11-21

### Changed

- Vendored H3 moves from v4.5.0 to v4.6.0, the newest uber/h3 release, at
  commit `33ec62807261311a26eb59f8a1c95163c988efff`, with new hashes in
  `vendor/h3/manifest.json`. The public API of this library does not change.
- H3 now computes latitude with `atan2` in `vec3ToLatLng` (uber/h3 #1255), so
  `center_degrees`, `center_e7` and outline points can differ in their last
  bits from v2.0.0, most near the poles.
- H3 v4.6.0 adds `iterGosper.c`. The manifest lists it and the build
  compiles it. H3 now refuses to build when `FLT_EVAL_METHOD` is not 0 or 1.

## [2.0.0] - 2026-11-09

### Changed

- Breaking. The API moved to C++23. Every fallible call returns
  `std::expected<T, embedded_h3::location::Error>` in place of `bool` and an
  out parameter. Consumers need C++23 with `__cpp_lib_expected >= 202211L`,
  for example GCC 13 or LLVM 17 libc++. GCC 12 is refused by the header.
- Breaking. The header is now `<embedded_h3/location.h>` and the namespace is
  `embedded_h3::location`. `aq_location.h` and `aq::location` are gone, with
  no aliases. The CMake target and component name did not change.
- Breaking. `kDefaultResolution` is removed. `coarsen()` always takes the
  limit from the caller.
- Breaking. `resolution()` returns `Error::InvalidCell` in place of -1.
- Breaking. `parse_cell()` and `valid_country()` take `std::string_view`.
  `format_cell()` takes `std::span<char, 16>`, so a short buffer does not
  compile. `center_degrees()` and `center_e7()` return a struct.
- The component compiles its own C++ as `gnu++23` under ESP-IDF, so an SDK
  default change cannot move the dialect. The manifest requires ESP-IDF 6.1
  or later.

### Added

- `Error` enum with seven values and `error_name()` for logs.
- `parent_at(Cell, int)` returns the parent at exactly the given resolution
  and `Error::TooCoarse` for a coarser cell. It never refines a cell. The
  resolution is a caller argument, so a fixed rule such as H3 res 8 stays in
  the consumer.
- `-ffile-prefix-map` for this checkout and its build directory, on by default
  through `EMBEDDED_H3_LOCATION_MAP_PATHS`, so images hold no checkout path.
- Tests for every error value, every H3 error code mapping, resolution and
  coordinate bounds, pentagons and coarsening monotonicity.
- `tools/mutation_test.sh`, a mutation proof for each guard.
- `tools/vendor_h3.sh` to vendor an H3 release tag and rewrite the manifest.
  It stages the new tree and swaps it in only after a full copy.
- `tools/check_h3_release.sh` and a weekly CI job that fails once uber/h3 has
  a newer release or cannot be reached. Pull requests only get a warning.
- The CMake manifest check also stops on any file in `vendor/h3` that the
  manifest does not list.
- A country test that compares all 676 uppercase pairs with an independent
  snapshot from Debian iso-codes v4.20.1.
- E7 tests for values exactly halfway between two steps, positive and
  negative, which pin rounding half away from zero.
- CI jobs for the mutation proof and a two path reproducible build. Actions
  are pinned by SHA and the ESP-IDF image by digest.
- `.clangd`, `CMakePresets.json`, `AGENTS.md` and this changelog.
- `cells_to_multipolygon()` outlines a set of cells of one resolution as a
  multipolygon of polygons, rings and points, written into caller spans.
  `multipolygon_capacity()` gives span sizes that always fit, and any size
  cap stays a caller argument. It wraps H3's internal `cellsToMultiPolygon`,
  the only allocating call in the library, and frees the H3 result before it
  returns.
- Eight `Error` values for outlines, `NoCells`, `MixedResolution`,
  `DuplicateCell`, `TooManyCells`, `OutOfMemory`, `PointBufferFull`,
  `RingBufferFull` and `PolygonBufferFull`.
- The consumer chooses H3's allocator. Kconfig
  `EMBEDDED_H3_LOCATION_ALLOC_PREFIX` under ESP-IDF, or the CMake cache
  variable of the same name on host, compiles H3 with `H3_ALLOC_PREFIX`.
  Empty keeps plain `malloc`. The example shows PSRAM capable hooks over
  `heap_caps_malloc`.
- Outline tests compare 362 random, pentagon and pole cell sets bit for bit
  with H3's linked list result. They cover pentagons at every odd
  resolution, holes, the whole globe and every full buffer. A counting
  allocator fails each H3 allocation in turn, for a normal set and for the
  globe. The mutation proof now covers the outline code and the header. Host
  tests also run with a consumer allocator prefix set.
- `nonzero_alloc_size()` for allocator hooks. H3 asks for zero bytes on the
  whole globe, and ESP-IDF 6.1 returns NULL for zero bytes, so hooks that
  pass the size straight through turned the globe into `OutOfMemory`. The
  README snippet and the example round zero up to 1 byte. A host test models
  a NULL on zero allocator and proves the globe fails without the rounding
  and succeeds with it. Plain `malloc` on ESP-IDF 6.1 has the same zero size
  behavior, see the README.
- `EMBEDDED_H3_LOCATION_VERSION_MAJOR`, `_MINOR`, `_PATCH` and `_STRING`
  macros and `kVersion` constants in the public header. Configuring the host
  build fails when they disagree with `project(VERSION)`, `idf_component.yml`
  or the newest `CHANGELOG.md` heading.
- CI builds the example a second time with the allocator prefix and checks
  with `nm` which allocator the library calls in both builds.

### H3

- Still Uber H3 v4.5.0, the newest release on 2026-11-09. These upstream
  fixes are merged on master but not released, so they are not included.
  - Latitude precision near the poles in `cellToLatLng` and `cellToBoundary`
    (uber/h3#1255). This affects `center_degrees()` and `center_e7()`.
  - Out of bounds write in `gridRing` with a negative `k` (uber/h3#1235).
    This library does not call `gridRing`.
  - Out of bounds read in `_baseCellToCCWrot60` (uber/h3#1224). Only vertex
    functions call it, and this library does not.
  - `dirFaces` initialized in `vertexRotations` (uber/h3#1273).

## [1.0.0] - 2026-10-16

### Added

- First release. C++17 `aq::location` API over unmodified Uber H3 v4.5.0
  with SHA-256 checked vendoring, cell coarsening, cell text, centers and
  ISO 3166-1 alpha-2 validation. ESP-IDF component and CMake library.

[2.1.0]: https://github.com/walkthru-earth/embedded-h3-location/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/walkthru-earth/embedded-h3-location/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/walkthru-earth/embedded-h3-location/releases/tag/v1.0.0
