# Installation

This page describes how to build, install, configure and verify **gstklvplugin**.

The canonical build and test system for the project is **Meson**. CMake is also supported as an alternative build path and is primarily useful when building the C++ example applications.

The current Wiki baseline is:

```text
gstklvplugin v1.0.2
GStreamer >= 1.20
MISB ST 0601.8
```

---

## 1. Choose a workflow

The recommended installation path depends on what you are trying to do.

```mermaid
flowchart TD
    SRC[(gstklvplugin source)] --> DEC{"What do you need?"}

    DEC -->|Develop the plugin| DEV["Meson build"]
    DEC -->|Install from source| SYS["Meson system install"]
    DEC -->|Install a release package| DEB[/Debian package/]
    DEC -->|Build C++ examples| CMA["CMake build"]
    DEC -->|Use a container| DOC["Docker workflow"]
    DEC -->|Deploy on ARM| ARM["Native Meson build"]

    DEV --> ENV(["meson devenv"])
    SYS --> VERIFY(["gst-inspect verification"])
    DEB --> VERIFY
    CMA --> VERIFY
    ARM --> VERIFY

    ENV --> VERIFY
    DOC --> VERIFY

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef package fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef verify fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    classDef container fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class DEC decision;
    class DEV,SYS,CMA,ARM build;
    class DEB package;
    class ENV,VERIFY verify;
    class DOC container;
```

For most contributors, the recommended workflow is:

```text
Meson
  │
  ├── configure
  ├── compile
  ├── test
  └── meson devenv
```

---

# 2. Prerequisites

On Ubuntu or Debian:

```bash
sudo apt-get update

sudo apt-get install -y \
  meson \
  ninja-build \
  pkg-config \
  python3 \
  gstreamer1.0-tools \
  libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev
```

These dependencies provide:

| Component | Purpose |
|---|---|
| `meson` | Project configuration |
| `ninja-build` | Meson compilation backend |
| `pkg-config` | GStreamer dependency discovery |
| `python3` | Scripts, examples and tooling |
| `gstreamer1.0-tools` | `gst-inspect-1.0`, `gst-launch-1.0`, etc. |
| `libgstreamer1.0-dev` | GStreamer development API |
| `libgstreamer-plugins-base1.0-dev` | Base plugin APIs and test infrastructure |

The Meson test suite also uses the GStreamer testing APIs supplied by the development packages above.

---

# 3. Runtime GStreamer plugins

The `gstklvplugin` library itself does not require every GStreamer plugin collection.

However, the example pipelines use components such as:

```text
H.264 / H.265 encoding
H.264 / H.265 parsing
MPEG-TS muxing and demuxing
SRT
UDP
video decoding
```

For a typical Ubuntu/Debian development workstation:

```bash
sudo apt-get install -y \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav
```

The exact runtime dependencies depend on the pipeline.

For example, a system may use:

```text
x264enc
x265enc
mpegtsmux
tsdemux
srtsrc
srtsink
udpsrc
udpsink
```

or platform-specific hardware encoders and decoders.

---

# 4. Optional development tools

For repository development and complete validation:

```bash
sudo apt-get install -y \
  clang-format \
  g++ \
  graphviz
```

| Tool | Purpose |
|---|---|
| `clang-format` | C/C++ formatting validation |
| `g++` | C++ examples |
| `graphviz` | Doxygen diagrams |

These are not required simply to load the plugin at runtime.

---

# 5. Get the source

Clone the repository:

```bash
git clone https://github.com/mkassimi98/gstklvplugin.git
cd gstklvplugin
```

The stable branch is:

```text
main
```

Development and integration work normally targets:

```text
devel
```

Released versions are represented by immutable Git tags.

---

# 6. Build a specific release

For a reproducible build, check out a release tag.

For the current Wiki baseline:

```bash
git checkout v1.0.2
```

This gives:

```text
gstklvplugin v1.0.2
```

rather than an arbitrary development snapshot.

For deployments, using a specific release tag is recommended.

---

# 7. Recommended Meson build

Configure the project:

```bash
meson setup build
```

Compile:

```bash
meson compile -C build
```

