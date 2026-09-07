# Docker

## Strategies

| Strategy | Best for |
|---|---|
| bind-mounted development container | edit/test source |
| multi-stage installed runtime | ship plugin + app |
| runtime from `.deb` | versioned release deployment |
| headless CI | automated validation |

```mermaid
flowchart LR
    REPO[(Repository)] --> DEV["Development container"]
    REPO --> BUILD["Meson build stage"]
    BUILD --> TEST{{"Tests"}}
    TEST --> STAGE[/"Installed staging root"/]
    STAGE --> RUNTIME["Runtime image"]
    STAGE --> DEB[/"Debian package"/]
    DEB --> PKGRUN["Runtime image from package"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class REPO source;
    class DEV,BUILD build;
    class TEST validation;
    class STAGE,DEB artifact;
    class RUNTIME,PKGRUN runtime;
```

## Rules

- keep plugin and registry together;
- prefer installed `/usr` layout in runtime images;
- use build-tree env only for development;
- use disposable `GST_REGISTRY`;
- prefer `--headless` in CI/servers;
- publish SRT ports as UDP at the Docker boundary.

Typical development environment:

```bash
export GST_PLUGIN_PATH=/work/gstklvplugin/build/src
export KLV_TAGS_INI=/work/gstklvplugin/data/stanag4609_tags.ini
export GST_REGISTRY=/tmp/gst-registry-gstklvplugin.bin
```

Full guide: https://github.com/mkassimi98/gstklvplugin/tree/main/doc/docker.md



## Container dependency model

A runtime image needs more than the plugin `.so`. It needs:

- the correct GStreamer runtime libraries;
- the plugin families used by the pipeline;
- the ST 0601 registry;
- optional Python GI/C++ runtime dependencies for the application;
- network/display support appropriate to the deployment.

## Multi-stage build rationale

Compile/test in a tool-rich stage, then copy/install only runtime artifacts into the final image. This reduces image size and avoids shipping compilers/build headers.

## GStreamer registry in containers

A container image or mounted plugin can change between runs. Using a dedicated `GST_REGISTRY` path prevents surprises from a cached plugin scan created under a different image state.

## Network modes

### SRT

SRT runs over UDP. Docker `-p` must publish the UDP port.

### UDP

The same rule applies to direct `udpsink`/`udpsrc`.

### Host networking

On Linux, host networking can simplify local low-latency debugging, but it reduces network isolation. Use explicit bridge networking for reproducible multi-container deployments.

## Headless video

A server image usually has no X11/Wayland display. Prefer the repository headless options or `fakesink` during automated validation.

## Hardware acceleration

Jetson/VAAPI/NVENC/V4L2 integrations add device mounts, driver/runtime compatibility and platform-specific GStreamer elements. Those are outside the core plugin contract; keep the metadata pipeline independent from the selected video codec implementation.

## Minimal runtime contents

A runtime image needs more than `gstklvplugin.so`. Include:

```text
GStreamer core/runtime
required GStreamer plugin packs for the chosen pipeline
gstklvplugin.so
stanag4609_tags.ini
application / examples actually used
```

An encoder/decoder/SRT element missing from the image is a different failure from the custom plugin being missing.

## Multi-stage image pattern

Keep compilers/Meson/headers in the build stage and copy an installed staging tree into the runtime stage. This reduces image size and makes it harder for the runtime container to accidentally depend on source-tree relative paths.

## Health checks

A useful image-level smoke test is:

```bash
gst-inspect-1.0 --plugin klvplugin
```

A stronger functional test runs a short headless TS/UDP loopback or `test_95_tags.py` during CI image validation.

## Device/GPU note

Hardware video acceleration (Jetson, V4L2, VA-API, NVIDIA, etc.) introduces device nodes, driver libraries and platform-specific GStreamer plugins. Keep that integration outside the portable gstklvplugin layer; validate the metadata path first with software/test sources where possible.

## Reproducible image advice

Pin the project release/tag and record the base-image/GStreamer version. `latest`-style dependencies make later TS/decoder behaviour much harder to reproduce.

## References

- [doc/docker.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/docker.md)
- [Docker Engine documentation](https://docs.docker.com/engine/)
- [Docker networking](https://docs.docker.com/engine/network/)
- [GStreamer documentation](https://gstreamer.freedesktop.org/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
