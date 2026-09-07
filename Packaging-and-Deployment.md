# Packaging and Deployment

## Debian package

```bash
./packaging/deb/build_deb.sh --run-checks
```

Output naming:

```text
packaging/out/gstklvplugin_<version>_<architecture>.deb
```

v1.0.2 amd64 example:

```text
gstklvplugin_1.0.2_amd64.deb
```

Install:

```bash
sudo apt install ./packaging/out/gstklvplugin_1.0.2_amd64.deb
```

## Package contents

- `gstklvplugin.so`
- `stanag4609_tags.ini`
- basic installed docs

The helper detects Debian architecture and derives shared-library dependencies with `dpkg-shlibdeps`.

## Production guidance

Prefer tagged releases / versioned packages over build-tree `GST_PLUGIN_PATH` deployments.

## Related

- [[Installation]]
- [[Docker]]
- [[Releases-and-Compatibility|Releases and Compatibility]]



## Packaging goals

The Debian package should install the same runtime contract as `meson install`:

```text
GStreamer shared object
+
ST 0601 registry
+
runtime package dependencies
```

A package that installs only the `.so` but omits the registry is incomplete for normal standards-aware operation.

## Dependency generation

The packaging helper uses Debian tooling to derive architecture and runtime shared-library dependencies rather than hard-coding a single machine layout. This is important for x86-64 and Raspberry Pi/ARM multiarch systems.

## Staged install as the packaging boundary

A reliable packaging workflow is:

```mermaid
flowchart LR
    BUILD["Build"] --> TEST{"Validate"}
    TEST --> STAGE[/"DESTDIR install"/]
    STAGE --> INSPECT{"Inspect file layout"}
    INSPECT --> DEPS["Generate dependencies"]
    DEPS --> DEB[/"Build .deb"/]
    DEB --> VERIFY{"Install + gst-inspect"}

    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef check fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    class BUILD,DEPS build;
    class TEST,INSPECT,VERIFY check;
    class STAGE,DEB artifact;
```

## Package verification

After installing on a clean target:

```bash
gst-inspect-1.0 --plugin klvplugin
test -f /usr/share/gstklvplugin/stanag4609_tags.ini
```

Adjust the prefix if the package installs somewhere other than `/usr`.


## Runtime dependency model

The `.deb` should depend on runtime libraries, not on build tools such as Meson or compilers. The package helper uses Debian shared-library dependency tooling so the resulting package follows the actual linked library set.

## Verify package contents before publishing

```bash
dpkg-deb --info packaging/out/gstklvplugin_1.0.2_amd64.deb
dpkg-deb --contents packaging/out/gstklvplugin_1.0.2_amd64.deb
```

Confirm both the plugin and registry are present.

## Verify in a clean target environment

After install:

```bash
gst-inspect-1.0 --plugin klvplugin
python3 examples/test_95_tags.py
```

For release engineering, a container/VM without the source tree is a better validation environment than the maintainer workstation because it detects accidental reliance on `GST_PLUGIN_PATH`, source-relative data paths or cached registries.

## Integrity of release artifacts

Publish a SHA-256 alongside binary packages:

```bash
sha256sum gstklvplugin_1.0.2_amd64.deb \
  > gstklvplugin_1.0.2_amd64.deb.sha256
```

The release page should identify which source tag produced the binary.

## Multiarch rule

Do not hard-code `x86_64-linux-gnu`. Query installation paths through the build system/pkg-config and let Debian architecture metadata identify `amd64`, `arm64`, `armhf`, etc.

## References

- [packaging/deb/build_deb.sh](https://github.com/mkassimi98/gstklvplugin/tree/main/packaging/deb/build_deb.sh)
- [doc/packaging.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/packaging.md)
- [scripts/install_plugin.sh](https://github.com/mkassimi98/gstklvplugin/tree/main/scripts/install_plugin.sh)
- [Debian packaging system overview](https://www.debian.org/doc/manuals/debian-handbook/debian-packaging-system.en.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