Run the test suite:

```bash
meson test -C build --print-errorlogs
```

The normal development workflow is:

```mermaid
flowchart LR
    SRC[(Source tree)] --> CFG["meson setup build"]
    CFG --> BUILD["meson compile -C build"]

    BUILD --> PLUGIN[/"gstklvplugin.so"/]
    BUILD --> TESTS[["Meson test binaries"]]

    PLUGIN --> ENV(["meson devenv"])
    TESTS --> TEST{{"meson test"}}

    TEST --> OK(["Tests passed"])
    ENV --> READY(["Development environment"])

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class CFG,BUILD build;
    class PLUGIN artifact;
    class TESTS test;
    class TEST test;
    class ENV,READY,OK success;
```

---

# 8. Reconfigure an existing build

If `build/` already contains a configured Meson tree, reconfigure it with:

```bash
meson setup --reconfigure build
```

For example, to change the installation prefix:

```bash
meson setup --reconfigure build --prefix /usr/local
```

If a completely clean rebuild is required:

```bash
meson setup build --wipe
```

Then:

```bash
meson compile -C build
meson test -C build --print-errorlogs
```

---

# 9. Develop without installing

During development, the plugin normally does **not** need to be installed into the system GStreamer directory.

Enter the Meson development environment:

```bash
meson devenv -C build
```

The repository configures the build-local environment so that:

```text
GST_PLUGIN_PATH
```

points to:

```text
<repository>/build/src
```

and:

```text
KLV_TAGS_INI
```

points to:

```text
<repository>/data/stanag4609_tags.ini
```

The resulting relationship is:

```mermaid
flowchart LR
    PLUGIN[/"build/src/gstklvplugin.so"/] --> ENV{{"Meson devenv"}}
    REG[(stanag4609_tags.ini)] --> ENV

    ENV --> GST(["GStreamer"])

    GST --> ENC["klvmetaenc"]
    GST --> DEC["klvmetadec"]
    GST --> INJ["klvframeinject"]
    GST --> PMT["tspmtrewrite"]

    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef config fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef env fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class PLUGIN artifact;
    class REG config;
    class ENV env;
    class GST runtime;
    class ENC,DEC,INJ,PMT plugin;
```

---

# 10. Verify the uninstalled plugin

Inside:

```bash
meson devenv -C build
```

run:

```bash
gst-inspect-1.0 --plugin klvplugin
```

The plugin should expose:

```text
klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
```

Inspect individual elements:

```bash
gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
```

---

# 11. One-command development verification

A command can also be executed directly inside the Meson environment:

```bash
meson devenv -C build \
  gst-inspect-1.0 --plugin klvplugin
```

This is particularly useful for:

```text
CI
scripts
automated checks
quick local verification
```

---

# 12. Manual environment configuration

If `meson devenv` is not being used, the development paths can be exported manually:

```bash
export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
```

Then:

```bash
gst-inspect-1.0 --plugin klvplugin
```

```mermaid
flowchart LR
    SO[/"gstklvplugin.so"/] -->|GST_PLUGIN_PATH| GST(["GStreamer"])
    INI[(ST 0601 registry)] -->|KLV_TAGS_INI| GST

    GST --> ENC["klvmetaenc"]
    GST --> DEC["klvmetadec"]
    GST --> INJ["klvframeinject"]
    GST --> PMT["tspmtrewrite"]

    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class SO artifact;
    class INI registry;
    class GST runtime;
    class ENC,DEC,INJ,PMT plugin;
```

---

# 13. `GST_PLUGIN_PATH`

`GST_PLUGIN_PATH` tells GStreamer where additional plugin libraries can be found.

For an uninstalled build:

```bash
export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
```

Conceptually:

```text
GST_PLUGIN_PATH
       │
       ▼
build/src/
       │
       ▼
gstklvplugin.so
```

It is primarily needed while running directly from the build tree.

After a correct system installation, GStreamer normally discovers the plugin through its standard plugin path.

---

# 14. `KLV_TAGS_INI`

The ST 0601.8 registry is stored in:

```text
data/stanag4609_tags.ini
```

For an uninstalled build:

