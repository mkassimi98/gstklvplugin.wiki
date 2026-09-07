# Plugin Reference

| Element | Base | Sink | Source |
|---|---|---|---|
| `klvmetaenc` | `GstBaseTransform` | `application/json` | `meta/x-klv, parsed=true` |
| `klvmetadec` | `GstBaseTransform` | `meta/x-klv` | `application/json` |
| `klvframeinject` | `GstElement` | AU-aligned H.264/H.265 | video + KLV |
| `tspmtrewrite` | `GstBaseTransform` | MPEG-TS 188 | MPEG-TS 188 |

```mermaid
flowchart TD
    START(["Choose by input"])
    START --> JSON{"JSON"}
    START --> KLV{"KLV"}
    START --> VIDEO{"Compressed video"}
    START --> TS{"MPEG-TS"}
    JSON --> ENC["klvmetaenc"]
    KLV --> DEC["klvmetadec"]
    VIDEO --> INJ["klvframeinject"]
    TS --> PMT["tspmtrewrite"]

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    class START start;
    class JSON,KLV,VIDEO,TS decision;
    class ENC,DEC,INJ,PMT plugin;
```

Registry lookup order:
1. `KLV_TAGS_INI`
2. compiled install path
3. `data/stanag4609_tags.ini`
4. `./stanag4609_tags.ini`

Pages:
- [[klvmetaenc]]
- [[klvmetadec]]
- [[klvframeinject]]
- [[tspmtrewrite]]



## Element ownership boundaries

The four factories intentionally sit at different abstraction levels:

```mermaid
flowchart LR
    JSON[/"JSON"/] --> ENC["klvmetaenc"]
    ENC --> KLV[("KLV")]
    VIDEO[/"Encoded video"/] --> INJ["klvframeinject"]
    INJ --> VKLV[("KLV + video")]
    KLV --> DEC["klvmetadec"] --> JOUT[/"JSON"/]
    VKLV --> MUX["mpegtsmux"] --> PMT["tspmtrewrite"] --> TS[("MPEG-TS")]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class JSON,VIDEO input;
    class ENC,INJ,DEC,PMT plugin;
    class KLV,VKLV data;
    class MUX infra;
    class JOUT,TS output;
```

## Shared implementation services

Although the elements expose different GStreamer contracts, they share internal functionality:

- BER encode/decode;
- checksum calculation;
- Universal Label constants;
- numeric range conversion;
- JSON helpers;
- tag registry loader;
- TS PSI/CRC helpers for PMT rewriting.

That shared layer reduces the chance that two elements interpret the same tag differently.

## Registry dependency

The INI registry is operationally part of the runtime. If it cannot be loaded:

- hard-coded/special cases may still work;
- many registry-driven tags cannot be encoded/decoded correctly;
- names/ranges/types are incomplete.

A production deployment should treat the registry file as part of the installed application image, not as optional documentation.

## Inspection

`gst-inspect-1.0` is the authoritative way to check the built plugin's exported pad templates and properties on a target system:

```bash
gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
```

## Factory registration and shared library

All four factories are registered by the same GStreamer plugin shared object:

```text
gstklvplugin.so
```

This matters operationally: if one factory unexpectedly disappears, inspect the plugin as a whole before assuming only that element failed to build.

```bash
gst-inspect-1.0 --plugin klvplugin
```

## Data-contract summary

| Boundary | Contract |
|---|---|
| application → `klvmetaenc` | flat UTF-8 JSON buffer with numeric string keys |
| `klvmetaenc` → downstream | complete parsed KLV buffer |
| parser → `klvframeinject` | compressed H.264/H.265, byte-stream, AU-aligned |
| `klvframeinject.klv_src` | one parsed KLV buffer per incoming AU |
| `tsdemux` → `klvmetadec` | KLV elementary stream exposed as `meta/x-klv` |
| `klvmetadec` → application | UTF-8 JSON buffer |

## What belongs outside the plugin

The suite intentionally does not own:

- camera capture;
- H.264/H.265 encoding algorithms;
- GNSS/INS parsing and fusion;
- UTC clock discipline;
- SRT/UDP protocol implementation;
- complete STANAG/MISP system conformance assessment.

This boundary keeps the plugin reusable and makes standards claims easier to reason about.

## API discovery rule

Wiki examples describe the intended baseline, but `gst-inspect-1.0` on the exact target build remains the best runtime source for pad templates and property metadata. Use it whenever integrating against a binary package built by someone else.

## References

- [src/plugins/plugin.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/plugin.c)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [doc/code_reference.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/code_reference.md)
- [GStreamer plugin development guide](https://gstreamer.freedesktop.org/documentation/plugin-development/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
