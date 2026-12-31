# Agent map for embedded-h3-location

A stateless C++23 layer over the official Uber H3 C library, for ESP-IDF and
host CMake. It indexes, coarsens, formats and parses cells, gives centers,
outlines a cell set as a multipolygon and checks ISO 3166-1 alpha-2 codes. The public API is one header,
`include/embedded_h3/location.h`, in `namespace embedded_h3::location`. The
CMake target is `walkthru_earth::embedded_h3_location`.

The library sets no privacy policy. The resolution is always a caller
argument with no default. A rule such as "publish at H3 res 8" belongs to the
consumer, for example the OpenSensor firmware, never to this repo.

## C++ rules

- C++23 with `__cpp_lib_expected >= 202211L` (GCC 13, LLVM 17 libc++), checked
  by the header. `CXX_STANDARD 23` with `CXX_STANDARD_REQUIRED` in both paths. Under
  ESP-IDF the component also appends `-std=gnu++23` last, because IDF 6.1
  adds `gnu++26` build wide. CI checks the last `-std` flag. Not C++26 yet.
- Fallible calls return `std::expected<T, Error>`. `Error` is an error only
  `enum class` with no success value. Never call `.value()`, it aborts under
  `-fno-exceptions`. Use `has_value()`, `*` or `value_or()`.
- `[[nodiscard]]` and `noexcept` on every public function. Fixed extent
  `std::span` for buffers. `std::string_view` for text, and never pass its
  `.data()` to a C API that wants a NUL, copy it first.
- No exceptions, no RTTI, no `std::format`, no iostream. Our code never
  allocates. Only H3 does, inside `cells_to_multipolygon()`, and the caller
  picks its allocator. Constant
  tables are `constexpr` so they sit in flash `.rodata`, `inline constexpr` in
  a header such as `src/iso_alpha2.h` and `static constexpr` in a source file.
  They are checked with `consteval` where possible.
- Designated initializers in declaration order. `enum class` with
  `using enum` where it reads better.
- Never use `__FILE__` in our code. H3's `assert()` still does, the path map
  below handles it.

## Vendored H3

- `vendor/h3/` holds unmodified files from an official uber/h3 release tag,
  now v4.6.0. CMake checks each file against `vendor/h3/manifest.json`,
  stops on any unlisted file apart from `.DS_Store`, and compiles only the
  `.c` files the manifest lists.
- Never vendor `master` or a branch, even for a known fix. Unreleased fixes
  are listed in `README.md` and `CHANGELOG.md` until a release ships them.
- `tools/check_h3_release.sh` warns on pull requests and fails the weekly CI
  run when uber/h3 has a newer release.

Upgrade steps.

1. Read the upstream `CHANGELOG.md` for the new tag.
2. Run `tools/vendor_h3.sh vX.Y.Z`. It accepts only release tags, checks
   `VERSION`, stages the new tree next to `vendor/h3` and swaps it in only
   after every copy and the manifest succeed.
3. Review `git diff vendor/`, then update `NOTICE`, `README.md`,
   `CHANGELOG.md` and this file.
4. Run the gates below and the ESP-IDF example build.

## Cell outlines and the H3 allocator

`cells_to_multipolygon()` in `src/multipolygon.cpp` wraps `cellsToMultiPolygon`.
That function is internal in H3 4.6.0, declared in `cellsToMultiPoly.h` and
not in `h3api.h`. Recheck the declaration on every H3 upgrade. It allocates
through `H3_MEMORY` (`malloc`, `calloc`, `realloc`, `free`). The wrapper
copies the result into caller spans and frees the H3 result before it
returns, so the caller owns no heap memory afterwards.
`multipolygon_capacity()` sizes those spans. Any size cap is a caller
argument, never a constant here.

The consumer picks the allocator. Under ESP-IDF it is the Kconfig string
`EMBEDDED_H3_LOCATION_ALLOC_PREFIX`, on host the CMake cache variable of the
same name. Empty means plain `malloc`. A prefix `p_` compiles H3 with
`H3_ALLOC_PREFIX=p_`, so H3 calls `p_malloc`, `p_calloc`, `p_realloc` and
`p_free`, which the consumer defines with C linkage. `vendor/h3/h3lib/include/alloc.h`
joins the name with `TJOIN`, which only exists under `H3_PREFIX`, so CMake
also passes an empty `H3_PREFIX`. CMake rejects a prefix that is not a C
identifier. H3 4.6.0 has one raw `free()` at `cellsToMultiPoly.c:352`, on a
path it treats as unreachable. The README explains it.