```bash
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
```

The current registry represents:

```text
MISB ST 0601.8
Tags 1–95
```

For installed builds, the registry is installed under:

```text
${prefix}/share/gstklvplugin/stanag4609_tags.ini
```

---

# 15. `KLV_DEBUG`

Additional diagnostics for `klvframeinject` can be enabled with:

```bash
export KLV_DEBUG=1
```

This can help inspect:

```text
generated KLV packets
metadata values
buffer timestamps
packet sizes
```

This environment variable is independent from the normal GStreamer debugging system.

---

# 16. `GST_DEBUG`

Enable GStreamer diagnostics with:

```bash
export GST_DEBUG=3
```

For detailed plugin discovery:

```bash
GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
```

This is useful when diagnosing:

```text
plugin search paths
shared-library loading
registry behaviour
plugin initialization
```

---

# 17. Full validation

The repository provides:

```bash
./scripts/check_all.sh
```

This is the recommended complete validation bundle.

```mermaid
flowchart TD
    START(["./scripts/check_all.sh"]) --> BUILD["Compile project"]
    BUILD --> TEST{{"Meson tests"}}

    TEST --> FORMAT{{"clang-format validation"}}
    FORMAT --> PY{{"Python validation"}}
    PY --> DOXY{{"Strict Doxygen generation"}}

    DOXY --> PASS(["Validation complete"])

    classDef command fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START command;
    class BUILD process;
    class TEST,FORMAT,PY,DOXY test;
    class PASS success;
```

The validation bundle includes:

- Meson compilation;
- Meson tests;
- `clang-format --dry-run --Werror`;
- Python bytecode checks for scripts and examples;
- strict Doxygen generation.

Run it before:

```text
pull requests
releases
packaging
deployment
```

whenever possible.

---

# 18. Formatting helpers

Apply repository formatting:

```bash
./scripts/run_clang_tools.sh --format
```

Check formatting without modifying files:

```bash
./scripts/run_clang_tools.sh --format-check
```

Equivalent CMake targets are also available:

```bash
cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON

cmake --build build-cmake --target format
cmake --build build-cmake --target format-check
```

---

# 19. Development environment helper

The repository provides:

```bash
./scripts/dev_env.sh
```

It configures and builds the default development tree when required, then opens a shell with:

```text
GST_PLUGIN_PATH
KLV_TAGS_INI
GST_REGISTRY
```

already configured.

Run a command directly:

```bash
./scripts/dev_env.sh -- \
  gst-inspect-1.0 --plugin klvplugin
```

---

# 20. System-wide installation with Meson

For an installation under `/usr/local`:

```bash
meson setup build --prefix /usr/local
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

For an existing build tree:

```bash
meson setup --reconfigure build --prefix /usr/local
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

---

# 21. Installed files

A normal installation contains two important runtime components:

```mermaid
flowchart TD
    INSTALL(["meson install"]) --> PLUGIN[/"GStreamer plugin"/]
    INSTALL --> REG[(ST 0601 registry)]

    PLUGIN --> SO["libdir/gstreamer-1.0/gstklvplugin.so"]
    REG --> INI["share/gstklvplugin/stanag4609_tags.ini"]

    classDef command fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef path fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class INSTALL command;
    class PLUGIN artifact;
    class REG registry;
    class SO,INI path;
```

The plugin filename is:

```text
gstklvplugin.so
```

The exact `libdir` depends on the target architecture and Linux distribution.

---

# 22. Find the GStreamer plugin directory

Query the target system:

```bash
pkg-config --variable=pluginsdir gstreamer-1.0
```

On a Debian-family x86-64 system this may resemble:

```text
/usr/lib/x86_64-linux-gnu/gstreamer-1.0
```

Other architectures use their corresponding multiarch directory.

Deployment scripts should therefore avoid hard-coding:

```text
x86_64-linux-gnu
```

when they are intended to support multiple architectures.

---

# 23. Automated installation helper

The repository provides:

```bash
./scripts/install_plugin.sh
```

For a full configure/build/validate/install flow:

```bash
sudo ./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr/local
```

The helper supports:

