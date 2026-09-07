# Releases and Compatibility

## Branch roles

| Branch | Purpose |
|---|---|
| `main` | latest stable release |
| `devel` | next-release integration |
| `feature/*` | new work |
| `fix/*` | non-urgent fixes |
| `release/X.Y.Z` | temporary release preparation |
| `hotfix/*` | urgent fixes from main |

Released versions are immutable annotated tags, not long-lived version branches.

## Releases

| Release | Main change |
|---|---|
| `v1.0.0` | initial public release |
| `v1.0.1` | corrected full ST 0601.8 UAS UL; conformance tests; AGPL-3.0-only |
| `v1.0.2` | corrected ST 0601.8 registry through Tag 95 and associated fixes |

## Release flow

```mermaid
flowchart LR
    DEVEL["devel"] --> REL["release/X.Y.Z"]
    REL --> CHECK{{"validate + package"}}
    CHECK --> MAIN["main"]
    MAIN --> TAG[(Annotated tag)]
    TAG --> GH(["GitHub Release"])
    MAIN --> BACK["merge back to devel"]

    classDef branch fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef build fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class DEVEL,MAIN,BACK branch;
    class REL build;
    class CHECK validation;
    class TAG artifact;
    class GH success;
```

## v1.0.2 compatibility note

Current tools/readers can tolerate some legacy `0x15` captures, but new streams should use the current documented `0x06 + KLVA` behaviour.

- Release: https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2
- Workflow: https://github.com/mkassimi98/gstklvplugin/tree/main/doc/releasing.md



## Release invariants

A release is more than a Git tag. Before publishing, keep these aligned:

- Meson project version;
- CMake project version;
- plugin embedded `PACKAGE_VERSION`;
- CHANGELOG;
- package filename/version;
- example/documentation filenames;
- release notes;
- current Wiki baseline.

## Current audit finding: embedded version define

The current `main` branch has:

```text
meson.build                  -> 1.0.2
CMakeLists.txt               -> 1.0.2
src/plugins/plugin.c fallback-> 1.0.2
src/meson.build -D define    -> 1.0.1
```

Because the Meson compile command explicitly defines `PACKAGE_VERSION`, that stale define can affect plugin metadata reported by `gst-inspect`.

This should be corrected in source. It is also recorded in the package's `MAINTAINER-NOTES.md`.

## Compatibility categories

| Change | Compatibility impact |
|---|---|
| registry correction | semantic/wire meaning may change for affected tags |
| new tag IDs inside same declared standard | verify receiver support |
| PMT signalling change | demux interoperability |
| pad/caps/property change | GStreamer API compatibility |
| file/example rename | user tooling/docs compatibility |
| license change | distribution/legal compatibility |

## Release verification checklist

```bash
./scripts/check_all.sh
./packaging/deb/build_deb.sh --run-checks
gst-inspect-1.0 --plugin klvplugin
```

Then run one Python and one C++ end-to-end path if CMake is available.

## Versioning policy

The project follows semantic-version-style release numbering. A release should represent one immutable source state with matching:

```text
project version
plugin-reported version
CHANGELOG section
Git tag
Debian package filename
GitHub Release
Wiki baseline
```

Version drift between those sources is a release-engineering defect even if runtime code still functions.

## Compatibility dimensions

When evaluating whether two releases are compatible, separate:

- JSON application contract;
- ST 0601 registry/wire mapping;
- KLV packet construction;
- GStreamer caps;
- MPEG-TS PMT signalling;
- example CLI options;
- package/install layout.

A patch release can correct a standards registry mapping and therefore intentionally change encoded bytes while leaving the C/GStreamer element APIs unchanged.

## Release evidence checklist

Before publishing:

- run `check_all.sh`;
- build package;
- verify package install in clean environment;
- capture/verify representative TS;
- update CHANGELOG;
- update all version sources;
- create annotated tag;
- attach `.deb` and SHA-256;
- merge stable changes back into `devel`.

## Historical capture compatibility

Readers/verifiers intentionally tolerate legacy `0x15` captures where possible. That compatibility should not be confused with the current sender recommendation, which remains `0x06 + KLVA` for the v1.0.2 GStreamer path.

## References

- [v1.0.2 release](https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2)
- [CHANGELOG.md](https://github.com/mkassimi98/gstklvplugin/blob/main/CHANGELOG.md)
- [doc/releasing.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/releasing.md)
- [meson.build](https://github.com/mkassimi98/gstklvplugin/blob/main/meson.build)
- [CMakeLists.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/CMakeLists.txt)
- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
