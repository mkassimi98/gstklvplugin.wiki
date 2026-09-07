# Contributing and Development Workflow

This page summarises the **current repository workflow** for contributors. Where older repository prose disagrees with the current build/test baseline, prefer the current Meson configuration, test documentation and release guide.

## Branch model

```mermaid
flowchart LR
    DEVEL["devel"] --> TOPIC["feature/* or fix/*"]
    TOPIC --> PR["PR to devel"]
    PR --> DEVEL
    DEVEL --> REL["release/X.Y.Z"]
    REL --> MAIN["PR to main"]
    MAIN --> TAG[("vX.Y.Z")]
    MAIN --> BACK["merge back to devel"]

    classDef branch fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef work fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef release fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef artifact fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    class DEVEL,MAIN,BACK branch;
    class TOPIC,PR work;
    class REL release;
    class TAG artifact;
```

`main` is stable/latest release; `devel` is next-release integration. Release tags are immutable; versions are not maintained as long-lived branches.

## Before coding

```bash
git switch devel
git pull --ff-only origin devel
git switch -c feature/short-description
```

Build/test with Meson:

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
```

## Code style

The plugin implementation is C11/GNU11 and follows GStreamer/GLib conventions. Keep changes focused, use GStreamer logging macros in element code, and add/update Doxygen comments for public functions/interfaces.

Formatting:

```bash
./scripts/run_clang_tools.sh --format-check
```

## Documentation responsibility

Behaviour changes should update the matching documentation source:

| Change | Also review |
|---|---|
| tag definition / mapping | INI registry, tag reference, tests, standards docs |
| KLV encoding rules | standards/checksum pages and golden vectors |
| new element/property/caps | Plugin Reference + integration guide |
| PMT signalling | signalling/compliance docs + TS tests |
| example CLI/path | Examples and Tools + Quick Start |
| release/version | CHANGELOG, package examples, Wiki baseline |

## Pull-request checklist

- focused change;
- tests added/updated;
- `./scripts/check_all.sh` passes;
- CHANGELOG `[Unreleased]` updated where applicable;
- docs updated;
- known limitation stated explicitly if not fully resolved.

## Licensing

Contributions are made under the repository's GNU AGPL-3.0-only project license terms. Review `LICENSE` and `CONTRIBUTING.md` before contributing.

## Standards-sensitive contribution workflow

For a change that affects wire bytes, reviewers should ask for more than "the round trip still passes". Include:

1. normative document section/table used;
2. exact registry/code change;
3. expected byte-level effect;
4. golden or regression vector;
5. compatibility impact on old captures;
6. Wiki/CHANGELOG update.

This makes standards corrections auditable later.

## Registry changes

Treat `data/stanag4609_tags.ini` like source code. A one-line range/type edit can change encoded bytes for every application using that tag. Registry PRs should therefore cite the standard and update `doc/klv_tags.md`/Wiki references and tests.

## Pull-request scope

Prefer one logical change per PR. Separating a registry correction from unrelated refactoring makes it much easier to compare wire output and review the normative reasoning.

## Review evidence

Useful PR evidence includes:

```bash
./scripts/check_all.sh
python3 examples/test_95_tags.py
python3 tools/verify_ts_klv.py <capture.ts> --list-all
```

Attach short verifier output or a reproducible command rather than screenshots alone when byte-level behaviour changes.

## Documentation drift

The repository has evolved quickly across v1.0.0–v1.0.2. When changing command names, tag counts, build paths or versions, search the whole repository for stale examples:

```bash
rg '1\.0\.[0-9]|93tags|93-tag|test_93' .
```

That is cheaper than discovering contradictory docs after a release.

## References

- [CONTRIBUTING.md](https://github.com/mkassimi98/gstklvplugin/blob/main/CONTRIBUTING.md)
- [Release workflow](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/releasing.md)
- [Tests](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/tests.md)
- [Code reference](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/code_reference.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