```text
--build-dir
--prefix
--reconfigure
--skip-build
--run-checks
--skip-doxygen
--install
--destdir
```

The helper itself does not automatically elevate privileges.

Use the privilege model appropriate for the selected installation prefix.

---

# 24. Staged installation

For packaging or deployment preparation:

```bash
./scripts/install_plugin.sh \
  --run-checks \
  --install \
  --prefix /usr \
  --destdir /tmp/gstklvplugin-stage
```

The workflow is:

```mermaid
flowchart LR
    SRC[(Source)] --> BUILD["Meson build"]
    BUILD --> VALID{{"Validation"}}
    VALID --> STAGE[/"DESTDIR staging tree"/]

    STAGE --> SO["gstklvplugin.so"]
    STAGE --> INI["stanag4609_tags.ini"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef stage fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class BUILD build;
    class VALID validation;
    class STAGE stage;
    class SO,INI artifact;
```

This is useful for:

```text
Debian packaging
container images
CI
deployment bundles
filesystem inspection
```

---

# 25. CMake alternative

Meson is the canonical build and test workflow.

CMake remains available as an alternative:

```bash
cmake -S . -B build-cmake
cmake --build build-cmake
```

Install:

```bash
sudo cmake --install build-cmake
```

The CMake installation uses:

```text
${CMAKE_INSTALL_LIBDIR}/gstreamer-1.0
```

which supports Debian multiarch layouts.

---

# 26. Build the C++ examples

Enable the example executables with:

```bash
cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
```

Then:

```bash
cmake --build build-cmake
```

The example applications cover:

```text
SRT sender
SRT receiver
UDP sender
UDP receiver
MPEG-TS recorder
MPEG-TS reader
```

> [!IMPORTANT]
> Meson remains the canonical test runner for the project.
>
> CMake is primarily an alternative build path and the build system used for the C++ example applications.

---

# 27. Build a Debian package

The repository provides:

```text
packaging/deb/build_deb.sh
```

Build a package:

```bash
./packaging/deb/build_deb.sh
```

Generated packages are placed in:

```text
packaging/out/
```

Run validation before packaging:

```bash
./packaging/deb/build_deb.sh --run-checks
```

The package version is read from:

```text
meson.build
```

unless explicitly overridden.

The architecture is normally detected using:

```text
dpkg-architecture
```

The resulting filename follows:

```text
gstklvplugin_<version>_<architecture>.deb
```

For example:

```text
gstklvplugin_1.0.2_amd64.deb
```

---

# 28. Debian package build flow

```mermaid
flowchart LR
    SRC[(Source tree)] --> MESON["Meson build"]
    MESON --> TEST{{"Optional validation"}}
    TEST --> STAGE[/"Temporary staging root"/]

    STAGE --> DEPS["dpkg-shlibdeps"]
    DEPS --> CTRL["Generate DEBIAN/control"]
    CTRL --> DEB[/"gstklvplugin .deb"/]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef staging fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef package fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class MESON build;
    class TEST test;
    class STAGE staging;
    class DEPS,CTRL package;
    class DEB output;
```

The packaging helper calculates shared-library dependencies using:

```text
dpkg-shlibdeps
```

instead of hard-coding them.

---

# 29. Install a Debian package

If a `.deb` package is available for the target architecture:

```bash
sudo apt install ./gstklvplugin_<version>_<architecture>.deb
```

For example:

```bash
sudo apt install ./gstklvplugin_1.0.2_amd64.deb
```

Using:

```bash
apt install ./package.deb
```

is generally preferable to:

```bash
dpkg -i package.deb
```

because `apt` can resolve missing package dependencies.

---

# 30. Raspberry Pi and ARM

Native builds are supported on Debian-family ARM systems such as:

```text
Raspberry Pi OS
Ubuntu ARM
Debian ARM
```

The normal Meson workflow applies:

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
sudo meson install -C build
```

The source tree remains architecture independent:

```mermaid
flowchart TD
    SRC[(gstklvplugin source)] --> ARCH{"Native target architecture"}

    ARCH -->|x86-64| AMD["amd64 build"]
    ARCH -->|64-bit ARM| A64["arm64 build"]
    ARCH -->|32-bit ARM| A32["armhf build"]

    AMD --> GST(["Native GStreamer plugin directory"])
    A64 --> GST
    A32 --> GST

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class ARCH decision;
    class AMD,A64,A32 build;
    class GST runtime;
