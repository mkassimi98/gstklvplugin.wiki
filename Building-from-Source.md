# Building from Source

## Meson

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
meson devenv -C build
```

Build output:

```text
build/src/gstklvplugin.so
```

## Source modules

```text
src/plugins
src/klv
src/ts
include/gstklv
```

## CMake alternative

```bash
cmake -S . -B build-cmake
cmake --build build-cmake
```

C++ examples:

```bash
cmake -S . -B build-cmake -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
cmake --build build-cmake
```

Meson remains the canonical test runner.

## Quality helpers

```bash
./scripts/run_clang_tools.sh --format-check
./scripts/run_doxygen.sh --strict
./scripts/check_all.sh
```



## Build-system responsibilities

### Meson

- canonical plugin build;
- test enable/disable option;
- `meson devenv`;
- install data/docs;
- source/test subdirectories.

### CMake

- alternative plugin build;
- C++ example executables;
- GNUInstallDirs-aware install path;
- formatting targets.

## Important version fields

A release review should compare all version-bearing locations, including the root Meson project, CMake project and plugin compile definition/fallback.

> [!WARNING]
> During this Wiki audit, `meson.build` and `CMakeLists.txt` report `1.0.2`, while the current `src/meson.build` still contains a compile definition `PACKAGE_VERSION="1.0.1"`. The fallback in `src/plugins/plugin.c` is `1.0.2`.
>
> This is listed in the package's **MAINTAINER-NOTES.md** because it should preferably be corrected in source rather than normalised away by the Wiki.

## Test option

Meson exposes:

```text
-Dtests=auto|enabled|disabled
```

through the feature option defined in `meson_options.txt`.

When tests are enabled/found, the build includes both `tests/check` and `tests/smoke`.

## Warning/standard baseline

The project configures:

```text
warning_level=2
c_std=gnu11
```

and links against GStreamer, GStreamer Base, GLib and libm.

## Reproducible build advice

For a production build record:

```bash
git rev-parse HEAD
meson --version
ninja --version
pkg-config --modversion gstreamer-1.0
cc --version
```

Store those values with release/build artifacts.

## Build directory strategy

Keep separate build directories for separate purposes. This avoids accidental configuration carry-over and makes failure reproduction much easier:

```text
build/          normal Meson development
build-debug/    optional debug/sanitizer experiments
build-cmake/    CMake/C++ example build
```

A Meson build directory is stateful. If compiler, prefix, feature options or dependency roots change substantially, prefer a new build directory or `meson setup --wipe` instead of trying to repair an unknown configuration in place.

## Dependency discovery

GStreamer is resolved through `pkg-config`. When multiple GStreamer installations exist on the same machine, verify the build and runtime are seeing the same prefix:

```bash
pkg-config --modversion gstreamer-1.0
pkg-config --variable=pluginsdir gstreamer-1.0
which gst-inspect-1.0
gst-inspect-1.0 --version
```

Mixing a distribution GStreamer with headers or plugins from another prefix is a common source of plugin-load and ABI confusion.

## Development loop

A practical contributor loop is:

```bash
meson compile -C build
meson test -C build --print-errorlogs
meson devenv -C build -- gst-inspect-1.0 --plugin klvplugin
```

Before a pull request or release candidate:

```bash
./scripts/check_all.sh
```

## Doxygen API reference

The repository includes a Doxygen configuration for lower-level source/API documentation:

```bash
./scripts/run_doxygen.sh --strict
```

The Wiki should remain the integration/architecture guide; Doxygen is the better place for function-level API browsing.

## Troubleshooting source builds

| Symptom | Check first |
|---|---|
| `gst-inspect` cannot find plugin | `GST_PLUGIN_PATH` / `meson devenv` |
| plugin is blacklisted | clean `GST_REGISTRY`, loader debug, `ldd` |
| tags decode without scaling | `KLV_TAGS_INI` |
| C++ examples missing | CMake configured with `GSTKLVPLUGIN_BUILD_EXAMPLES=ON` |
| Meson tests unexpectedly absent | `meson_options.txt`, test feature configuration |

See [[Troubleshooting]] for the full diagnostic path.

## References

- [meson.build](https://github.com/mkassimi98/gstklvplugin/blob/main/meson.build)
- [meson_options.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/meson_options.txt)
- [src/meson.build](https://github.com/mkassimi98/gstklvplugin/tree/main/src/meson.build)
- [CMakeLists.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/CMakeLists.txt)
- [CMake modules](https://github.com/mkassimi98/gstklvplugin/tree/main/cmake/)
- [Meson documentation](https://mesonbuild.com/)
- [CMake documentation](https://cmake.org/cmake/help/latest/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
