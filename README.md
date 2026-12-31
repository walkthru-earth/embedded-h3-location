# embedded-h3-location

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![C++23](https://img.shields.io/badge/C%2B%2B-23-blue.svg)](https://isocpp.org/)
[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-6.1.1%20on%20ESP32--S3-red.svg)](https://docs.espressif.com/projects/esp-idf/)
[![Uber H3](https://img.shields.io/badge/Uber%20H3-v4.6.0-000000.svg)](https://github.com/uber/h3/releases/tag/v4.6.0)

A small C++23 layer over the official [Uber H3](https://github.com/uber/h3) C library for ESP-IDF and host builds. It indexes a position, coarsens a cell to a resolution the caller picks, prints and parses cell text, gives cell centers in degrees or $10^{-7}$ degrees, traces the outline of a set of cells as polygons, and checks ISO 3166-1 alpha-2 codes. Every fallible call returns `std::expected`. Nothing throws or keeps state. Only `cells_to_multipolygon` allocates, inside H3, and it frees all of it before it returns. The allocator H3 calls is yours to pick.

Built and maintained by **[Walkthru.Earth](https://walkthru.earth)** for privacy first environmental sensors.

## Verification status

| Target | ESP-IDF | Status |
| :--- | :--- | :--- |
| ESP32-S3 | 6.1.1 (commit `051e4c4e`) and 6.1 (commit `fff9895c`) | The only target CI builds. v1.0.0 was verified on hardware with 6.1. v2.0.0 and v2.1.0 have not run on a board yet |
| Any other chip | | Not verified and not claimed |

The manifest has no `targets` list, as in v1, so the component manager and the registry do not limit the chip. That is not a claim of support. CI builds only for ESP32-S3, and v2.0.0 and v2.1.0 have not run on any board yet, ESP32-S3 included. Other chips are not blocked, but nothing has built or run there. CI builds `examples/basic` for ESP32-S3 in the `espressif/idf:v6.1.1` and `espressif/idf:v6.1` images pinned by digest, and runs the host tests in Debug and Release with ASan and UBSan.

| Toolchain | Where it ran |
| :--- | :--- |
| GCC 15.2.0 (`esp-15.2.0_20251204`), `-std=gnu++23` | ESP-IDF 6.1.1 and 6.1 example builds, local and CI |
| GCC 13, 14 and 15, `-std=c++23` | CI host tests on Ubuntu 26.04, the mutation proof with GCC 15 |
| Clang 23 with libc++, `-std=c++23` | Local host tests on macOS |
| Apple Clang 21 with libc++, `-std=c++23` | CI host presets with Xcode 27 |
| Clang 21 with libstdc++, `-std=c++23` | CI host presets on Ubuntu 26.04 |
| Clang 23 with libstdc++ 16, `-std=c++23` | Local host tests and mutation proof on Fedora 45 |

The header needs `__cpp_lib_expected >= 202211L`, the C++23 `std::expected` with monadic operations such as `transform` and `and_then`. libstdc++ defines that value from GCC 13 and libc++ from LLVM 17. GCC 12 defines only `202202L` and stops at the `#error` in the header. Clang with libstdc++, the usual pair on Linux, needs Clang 19 or later, because libstdc++ provides `std::expected` only when `__cpp_concepts` is at least `202002L`. LLVM 17 was not run here, the table above lists what did run.

## What the library does

```mermaid
flowchart LR
  subgraph Setup["Provisioning, never stored"]
    Raw["Position or fine cell"]
    Index["from_degrees or parse_cell"]
    Coarsen["coarsen(cell, your limit)"]
  end
  subgraph Device["Stored on the device"]
    Stored["Coarse cell<br/>plus owner declared country"]
  end
  subgraph Output["Published"]
    Text["format_cell"]
    Center["center_e7 or center_degrees"]
    Country["valid_country"]
  end
  Raw --> Index --> Coarsen --> Stored
  Stored --> Text
  Stored --> Center
  Stored --> Country
```

- **Coarsening is one way.** `coarsen()` returns the parent at `min(limit, resolution(cell))`. A coarser input comes back as it is, so raising the limit later never recovers finer location.
- **Fixed resolution storage.** `parent_at(cell, n)` returns the parent at exactly resolution `n`. A cell already at `n` comes back as it is. A coarser cell gives `Error::TooCoarse` and is never refined. Use it when every stored cell must sit at one resolution, for example the OpenSensor firmware rule of H3 res 8, which stays in the firmware.
- **The limit is yours.** The library has no default resolution. A consumer such as the OpenSensor firmware sets its own rule, for example resolution 8.
- **Store only the coarse cell.** Derive any public coordinate from that cell. A cell center is not the original position.
- **The country is declared, not derived.** `valid_country()` checks the code against the 249 assigned ISO 3166-1 alpha-2 codes. H3 is not a country lookup.
- **Official H3, unmodified.** Uber H3 v4.6.0 lives in `vendor/h3/`. CMake checks the SHA-256 of every file listed in `vendor/h3/manifest.json` and stops when `vendor/h3/` holds a file the manifest does not list, apart from macOS `.DS_Store`.

```mermaid
sequenceDiagram
  autonumber
  participant App
  participant Loc as embedded_h3::location
  participant H3 as Uber H3 v4.6.0
  App->>Loc: from_degrees(37.7759387, -122.4179506, 9)
  Loc->>H3: latLngToCell
  H3-->>Loc: 8928308280fffff (res 9)
  App->>Loc: coarsen(cell, 5)
  Loc->>H3: cellToParent(cell, 5)
  H3-->>Loc: 85283083fffffff (res 5)
  App->>App: store only the res 5 cell
  App->>Loc: center_e7(stored)
  Loc->>H3: cellToLatLng
  Loc-->>App: E7 center of the cell
```

## Add it to a project

### ESP-IDF

For a git dependency the [IDF Component Manager](https://docs.espressif.com/projects/idf-component-manager/en/latest/reference/manifest_file.html) reads `version` as a git ref, a tag, branch or commit, not a version range. Pin the release tag.

```yaml
dependencies:
  idf: ">=6.1"
  walkthru-earth/embedded-h3-location:
    git: "https://github.com/walkthru-earth/embedded-h3-location.git"
    version: "v2.1.0"
```

ESP-IDF 6.1 compiles C++ as `gnu++26` by default. That is fine for the public header. This component compiles its own source as `gnu++23`, so an SDK default change cannot move its dialect. [`examples/basic`](examples/basic) is a minimal project.

### CMake

```cmake
include(FetchContent)
FetchContent_Declare(
  embedded_h3_location
  GIT_REPOSITORY https://github.com/walkthru-earth/embedded-h3-location.git
  GIT_TAG v2.1.0
)
FetchContent_MakeAvailable(embedded_h3_location)
target_link_libraries(my_app PRIVATE walkthru_earth::embedded_h3_location)
```

`add_subdirectory(embedded-h3-location)` works the same way for a local checkout. The target requires C++23 and passes that to your code.

## Usage

```cpp
#include <array>
#include <cinttypes>
#include <cstdio>

#include <embedded_h3/location.h>

namespace loc = embedded_h3::location;

// Your privacy rule. The library has no default.
constexpr int kPublishResolution = 8;

int main() {
  const auto published =
      loc::from_degrees(37.7759387, -122.4179506, 9)
          .and_then([](loc::Cell fine) { return loc::coarsen(fine, kPublishResolution); });
  if (!published) {
    std::printf("location failed: %s\n", loc::error_name(published.error()));
    return 1;
  }

  std::array<char, loc::kCellTextBytes> text{};
  if (!loc::format_cell(*published, text)) return 1;

  const auto center = loc::center_e7(*published);
  if (!center) return 1;

  std::printf("cell=%s res=%d center_e7=(%" PRId64 ", %" PRId64 ")\n", text.data(),
              loc::resolution(*published).value_or(-1), center->latitude,
              center->longitude);
  return loc::valid_country("US") ? 0 : 1;
}
```

Never call `.value()` on a result. Under `-fno-exceptions` it aborts on the device. Test the result, then use `*`, `->` or `value_or()`.

## API

Everything is in `namespace embedded_h3::location`, header `<embedded_h3/location.h>`. Every function is `noexcept` and `[[nodiscard]]`.

| Function | Returns | Errors |
| :--- | :--- | :--- |
| `valid_cell(Cell)` | `bool`, true for a valid H3 cell | |
| `resolution(Cell)` | `expected<int, Error>`, 0..15 | `InvalidCell` |
| `parse_cell(std::string_view)` | `expected<Cell, Error>` from exactly 15 hex digits, either case | `InvalidText`, `InvalidCell` |
| `format_cell(Cell, std::span<char, 16>)` | `expected<void, Error>`, 15 lowercase digits and a NUL | `InvalidCell` |
| `coarsen(Cell, int maximum_resolution)` | `expected<Cell, Error>`, parent at `min(limit, resolution)` | `InvalidResolution`, then `InvalidCell` |
| `parent_at(Cell, int resolution)` | `expected<Cell, Error>`, parent at exactly that resolution, never a child | `InvalidResolution`, then `InvalidCell`, then `TooCoarse` |
| `center_degrees(Cell)` | `expected<Degrees, Error>` | `InvalidCell` |
| `center_e7(Cell)` | `expected<E7, Error>`, degrees times $10^7$, half away from zero | `InvalidCell` |
| `from_degrees(double lat, double lng, int resolution)` | `expected<Cell, Error>` | `NonFinite`, then `OutOfRange`, then `InvalidResolution` |
| `valid_country(std::string_view)` | `bool`, true for one of 249 uppercase codes | |
| `multipolygon_capacity(std::size_t cells, int resolution)` | `expected<MultiPolygonCapacity, Error>`, buffer sizes that always fit, `constexpr` | `InvalidResolution`, then `TooManyCells` |
| `cells_to_multipolygon(std::span<const Cell>, std::span<LngLat>, std::span<Ring>, std::span<Polygon>)` | `expected<MultiPolygon, Error>`, views into your buffers | `NoCells`, then `InvalidCell`, `MixedResolution`, `DuplicateCell`, `TooManyCells` or `OutOfMemory` from H3, then `PolygonBufferFull`, `RingBufferFull` or `PointBufferFull` |
| `error_name(Error)` | `const char *`, such as `"invalid_cell"`, safe for `%s` | |
| `nonzero_alloc_size(std::size_t)` | `std::size_t`, the size with 0 raised to 1, `constexpr`, for allocator hooks, see [Choosing the allocator](#choosing-the-allocator) | |

| `Error` | Meaning |
| :--- | :--- |
| `InvalidCell` | Not a valid H3 cell, including the absent cell 0 |
| `InvalidResolution` | Resolution outside 0..15 |
| `OutOfRange` | Latitude outside -90..90 or longitude outside -180..180, both ends allowed |
| `NonFinite` | Latitude or longitude is NaN or infinite |
| `InvalidText` | Cell text is not exactly 15 hex digits |
| `H3Failure` | H3 rejected input this library had already checked, or returned an outline that breaks its own contract |
| `TooCoarse` | `parent_at` got a cell coarser than the resolution it asks for |
| `NoCells` | `cells_to_multipolygon` got an empty list |
| `MixedResolution` | The cells are not all at one resolution, H3 `E_RES_MISMATCH` |
| `DuplicateCell` | A cell appears twice, H3 `E_DUPLICATE_INPUT` |
| `TooManyCells` | The outline would need more entries than 32 bit indexes or H3's own size checks allow, H3 `E_MEMORY_BOUNDS` |
| `OutOfMemory` | An H3 allocation failed, H3 `E_MEMORY_ALLOC`. H3 has already freed what it took |
| `PointBufferFull` | The point buffer is too small |
| `RingBufferFull` | The ring buffer is too small |
| `PolygonBufferFull` | The polygon buffer is too small |

The header names its release as `EMBEDDED_H3_LOCATION_VERSION_MAJOR`, `_MINOR`, `_PATCH` and `_STRING` macros, and as `kVersionMajor`, `kVersionMinor`, `kVersionPatch` and `kVersion`. A host configure fails when they disagree with the CMake project, `idf_component.yml` or the newest heading in `CHANGELOG.md`.

A `format_cell` buffer shorter than 16 bytes does not compile. A `std::string_view` does not need a NUL terminator.

## Cell outlines

`cells_to_multipolygon` wraps H3 `cellsToMultiPolygon` and copies its result into buffers you own. Coordinates are degrees, longitude first, converted as `(radians * 180) / pi` like h3-js 4.5.0, so a host test compares the output bit for bit with H3 `cellsToLinkedMultiPolygon`, the call h3-js makes. Every ring is closed. Each polygon lists its outer ring first, counterclockwise, then its holes, clockwise. Polygons come largest first. The cells must be valid, distinct and of one resolution. The call sets no resolution limit, so coarsen first when a policy caps it. Pass the cells sorted for a stable output, because H3 starts each ring at an edge that depends on input order.

```cpp
std::array<loc::Cell, 3> cells{/* distinct cells at one resolution */};
std::ranges::sort(cells);
constexpr auto size = loc::multipolygon_capacity(cells.size(), 8);
static_assert(size.has_value());
std::array<loc::LngLat, size->points> points{};
std::array<loc::Ring, size->rings> rings{};
std::array<loc::Polygon, size->polygons> polygons{};
const auto outline = loc::cells_to_multipolygon(cells, points, rings, polygons);
if (!outline) return std::printf("outline failed: %s\n", loc::error_name(outline.error()));
for (const loc::Polygon &polygon : outline->polygons)
  for (const loc::Ring &ring : outline->rings.subspan(polygon.first_ring, polygon.ring_count))
    for (const loc::LngLat &point : outline->points.subspan(ring.first, ring.count))
      std::printf("%.7f %.7f\n", point.longitude, point.latitude);
```

`multipolygon_capacity` bounds the output from the cell count. Each cell has at most 6 edges. An outline edge adds one point, two at odd (Class III) resolutions, the only ones where H3 adds a distortion vertex (`faceijk.c`). Each ring adds a closing point, and a set of n cells has at most n polygons and 2n rings. A smaller buffer is fine when you know the shape. A full buffer returns `PointBufferFull`, `RingBufferFull` or `PolygonBufferFull`, never a partial outline.

### Choosing the allocator

H3 allocates only while it traces an outline, through `H3_MEMORY` in the vendored `vendor/h3/h3lib/include/alloc.h`. With no prefix that is plain `malloc`, `calloc`, `realloc` and `free`. With a prefix such as `my_h3_`, H3 calls `my_h3_malloc`, `my_h3_calloc`, `my_h3_realloc` and `my_h3_free` instead, and your application defines all four with C linkage and libc semantics. The prefix is a compile definition, the vendored files do not change, and the exported H3 names stay unprefixed.

| Build | Setting | Default |
| :--- | :--- | :--- |
| ESP-IDF | `CONFIG_EMBEDDED_H3_LOCATION_ALLOC_PREFIX` in this component's `Kconfig` (menuconfig, or `sdkconfig.defaults`) | Empty, plain `malloc` |
| CMake | `-DEMBEDDED_H3_LOCATION_ALLOC_PREFIX=my_h3_` | Empty, plain `malloc` |

On ESP-IDF, when PSRAM serves `malloc` (`CONFIG_SPIRAM_USE_MALLOC`), a plain `malloc` of up to `CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL` bytes, 16384 by default, prefers internal RAM. To keep H3 in PSRAM, route the hooks to `heap_caps_*` with `MALLOC_CAP_SPIRAM`. [`examples/basic`](examples/basic) builds once with `sdkconfig.alloc`, which sets the prefix `example_h3_` over `heap_caps_*`, and CI checks that the image calls those hooks.

```cpp
#include <esp_heap_caps.h>
#include <embedded_h3/location.h>
using embedded_h3::location::nonzero_alloc_size;
constexpr uint32_t kCaps = MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT;
extern "C" {
void *my_h3_malloc(size_t size) { return heap_caps_malloc(nonzero_alloc_size(size), kCaps); }
void *my_h3_calloc(size_t n, size_t size) {
  return heap_caps_calloc(nonzero_alloc_size(n), nonzero_alloc_size(size), kCaps);
}
void *my_h3_realloc(void *p, size_t size) { return heap_caps_realloc(p, nonzero_alloc_size(size), kCaps); }
void my_h3_free(void *p) { heap_caps_free(p); }
}
```

Why the hooks round zero up. H3 v4.6.0 can ask for zero bytes. For the whole globe, the 122 resolution 0 cells, `createSortableLoopSet` calls `H3_MEMORY(malloc)(sizeof(SortableLoop) * numLoops)` with `numLoops` 0 (`cellsToMultiPoly.c` line 388) and takes the globe path only later (line 525). H3 reads a NULL result as a failed allocation. C lets `malloc(0)` return NULL, and ESP-IDF 6.1 always does. `heap_caps_aligned_alloc_base` returns NULL for size 0 (`components/heap/heap_caps_base.c` lines 113-116 at `fff9895c`), and `heap_caps_malloc`, `heap_caps_calloc`, `heap_caps_realloc` with a NULL pointer, and plain `malloc` all reach it. So hooks that pass the size straight through return `OutOfMemory` for the globe. `nonzero_alloc_size` turns 0 into 1 and leaves every other size alone. The same holds with no prefix, because plain `malloc` on ESP-IDF 6.1 is `heap_caps_malloc_default` (`components/esp_libc/src/heap.c`). Set a prefix and round zero up if your app may outline the whole globe on a device.

One caveat in H3 v4.6.0. `cellsToMultiPoly.c` line 352 calls plain `free` on a block from `H3_MEMORY(malloc)`, inside a `NEVER(err)` branch that H3 treats as unreachable. On ESP-IDF 6.1 plain `free` is `heap_caps_free` (`components/esp_libc/src/heap.c`), which takes any `heap_caps_*` block, so hooks over `heap_caps_*` are safe. Hooks over a separate pool would need that branch never to run.

The host test `test_multipolygon` builds the library with the prefix `eh3l_test_` and a counting allocator. It fails each H3 allocation in turn, for a normal cell set and for the whole globe, which H3 builds on its own path, and checks that every one returns `OutOfMemory` with nothing left allocated. It also makes the counting allocator return NULL for zero bytes, as ESP-IDF does, and checks that the whole globe then fails with `OutOfMemory` when the hooks pass the size through and succeeds when they round it up with `nonzero_alloc_size`. For 720 cells at resolution 8 on a 64 bit host, H3 peaked at about 700 KB with 720 separate cells, 560 KB for one solid blob and 600 KB for every other cell of a disk. The largest single block was 345,600 bytes. A 32 bit device uses less, because pointers are half the size, but nothing here measured a device.

## Migrating from v1

v2 breaks the v1 API on purpose. There are no aliases.

| v1 | v2 |
| :--- | :--- |
| `#include "aq_location.h"` | `#include <embedded_h3/location.h>` |
| `namespace aq::location` | `namespace embedded_h3::location` |
| C++17 | C++23 for the library and for any file that includes the header. ESP-IDF 6.1 `gnu++26` works |
| `bool f(..., T &out)` | `std::expected<T, Error> f(...)` |
| `kDefaultResolution = 5` | Removed. Pass your own limit to `coarsen()` |
| `resolution()` returns -1 when invalid | Returns `Error::InvalidCell` |
| `parse_cell(const char *, Cell &)` | `parse_cell(std::string_view)` |
| `format_cell(Cell, char *, size_t)` | `format_cell(Cell, std::span<char, 16>)` |
| `center_e7(Cell, int64_t &, int64_t &)` | `center_e7(Cell)` returns `E7{latitude, longitude}` |
| `valid_country(const char *)` | `valid_country(std::string_view)` |
| none | `parent_at(Cell, int)` for one fixed resolution. A firmware `published_cell(cell)` with `kPublishedResolution = 8` becomes `parent_at(cell, 8)`, with `Invalid` mapping to `InvalidCell` and `TooCoarse` to `TooCoarse` |

The CMake target `walkthru_earth::embedded_h3_location` and the component name `walkthru-earth/embedded-h3-location` stay the same. Cell values, cell text and center values are the same for the same input, because H3 and the rounding did not change.

## Reproducible images

H3 calls `assert()`, which expands `__FILE__`, and debug info names source paths. With `EMBEDDED_H3_LOCATION_MAP_PATHS` on, the default, CMake adds `-ffile-prefix-map` so this checkout becomes `embedded-h3-location` and its build directory becomes `embedded-h3-location-build`. The checkout map is public, because your debug info names the header directory. Turn it off with `-DEMBEDDED_H3_LOCATION_MAP_PATHS=OFF` if you map paths yourself. Our own code never uses `__FILE__`.

Evidence on 2026-11-09 with ESP-IDF 6.1 for ESP32-S3.

- With `CONFIG_APP_REPRODUCIBLE_BUILD=y`, `examples/basic` built from two checkout paths gave the same app image, SHA-256 `9e010c6ffa9cabb568a0081ca183e43756e0059cda58128ae49256750ea7760b`. Neither `.bin` nor `.elf` held the checkout path.
- Without that option, the map alone left no checkout path in the `.bin` or the `.elf`.
- With the map off, the `.bin` held the absolute path of `vendor/h3/h3lib/lib/h3Index.c` from an H3 assert.

CI repeats the two path build on every pull request. The IDF Component Manager finds an `override_path` component by its directory name, so keep the checkout folder named `embedded-h3-location`.

## Develop

The host commands are the same on macOS and Linux. CI runs the two presets with Xcode 27 on Apple silicon and on Ubuntu 26.04. It does not run the `tools/` scripts on macOS. The build needs Clang, CMake 3.21 or later, Make, Git and Python 3.

| System | Install |
| :--- | :--- |
| macOS | `xcode-select --install`, then CMake from [cmake.org](https://cmake.org/download/) or `brew install cmake` |
| Fedora | `sudo dnf install clang cmake make git python3` |
| Ubuntu 26.04 | `sudo apt install clang cmake make git python3` |

```bash
cmake --preset dev        # Debug, ASan and UBSan, writes build/compile_commands.json for clangd
cmake --build --preset dev
ctest --preset dev
cmake --preset release && cmake --build --preset release && ctest --preset release
tools/mutation_test.sh    # every guard mutant must be killed
tools/check_h3_release.sh # warns when uber/h3 has a newer release
```

**Compiler.** The presets and `tools/mutation_test.sh` use Clang on both systems, because it brings its own ASan and UBSan runtimes. Fedora's GCC does not, so a sanitizer build with it stops at link with `cannot find /usr/lib64/libasan.so` until you run `sudo dnf install libasan libubsan`. The presets set `CC` and `CXX` themselves, so they ignore the values in your shell. To use GCC with a preset, run `cmake --preset dev --fresh -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++`. On a Mac plain `gcc` is Apple Clang, so name a versioned GCC there. The mutation script does use your `CC` and `CXX`. A build folder keeps the compiler it was first configured with, so run `cmake --preset dev --fresh` once to move an old one to Clang. `--fresh` needs CMake 3.24.

**Editor support.** clangd is in `clang-tools-extra` on Fedora and in `clangd` on Ubuntu. A top level host configure always writes `compile_commands.json` (`CMAKE_EXPORT_COMPILE_COMMANDS`), and the committed [`.clangd`](.clangd) reads the one in `build/`, so run `cmake --preset dev` once. CMake generates `h3api.h` into `build/include` at that step, so `src/multipolygon.cpp`, the tests and anything else that includes it shows errors in the editor until then. Before a configure, a fallback gives clangd `-std=c++23` with `include/` and `src/` on the path. `clangd --check=tests/test_multipolygon.cpp` reports 0 errors after `cmake --preset dev`.

The tests cover every `Error` value, every H3 error code mapping, the resolution and coordinate bounds, pentagons, invalid cells, coarsening monotonicity and `parent_at` against H3 `cellToParent` for every input and target resolution. For outlines they cover holes, islands, pentagons at every odd resolution, the poles, the whole globe from the 122 resolution 0 cells, every buffer limit, malformed H3 output, each failed allocation, and hundreds of random sets compared bit for bit with H3 `cellsToLinkedMultiPolygon`. `test_multipolygon` runs on a library built with a counting allocator prefix and `test_multipolygon_malloc` runs the same checks on a library that calls plain `malloc`. With `EMBEDDED_H3_LOCATION_ALLOC_PREFIX` set, the public library keeps your prefix and the tests build their own unprefixed copy. `tools/mutation_test.sh` breaks each guard in `src/location.cpp`, `src/multipolygon.cpp`, `multipolygon_capacity` and `nonzero_alloc_size` one at a time and checks that the tests fail. Maintainer rules and the H3 upgrade steps are in [`AGENTS.md`](AGENTS.md).

**ESP-IDF build.** These commands ran on Linux with ESP-IDF 6.1.1. They have not been run on macOS. The checkout folder must be named `embedded-h3-location`, also for a git worktree, or the component manager cannot find the component. Install ESP-IDF 6.1.1, the version the OpenSensor firmware pins, with the Espressif guide for [macOS](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32s3/get-started/macos-setup.html) or [Linux](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32s3/get-started/linux-setup.html), [activate it in your shell](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32s3/get-started/linux-macos-start-project.html#activate-the-environment), then build the example with the default allocator and with the prefix.

```bash
cd examples/basic
idf.py set-target esp32s3 && idf.py build
alloc=(-B build-alloc -DSDKCONFIG=build-alloc/sdkconfig "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.alloc")
idf.py "${alloc[@]}" set-target esp32s3 && idf.py "${alloc[@]}" build
```

To compare two images byte for byte, build two copies without `.git`, as CI does. ESP-IDF writes the `git describe` version into the image, so a git checkout and a plain copy differ there.

## Upstream H3 fixes in the vendored release

We vendor uber/h3 v4.6.0, the newest release, tagged on 2026-11-18 at commit `33ec6280`. We never vendor `master`. The upstream `CHANGELOG.md` at that tag lists these fixes that touch code we compile. Its Unreleased section was empty on 2026-11-21, when master was the same commit as the tag.

| Fix | Upstream | Effect here |
| :--- | :--- | :--- |
| Latitude precision near the poles in `cellToLatLng` and `cellToBoundary` | [#1255](https://github.com/uber/h3/pull/1255) | `vec3ToLatLng` now takes the latitude from `atan2` in place of `asin`. `center_degrees`, `center_e7` and the outline points of `cells_to_multipolygon` go through it, so their last bits can change, most near the poles. We have not measured the size of the change |
| Out of bounds write in `gridRing` with a negative `k` | [#1235](https://github.com/uber/h3/pull/1235) | Our API never calls `gridRing` |
| Out of bounds read in `_baseCellToCCWrot60` when `face == NUM_ICOSA_FACES` | [#1224](https://github.com/uber/h3/pull/1224) | Only the vertex functions call it, and our API does not |
| Signed overflow in `maxPolygonToCellsSize` and `uncompactCellsSize` | [#1204](https://github.com/uber/h3/pull/1204), [#1231](https://github.com/uber/h3/pull/1231), [#1205](https://github.com/uber/h3/pull/1205) | Our API calls neither |
| `dirFaces` initialized in `vertexRotations` | [#1273](https://github.com/uber/h3/pull/1273) | A compiler warning fix in vertex code we do not call |

H3 4.6.0 also adds `edgeToVertexes` and an internal Gosper island iterator in `iterGosper.c`, which the manifest lists and the build compiles. `mathExtensions.h` now stops the build with `#error` when `FLT_EVAL_METHOD` is not 0 or 1, that is when double math runs at extended precision. `cellsToMultiPoly.c`, `cellsToMultiPoly.h` and `alloc.h` are byte for byte the same as in v4.5.0, so the allocator notes above still hold.

`tools/check_h3_release.sh` runs in CI on every pull request and fails the weekly scheduled run once a newer release exists. On a pull request it only warns, also when GitHub cannot be reached. The weekly run fails in both cases.

## License and attribution

Walkthru.Earth code in this repository (`include/`, `src/`, `tests/`, `tools/`, `examples/`, build files and docs) is licensed under the **Creative Commons Attribution 4.0 International Public License (CC-BY-4.0)**. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). CC-BY-4.0 does not cover the third-party code below.

> **Attribution.** Any application, firmware image, product, dataset or document that uses `embedded-h3-location` must credit **Walkthru.Earth** ([https://walkthru.earth](https://walkthru.earth)) in a visible place. For example
>
> *"Spatial indexing and privacy coarsening by [Walkthru.Earth](https://walkthru.earth) (`walkthru-earth/embedded-h3-location`), licensed under CC-BY-4.0."*

The component manifest declares `license: "CC-BY-4.0 AND Apache-2.0"` for both parts. The [manifest reference](https://docs.espressif.com/projects/idf-component-manager/en/latest/reference/manifest_file.html#license) asks for an SPDX license identifier, and this value is an SPDX expression. The registry accepts expressions in practice. Espressif's own `espressif/quickjs-ng` 0.14.0 declares `license: MIT AND Apache-2.0` in its `idf_component.yml`, and the registry API lists it with that name, checked on 2026-11-09. `vendor/h3/` keeps Apache-2.0 with its own `LICENSE` and `NOTICE` either way.

### Third-party notices

| Component | Location | License | Copyright |
| :--- | :--- | :--- | :--- |
| [Uber H3](https://github.com/uber/h3) v4.6.0, commit `33ec62807261311a26eb59f8a1c95163c988efff`, unmodified | `vendor/h3/` | Apache-2.0, see [`vendor/h3/LICENSE`](vendor/h3/LICENSE) and [`vendor/h3/NOTICE`](vendor/h3/NOTICE) | Copyright 2017-2021 Uber Technologies, Inc. |

A firmware image or binary that links this library contains compiled H3 code. Ship the Apache-2.0 license text and the H3 `NOTICE` file with it, next to the Walkthru.Earth attribution.

Other credits, none of them copied code.

- The ISO 3166-1 alpha-2 table in `src/iso_alpha2.h` is factual data, 249 assigned codes from a 2026-10-09 snapshot of the UN M49 ISO-alpha2 table plus the ISO assignment for `TW`. Sources are listed in the header.
- Test fixtures in `tests/` reuse example values from the official H3 documentation.