```

Meson uses the platform's native `libdir`, so Debian-family multiarch plugin paths are handled automatically.

---

# 31. Native build vs cross-compilation

A native build means:

```text
Compile on ARM
      │
      ▼
Run on ARM
```

For example:

```text
Raspberry Pi
     │
     ├── compile
     └── execute
```

Cross-compilation is different:

```mermaid
flowchart LR
    HOST(["x86 development host"]) --> TOOL["Cross compiler"]
    SYSROOT[(ARM sysroot)] --> TOOL
    TARGETLIB[(ARM GStreamer development libraries)] --> TOOL

    TOOL --> BIN[/"ARM gstklvplugin.so"/]
    BIN --> TARGET(["ARM target"])

    classDef host fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef config fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef target fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class HOST host;
    class SYSROOT,TARGETLIB config;
    class TOOL build;
    class BIN artifact;
    class TARGET target;
```

Cross-compilation additionally requires:

```text
cross compiler
target sysroot
Meson cross file
target GStreamer development libraries
architecture-specific dependencies
```

The repository does not currently ship preconfigured Meson cross files for every target platform.

---

# 32. How GStreamer discovers gstklvplugin

GStreamer maintains a plugin registry.

The normal discovery process is:

```mermaid
flowchart TD
    START(["gst-inspect-1.0"]) --> SEARCH["Search plugin paths"]
    SEARCH --> FOUND{"gstklvplugin.so found?"}

    FOUND -->|No| MISSING(["Plugin unavailable"])
    FOUND -->|Yes| LOAD["Load shared library"]

    LOAD --> INIT{"Plugin initialization succeeds?"}

    INIT -->|No| BLACK(["Plugin may be blacklisted"])
    INIT -->|Yes| REG["Register plugin elements"]

    REG --> CACHE[(GStreamer registry)]
    CACHE --> READY(["Plugin available"])

    classDef command fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef error fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START command;
    class SEARCH,LOAD,REG process;
    class FOUND,INIT decision;
    class MISSING,BLACK error;
    class CACHE registry;
    class READY success;
```

A plugin file existing on disk does **not** guarantee that GStreamer loaded it successfully.

Always verify discovery.

---

# 33. Inspect the complete plugin

Run:

```bash
gst-inspect-1.0 --plugin klvplugin
```

This shows:

```text
plugin metadata
shared-library filename
registered elements
```

Expected elements:

```text
klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
```

---

# 34. Check individual elements

```bash
gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
```

`gst-inspect-1.0 --exists` returns exit status:

```text
0
```

when the requested element or plugin is available.

Example:

```bash
gst-inspect-1.0 --exists klvmetaenc \
  && echo "klvmetaenc is available"
```

---

# 35. Check an uninstalled build explicitly

Without entering `meson devenv`:

```bash
GST_PLUGIN_PATH="$PWD/build/src" \
KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini" \
gst-inspect-1.0 --plugin klvplugin
```

Or:

```bash
meson devenv -C build \
  gst-inspect-1.0 --plugin klvplugin
```

---

# 36. Plugin blacklist

GStreamer can blacklist a plugin that previously failed to load.

List blacklisted plugins:

```bash
gst-inspect-1.0 -b
```

Search specifically for this project:

```bash
gst-inspect-1.0 -b \
  | grep -Ei 'gstklvplugin|klvplugin|gstklv'
```

Typical causes include:

```text
missing runtime dependency
plugin initialization failure
GStreamer ABI mismatch
stale registry cache
broken development build
```

---

# 37. Clear stale registry entries

The normal GStreamer user registry is stored under:

```bash
echo "${XDG_CACHE_HOME:-$HOME/.cache}/gstreamer-1.0"
```

Remove cached registries:

```bash
rm -f \
  "${XDG_CACHE_HOME:-$HOME/.cache}/gstreamer-1.0"/registry.*.bin
