# Installation

This page describes how to build, install, configure and verify **gstklvplugin v1.0.2**.

The canonical build/test system is **Meson**. CMake remains an alternative build path and is used to build the C++ example applications.

## Choose a workflow

```mermaid
flowchart TD
    SRC[(gstklvplugin source)] --> DEC{"What do you need?"}
    DEC -->|Develop| DEV["Meson build + devenv"]
    DEC -->|Install from source| SYS["Meson install"]
    DEC -->|Install release artifact| DEB[/"Debian package"/]
    DEC -->|Build C++ examples| CMA["CMake"]
    DEC -->|ARM / Raspberry Pi| ARM["Native Meson build"]
    DEV --> VERIFY{{"gst-inspect"}}
    SYS --> VERIFY
    DEB --> VERIFY
    CMA --> VERIFY
    ARM --> VERIFY
    VERIFY --> READY(["Plugin available"])

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef package fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class DEC decision;
    class DEV,SYS,CMA,ARM build;
    class DEB package;
    class VERIFY,READY success;
```

## Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y \
  meson ninja-build pkg-config python3 \
  gstreamer1.0-tools \
  libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev
```

For the runnable examples:

```bash
sudo apt-get install -y \
  python3-gi python3-gst-1.0 \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav
```

Optional:

```bash
sudo apt-get install -y clang-format g++ cmake graphviz
```

## Clone and select baseline

```bash
git clone https://github.com/mkassimi98/gstklvplugin.git
cd gstklvplugin
git checkout v1.0.2
```

## Meson build

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
```

Existing tree:

```bash
meson setup --reconfigure build
```

Clean rebuild:

```bash
meson setup build --wipe
```

## Develop without installing

```bash
meson devenv -C build
```

Then:

```bash
gst-inspect-1.0 --plugin klvplugin
gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
```

Manual environment:

```bash
export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
```

## Environment variables

| Variable | Use |
|---|---|
| `GST_PLUGIN_PATH` | uninstalled/custom plugin directory |
| `KLV_TAGS_INI` | explicit ST 0601 registry path |
| `GST_REGISTRY` | isolated/disposable GStreamer plugin cache |
| `KLV_DEBUG` | additional `klvframeinject` diagnostics |
| `GST_DEBUG` | normal GStreamer debugging |

Clean-registry check:

```bash
GST_REGISTRY=/tmp/gst-registry-gstklvplugin.bin \
GST_PLUGIN_PATH="$PWD/build/src" \
KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini" \
gst-inspect-1.0 --plugin klvplugin
```

## Full validation

```bash
./scripts/check_all.sh
```

```mermaid
flowchart LR
    START(["check_all.sh"]) --> BUILD["Compile"]
    BUILD --> TEST{{"Meson tests"}}
    TEST --> FORMAT{{"Formatting"}}
    FORMAT --> PY{{"Python checks"}}
    PY --> DOC{{"Strict Doxygen"}}
    DOC --> PASS(["Validation complete"])

    classDef command fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START command;
    class BUILD process;
    class TEST,FORMAT,PY,DOC validation;
    class PASS success;
```

## System installation

```bash
meson setup build --prefix /usr/local
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

Installed runtime components include:

```text
${libdir}/gstreamer-1.0/gstklvplugin.so
${prefix}/share/gstklvplugin/stanag4609_tags.ini
```

Query the native plugin directory:

```bash
pkg-config --variable=pluginsdir gstreamer-1.0
```

## Installation helper

```bash
sudo ./scripts/install_plugin.sh \
  --run-checks --install --prefix /usr/local
```

Staging:

```bash
./scripts/install_plugin.sh \
  --run-checks --install --prefix /usr \
  --destdir /tmp/gstklvplugin-stage
```

## Debian package

```bash
./packaging/deb/build_deb.sh --run-checks
sudo apt install ./packaging/out/gstklvplugin_1.0.2_<architecture>.deb
```

## CMake alternative

```bash
cmake -S . -B build-cmake
cmake --build build-cmake
```

Examples:

```bash
cmake -S . -B build-cmake -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
cmake --build build-cmake
```

Meson remains the canonical test runner.

## ARM / Raspberry Pi

Native ARM builds use the same Meson workflow and native multiarch `libdir`. Cross-compilation requires a target sysroot, GStreamer target headers/libraries, cross compiler and Meson cross file.

## Blacklist recovery

```bash
gst-inspect-1.0 -b
```

Use an isolated registry first. If the actual loading problem has been fixed, stale user registry files can be removed and regenerated.

Debug loader failures:

```bash
GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin

