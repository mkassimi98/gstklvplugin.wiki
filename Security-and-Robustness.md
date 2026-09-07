# Security and Robustness

`gstklvplugin` parses network-transportable binary metadata. Robust bounds checking and clear trust boundaries are therefore important even though the project is primarily a media/metadata plugin rather than a security product.

> [!IMPORTANT]
> ST 0601 Tag 1 BCC-16 is **error detection**, not cryptographic authentication, anti-replay protection or confidentiality.

## Trust model

```mermaid
flowchart LR
    NET[("Network / file input")] --> TS["MPEG-TS parser"]
    TS --> KLV["KLV parser"]
    KLV --> JSON[/"Decoded JSON"/]
    JSON --> APP["Application policy"]

    classDef untrusted fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef parse fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef policy fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    class NET untrusted;
    class TS,KLV parse;
    class JSON data;
    class APP policy;
```

Treat remote TS/KLV as untrusted input unless the surrounding system provides a stronger authenticated trust channel.

## Parser robustness

Important defensive properties include:

- BER length bounds checks before advancing pointers;
- complete UL validation before interpreting ST 0601 semantics;
- encoded value length checks;
- PMT section length checks;
- PSI CRC validation/reconstruction where applicable;
- avoiding assumptions that network packets arrive whole/in order.

## Checksum limitations

BCC-16 can detect many accidental byte corruptions but cannot prevent an attacker from modifying metadata and recomputing the checksum.

If authenticity matters, use security controls in the surrounding system/transport architecture and define application acceptance policy explicitly.

## Data validation above KLV

A byte-valid KLV packet can still contain implausible or stale metadata. Applications may need additional checks such as:

- timestamp freshness;
- allowed geographic bounds;
- physically plausible velocities/attitudes;
- required tag presence;
- source identity;
- replay detection.

Those are application/system concerns, not provided by BCC-16.

## Dependency and plugin-loading hygiene

Deploy from versioned release artifacts, verify package hashes and avoid writable untrusted directories in `GST_PLUGIN_PATH`. GStreamer loads native shared libraries as plugins; plugin-path control is therefore a code-loading trust boundary.

## Reporting vulnerabilities

Follow the repository's private vulnerability-reporting process in `SECURITY.md` rather than opening a public issue for an undisclosed vulnerability.

## Native plugin loading is a security boundary

GStreamer plugins are native shared libraries loaded into the application process. Do not add directories writable by untrusted users to `GST_PLUGIN_PATH`, and do not use an untrusted build artifact simply because `gst-inspect` recognises its factory names.

For packaged deployments, prefer versioned package artifacts and verify integrity before installation.

## Network exposure

SRT or UDP receiver pipelines can accept data from remote systems. Even where SRT transport encryption/authentication features are configured, the application should still treat malformed KLV/MPEG-TS as hostile input and preserve parser bounds checks.

## Resource-exhaustion considerations

Length-prefixed formats require sensible allocation limits. ST 336 BER can represent large values; an application-specific implementation should not allow an untrusted declared length to cause uncontrolled allocation or CPU use. The current project has practical implementation limits in several paths and should keep those explicit rather than allocating arbitrary attacker-controlled sizes.

## Logging and sensitive metadata

KLV can contain mission IDs, platform identifiers, locations and other operational metadata. Debugging modes that print full decoded JSON may expose sensitive operational information to logs. Production logging policy should therefore be deliberate.

## Fuzzing opportunities

High-value fuzz targets include:

- BER length decoder;
- Local Set parser;
- JSON raw-value parser;
- tag registry parser;
- PAT/PMT PSI parser;
- `tspmtrewrite` section rebuilding.

Include truncation, oversized lengths, invalid UTF-8, malformed base64/hex and repeated/unknown tags.

## Responsible disclosure

Do not publish exploit details for an unpatched parser issue in a public GitHub issue. Follow the repository's `SECURITY.md` reporting process.

## References

- [SECURITY.md](https://github.com/mkassimi98/gstklvplugin/blob/main/SECURITY.md)
- [SMPTE ST 336:2017 PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [GStreamer plugin development](https://gstreamer.freedesktop.org/documentation/plugin-development/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