```

Then:

```bash
gst-inspect-1.0 --plugin klvplugin
```

GStreamer will rebuild its registry.

---

# 38. Use a clean temporary registry

During development, it can be preferable not to touch the normal user registry.

Use:

```bash
GST_REGISTRY=/tmp/gst-registry-clean.bin \
GST_PLUGIN_PATH="$PWD/build/src" \
KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini" \
gst-inspect-1.0 --plugin klvplugin
```

If the plugin works with the temporary registry but not with the default registry, stale cached state is a likely cause.

---

# 39. Diagnose plugin-loading failures

Enable detailed loader diagnostics:

```bash
GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin
```

Inspect shared-library dependencies:

```bash
ldd build/src/gstklvplugin.so
```

Look for:

```text
not found
```

A useful troubleshooting flow is:

```mermaid
flowchart TD
    START(["Plugin not visible"]) --> BLACK["Check gst-inspect blacklist"]
    BLACK --> ISBLACK{"Blacklisted?"}

    ISBLACK -->|Yes| CLEAN["Use a clean registry"]
    ISBLACK -->|No| PATH["Check GST_PLUGIN_PATH"]

    CLEAN --> DEBUG["Enable GST_PLUGIN_LOADING debug"]
    PATH --> DEBUG

    DEBUG --> DEPS["Inspect dependencies with ldd"]
    DEPS --> FOUND{"Missing dependency or load error found?"}

    FOUND -->|Yes| FIX["Fix actual loading problem"]
    FOUND -->|No| CONFIG["Check build and GStreamer ABI"]

    FIX --> RETRY(["Run gst-inspect again"])
    CONFIG --> RETRY

    classDef start fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef fix fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START start;
    class BLACK,CLEAN,PATH,DEBUG,DEPS,CONFIG process;
    class ISBLACK,FOUND decision;
    class FIX fix;
    class RETRY success;
```

Deleting the registry repeatedly will not solve an actual unresolved shared-library or initialization problem.

---

# 40. Verify the metadata registry

A plugin can load successfully while its metadata registry is incorrectly configured.

For a source build:

```bash
echo "$KLV_TAGS_INI"
```

It should point to:

```text
<repository>/data/stanag4609_tags.ini
```

The current registry represents:

```text
MISB ST 0601.8
Tags 1–95
```

---

# 41. Verify the ST 0601 round trip

For a source build:

```bash
export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
```

Run:

```bash
python3 examples/test_95_tags.py
```

The functional path is:

```mermaid
flowchart LR
    JSON[/"ST 0601 JSON"/] --> ENC["klvmetaenc"]
    ENC --> KLV[("ST 0601 KLV")]
    KLV --> DEC["klvmetadec"]
    DEC --> OUT[/"Decoded JSON"/]

    classDef data fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef binary fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class JSON data;
    class ENC,DEC plugin;
    class KLV binary;
    class OUT output;
```

This validates more than simple plugin discovery.

It exercises:

```text
JSON parsing
ST 0601 registry lookup
KLV encoding
KLV decoding
numeric mappings
binary fields
JSON output
```

---

# 42. Minimum post-install verification

At minimum:

```bash
gst-inspect-1.0 --plugin klvplugin
```

Then:

```bash
gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite
```

For source builds:

```bash
meson test -C build --print-errorlogs
```

and:

```bash
python3 examples/test_95_tags.py
```

A healthy installation should satisfy:

| Check | Expected |
|---|:---:|
| Plugin discovered | ✅ |
| `klvmetaenc` available | ✅ |
| `klvmetadec` available | ✅ |
| `klvframeinject` available | ✅ |
| `tspmtrewrite` available | ✅ |
| ST 0601 registry available | ✅ |
| Meson tests passing | ✅ |
| JSON ↔ KLV round trip working | ✅ |

---

# 43. Recommended developer loop

The day-to-day development workflow is:

```bash
git checkout devel

meson setup build
meson compile -C build
meson test -C build --print-errorlogs

