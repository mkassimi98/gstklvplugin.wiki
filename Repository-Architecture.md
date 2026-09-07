# Repository Architecture

```mermaid
flowchart TD
    ROOT[(gstklvplugin)]
    ROOT --> SRC["src"]
    ROOT --> INC["include/gstklv"]
    ROOT --> DATA[(data)]
    ROOT --> TEST["tests"]
    ROOT --> EX["examples"]
    ROOT --> DOC["doc"]
    ROOT --> TOOLS["tools"]
    ROOT --> SCRIPTS["scripts"]
    ROOT --> PKG["packaging/deb"]
    SRC --> PLUGINS["plugins"]
    SRC --> KLV["klv helpers"]
    SRC --> TS["TS helpers"]
    DATA --> REG["stanag4609_tags.ini"]

    classDef root fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef code fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;

    class ROOT root;
    class SRC,INC,PLUGINS,KLV,TS code;
    class DATA,REG data;
    class TEST test;
    class EX,DOC,TOOLS,SCRIPTS,PKG infra;
```

## Key files

- `src/plugins/plugin.c` — registration
- `src/plugins/klvencode.c` — `klvmetaenc`
- `src/plugins/klvdecode.c` — `klvmetadec`
- `src/plugins/klvframeinject.c` — per-AU injector
- `src/plugins/tspmtrewrite.c` — PMT rewriter
- `data/stanag4609_tags.ini` — runtime metadata registry
- `tests/check` — gst-check suites
- `tests/smoke` — integration smoke tests
- `tools/verify_ts_klv.py` — PMT/KLV inspection



## Dependency direction

A useful mental model is:

```mermaid
flowchart TD
    PUBLIC["include/gstklv/*.h"] --> PLUG["src/plugins"]
    INTERNAL["include/gstklv/internal/*.h"] --> HELP["src/klv + src/ts"]
    HELP --> PLUG
    REG[(data/stanag4609_tags.ini)] --> PLUG
    PLUG --> SO[("gstklvplugin.so")]
    SO --> EX["examples / applications"]
    HELP --> TEST["helper tests"]
    PLUG --> TEST

    classDef api fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef impl fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;

    class PUBLIC,INTERNAL api;
    class PLUG,HELP impl;
    class REG data;
    class SO,EX output;
    class TEST test;
```

## Internal KLV modules

| Module | Responsibility |
|---|---|
| `klv_ber` | BER Length helpers |
| `klv_checksum` | BCC-16 |
| `klv_json` | flat JSON parsing/formatting helpers |
| `klv_scaling` | physical ↔ integer mapping |
| `klv_tag_defs` | INI loading / tag metadata |
| `klv_ul` | Universal Label constants/helpers |

## Internal TS modules

| Module | Responsibility |
|---|---|
| `ts_psi` | PAT/PMT/section parsing/building |
| `ts_crc32` | MPEG PSI CRC-32 |

## Why the split matters

Keeping binary helpers independent from GStreamer element classes makes it possible to test encoding/transport primitives without constructing a full pipeline. It also reduces duplicated rules between encoder, decoder and injector.

## Dependency direction

A healthy dependency direction is:

```mermaid
flowchart TD
    PLUG["GStreamer elements"] --> KLV["KLV helpers"]
    PLUG --> TS["TS/PSI helpers"]
    KLV --> REG[("tag registry")]
    TEST["tests"] --> PLUG
    TEST --> KLV
    TEST --> TS
    EX["examples"] --> PLUG

    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    class PLUG,KLV,TS plugin;
    class REG data;
    class TEST validation;
    class EX source;
```

Binary helpers should not depend on high-level application examples. This keeps BER/checksum/PSI code independently testable.

## Registry ownership

`stanag4609_tags.ini` is code-adjacent data: changes can alter wire bytes and decoded values. Review it with the same care as C source, update regression tests and document standard references for any correction.

## Documentation ownership

The repository `doc/` tree is source-controlled engineering documentation; the GitHub Wiki is the public navigational/integration layer. Behaviour changes should update both where relevant, while function-level details remain better suited to Doxygen/source comments.

## Tooling ownership

`tools/` should contain inspection/conversion utilities, not hidden runtime requirements of the plugin. A production GStreamer application should not need a Python verifier in order for the plugin to function.

## References

- [doc/code_reference.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/code_reference.md)
- [Source tree](https://github.com/mkassimi98/gstklvplugin/tree/main/src/)
- [Header tree](https://github.com/mkassimi98/gstklvplugin/tree/main/include/gstklv/)
- [Tests](https://github.com/mkassimi98/gstklvplugin/tree/main/tests/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