ldd build/src/gstklvplugin.so
```

## Functional verification

```bash
python3 examples/test_95_tags.py
```

A healthy build should have all four elements visible, the registry found, Meson tests passing and the full Tags 1–95 example working.

## Next

- [[Quick-Start|Quick Start]]
- [[Troubleshooting]]



## Version and toolchain baseline

The build files currently declare:

| Item | Baseline |
|---|---|
| Project version | `1.0.2` |
| C dialect | GNU11 / C11-compatible |
| Minimum GStreamer | `1.20` |
| Minimum Meson | `0.62` |
| Minimum CMake | `3.16` |
| Python examples | Python 3; project badge/documentation targets modern Python 3 |
| Plugin license | `AGPL-3.0-only` |

### Why Meson is the canonical workflow

Meson owns the project test topology and defines the development environment. `meson devenv` automatically points GStreamer at the uninstalled shared object and points the plugin at the source-tree registry.

That gives a clean loop:

```mermaid
flowchart LR
    SRC[(Source)] --> CFG["meson setup build"]
    CFG --> COMP["meson compile -C build"]
    COMP --> TEST{"meson test"}
    TEST --> DEV["meson devenv -C build"]
    DEV --> INSPECT{"gst-inspect"}
    INSPECT --> EX["Examples / application"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef check fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef run fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class CFG,COMP,DEV build;
    class TEST,INSPECT check;
    class EX run;
```

## Runtime dependency strategy

Do not install every GStreamer plugin family blindly on constrained targets. Start with the components required by the actual pipeline:

- core/base for GStreamer itself;
- `mpegtsmux` / `tsdemux` from the relevant plugin sets;
- H.264/H.265 parser/codec plugins;
- SRT only when using SRT;
- display sinks only on GUI targets.

For desktop development, installing the standard Base/Good/Bad/Ugly/libav collections is convenient.

## Build-tree vs installed-tree behaviour

### Build tree

```text
GST_PLUGIN_PATH = <repo>/build/src
KLV_TAGS_INI    = <repo>/data/stanag4609_tags.ini
```

### Installed tree

```text
plugin   -> $libdir/gstreamer-1.0/gstklvplugin.so
registry -> $prefix/share/gstklvplugin/stanag4609_tags.ini
```

The plugin also has a compiled-in default registry path generated by the build system.

## Deployment verification checklist

After copying/installing artifacts, validate in this order:

1. confirm the `.so` exists in the expected plugin directory;
2. check its ELF dependencies with `ldd`;
3. run `gst-inspect-1.0 --plugin klvplugin`;
4. run `gst-inspect-1.0 --exists` for all four element factories;
5. check blacklist state;
6. verify `KLV_TAGS_INI` or installed registry;
7. run the 95-tag example;
8. run one end-to-end TS/SRT/UDP smoke path.

## Common installation mistakes

### Reusing a stale GStreamer registry

A previously broken plugin can stay blacklisted even after replacing the `.so`. Use a clean temporary `GST_REGISTRY` before deleting the user's normal cache.

### Mixing GStreamer installations

A plugin compiled against one prefix can accidentally be loaded by another GStreamer installation. Compare:

```bash
which gst-inspect-1.0
pkg-config --modversion gstreamer-1.0
pkg-config --variable=pluginsdir gstreamer-1.0
ldd build/src/gstklvplugin.so
```

### Missing registry file

The shared library can load while metadata conversion remains incomplete because the INI registry is not found. Treat plugin discovery and metadata-registry discovery as two separate checks.

## References

### Project
- [meson.build](https://github.com/mkassimi98/gstklvplugin/blob/main/meson.build)
- [meson_options.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/meson_options.txt)
- [CMakeLists.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/CMakeLists.txt)
- [src/meson.build](https://github.com/mkassimi98/gstklvplugin/tree/main/src/meson.build)
- [doc/installation.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/installation.md)
- [scripts/dev_env.sh](https://github.com/mkassimi98/gstklvplugin/tree/main/scripts/dev_env.sh)
- [scripts/install_plugin.sh](https://github.com/mkassimi98/gstklvplugin/tree/main/scripts/install_plugin.sh)
- [packaging/deb/build_deb.sh](https://github.com/mkassimi98/gstklvplugin/tree/main/packaging/deb/build_deb.sh)
### Upstream build/runtime docs
- [Meson documentation](https://mesonbuild.com/)
- [Meson `devenv` command](https://mesonbuild.com/Commands.html#devenv)
- [CMake documentation](https://cmake.org/cmake/help/latest/)
- [GStreamer documentation](https://gstreamer.freedesktop.org/)
- [GStreamer plugin development guide](https://gstreamer.freedesktop.org/documentation/plugin-development/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