meson devenv -C build
```

After source changes:

```bash
meson compile -C build
meson test -C build --print-errorlogs
```

Before submitting significant changes:

```bash
./scripts/check_all.sh
```

```mermaid
flowchart LR
    CODE[(Edit source)] --> BUILD["Compile"]
    BUILD --> TEST{{"Run tests"}}

    TEST -->|Pass| DEV(["Run in meson devenv"])
    TEST -->|Fail| CODE

    DEV --> CHECK{{"./scripts/check_all.sh"}}
    CHECK -->|Pass| READY(["Ready for review"])
    CHECK -->|Fail| CODE

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class CODE source;
    class BUILD build;
    class TEST,CHECK test;
    class DEV runtime;
    class READY success;
```

---

# 44. Recommended deployment workflow

For a reproducible target deployment:

```mermaid
flowchart LR
    TAG[(Release tag)] --> BUILD["Build or obtain package"]
    BUILD --> VALID{{"Validate"}}
    VALID --> INSTALL["Install on target"]
    INSTALL --> INSPECT{{"gst-inspect"}}
    INSPECT --> SMOKE["Application smoke test"]
    SMOKE --> READY(["Deployment ready"])

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef install fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class TAG source;
    class BUILD build;
    class VALID,INSPECT test;
    class INSTALL,SMOKE install;
    class READY success;
```

Prefer:

```text
published release tag
```

over:

```text
arbitrary development commit
```

for production deployments.

---

# 45. Installation checklist

Before considering installation complete:

- [ ] GStreamer 1.20 or newer is available.
- [ ] Meson and Ninja are available for source builds.
- [ ] `gstklvplugin.so` builds successfully.
- [ ] `stanag4609_tags.ini` is available.
- [ ] `gst-inspect-1.0 --plugin klvplugin` succeeds.
- [ ] `klvmetaenc` is visible.
- [ ] `klvmetadec` is visible.
- [ ] `klvframeinject` is visible.
- [ ] `tspmtrewrite` is visible.
- [ ] The plugin is not blacklisted.
- [ ] Meson tests pass.
- [ ] `examples/test_95_tags.py` succeeds.
- [ ] Deployment-specific smoke tests pass.

---

# 46. Installation architecture summary

```mermaid
flowchart TD
    SRC[(Source or release)] --> METHOD{"Installation method"}

    METHOD -->|Development| DEV["Meson build"]
    METHOD -->|Source install| MESON["Meson install"]
    METHOD -->|Package| DEB[/Debian package/]

    DEV --> ENV(["Development environment"])
    MESON --> SYSTEM(["System GStreamer"])
    DEB --> SYSTEM

    ENV --> PLUGIN["gstklvplugin.so"]
    SYSTEM --> PLUGIN

    REG[(stanag4609_tags.ini)] --> PLUGIN

    PLUGIN --> VERIFY{{"gst-inspect"}}
    VERIFY --> FUNC{{"ST 0601 round trip"}}
    FUNC --> READY(["Ready to use"])

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef package fill:#6D4C41,stroke:#BCAAA4,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC source;
    class METHOD decision;
    class DEV,MESON build;
    class DEB package;
    class ENV,SYSTEM,PLUGIN runtime;
    class REG registry;
    class VERIFY,FUNC test;
    class READY success;
```

---

# 47. Next steps

Once installation has been verified:

➡️ **[[Quick Start]]**

Run the first working JSON → KLV → JSON workflow.

➡️ **[[Pipeline Architecture]]**

Understand how all four plugin elements fit together.

➡️ **[[klvmetaenc]]**

Encode application JSON into ST 0601 KLV.

➡️ **[[klvmetadec]]**

Decode ST 0601 KLV into application JSON.

➡️ **[[klvframeinject]]**

Generate KLV synchronized with encoded video Access Units.

➡️ **[[tspmtrewrite]]**

Understand MPEG-TS KLV signalling.

➡️ **[[SRT Streaming]]**

Build a complete live SRT workflow.

➡️ **[[UDP Streaming]]**

Build a complete UDP workflow.

➡️ **[[MPEG-TS Recording]]**

Record and replay video + KLV transport streams.

➡️ **[[Troubleshooting]]**

Diagnose plugin discovery, pipeline, metadata and transport problems.