The tests build a second copy of the library with a counting allocator and
fail each allocation in turn. CI checks with `nm` which allocator the ESP-IDF
library calls, with and without the prefix.

## Reproducible builds

`EMBEDDED_H3_LOCATION_MAP_PATHS` (on by default) adds `-ffile-prefix-map` for
the checkout, which is public, and for the build directory, which comes last.
CI builds `examples/basic` from two paths with
`CONFIG_APP_REPRODUCIBLE_BUILD=y`, compares the images and greps them for the
paths. The component manager needs the checkout folder to be named
`embedded-h3-location` for `override_path`.

## Verification status

Only ESP32-S3 is built in CI, on ESP-IDF 6.1.1 (commit
`051e4c4eb20346e043cdd47bc388fde75ff8af63`, the firmware pin) and on ESP-IDF 6.1
(commit `fff9895c82d744c7237be8847347bdd1b07c6643`, the oldest version the
manifest allows). When the firmware moves its pin, move the CI image and this
line with it. v1.0.0 ran on that board with ESP-IDF 6.1, v2.0.0 and v2.1.0 have
not run on a board yet. `idf_component.yml` has no `targets` list, as in v1, by owner
decision. Keep the README saying plainly that this is not a claim of support. Do not claim C3, C6, P4 or any other chip in
docs, the manifest or CI until a board of that chip has a dated bench record.
Host tests do not prove hardware behavior.

## Editor setup

`CMAKE_EXPORT_COMPILE_COMMANDS` is on. Run `cmake --preset dev` once and
`.clangd` reads `build/compile_commands.json`, which also points at the
generated `h3api.h`. After that `clangd --check=tests/test_multipolygon.cpp`
and `clangd --check=src/multipolygon.cpp` report no compile diagnostics.
Lines such as `tweak: AddUsing ==> FAIL` are refactoring probes. clangd counts
them in its error total, but they are not compile errors.

## Gates

Run all of these before a pull request. The presets and the mutation script
default to Clang on macOS and Linux, since Fedora's GCC has no ASan and UBSan
runtimes by default. The README lists the packages. On macOS, CI runs only the
two presets, on Apple silicon. It does not run the mutation script or the
ESP-IDF build there. Keep scripts free of GNU only and BSD only flags, and
working in the Bash 3.2 that macOS ships.

- `cmake --preset dev && cmake --build --preset dev && ctest --preset dev`
- the same with the `release` preset
- `tools/mutation_test.sh`. It covers `src/location.cpp`,
  `src/multipolygon.cpp` and the header. Every guard mutant must be killed. A
  new guard needs a new mutant. An equivalent mutant needs a written reason.
- the ESP-IDF build of `examples/basic` for `esp32s3`, once with the default
  allocator and once with `sdkconfig.alloc`, which sets the prefix

CI runs the same jobs, with GCC 13, 14 and 15 for the host tests and GCC 15 for
the mutation proof, and runs both presets with Xcode 27 and on Ubuntu. Every
action is pinned by full SHA with a version comment, and the `espressif/idf`
image by digest.

## Licensing

Our code is CC-BY-4.0 with Walkthru.Earth attribution. Vendored H3 keeps its
Apache-2.0 `LICENSE` and `NOTICE`. The manifest says
`CC-BY-4.0 AND Apache-2.0`. When the H3 version changes, update `NOTICE` and
the third-party table in `README.md`.

## Releases

Between releases, collect changes in `CHANGELOG.md` under `## Unreleased`,
without brackets. The host configure compares the newest bracketed heading with
the version, so a bracketed one needs the version bump of step 1.

1. Bump `version` in `idf_component.yml`, `project(... VERSION)` in
   `CMakeLists.txt` and the `EMBEDDED_H3_LOCATION_VERSION_*` macros in
   `include/embedded_h3/location.h`. Configuring the host build fails when
   they or the newest `CHANGELOG.md` heading disagree.
2. In `CHANGELOG.md`, change the section heading to `## [X.Y.Z] - YYYY-MM-DD`
   with the new version and the release date. Drop a "Not tagged yet" line and
   an HTML comment above the links, if there are any. Add a compare link for
   the new tag, for example `compare/v1.0.0...v2.0.0`.
3. Merge to `main` through a pull request with green CI.
4. Only the owner tags `vX.Y.Z` on that merge commit, with the same version
   as step 1, and creates the GitHub release. Agents never tag, release or
   push to `main`.

## Writing and facts

- No em dashes. In prose, no colons or semicolons. Short plain sentences.
- Verify every fact from a primary source, such as the pinned SDK, upstream
  source at the tag or official docs. Never guess. List the sources in the
  pull request and say plainly what could not be confirmed.
