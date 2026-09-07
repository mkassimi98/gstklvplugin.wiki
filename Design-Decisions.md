# Design Decisions

| ID | Decision |
|---|---|
| D001 | flat JSON with numeric string keys |
| D002 | INI tag registry |
| D003 | nested/referenced Local Sets as opaque bytes |
| D004 | dual-output per-frame `klvframeinject` |
| D005 | BER short/long KLV lengths |
| D006 | in-pipeline PMT rewrite with current `0x06 + KLVA` path |
| D007 | INI-driven numeric scaling |
| D008 | fallback Tags 2/5/13/14/15 |
| D009 | deterministic injector ordering, checksum last |
| D010 | split KLV/TS/plugin modules |
| D011 | C11/GNU11 plugin implementation |
| D012 | PMT rewrite limited to single-packet sections |
| D013 | raw bytes through `hex:` / `base64:` |
| D014 | `GOnce` for expensive one-time initialization |

## Principles

Design decisions are documented as trade-offs, not used to excuse unintended non-conformant behaviour. Known v1.0.2 limitations remain listed under [[Standards-and-Compliance|Standards and Compliance]].

## Source

[Project design decision log](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/design_decisions.md)



## How to read the decision log

A design decision records **intentional architecture** and its trade-offs. It should not be used to reclassify a discovered defect as an intentional feature.

For example:

- choosing `0x06 + KLVA` for raw-KLV GStreamer interoperability is a documented design decision;
- the v1.0.2 `klvframeinject` checksum coverage difference is a known implementation limitation.

## Decision themes

### Application API simplicity

Flat JSON makes metadata easy to inspect and integrate from Python/C/C++. The trade-off is that JSON is not a zero-copy binary API and the current `klvmetaenc` parser has a finite per-buffer tag capacity.

### Registry-driven semantics

Centralising types/ranges in an INI file makes corrections easy and keeps elements consistent. The corresponding risk is configuration correctness: a wrong range in the registry can create valid-looking but semantically wrong wire values.

### Scope control through opaque values

Nested standards are deliberately not pulled into the core plugin. This reduces scope and coupling, while still allowing applications to transport valid byte payloads created by specialised libraries.

### GStreamer-native frame association

The dual-output injector uses buffer timestamps instead of inventing another synchronisation side channel.

### Interoperability over superficial signalling

The TS path documents the actual GStreamer payload contract rather than setting a standards-looking stream type that the receiver cannot correctly parse.

## Decision review triggers

Revisit a design decision when:

- the declared MISB baseline changes;
- upstream GStreamer gains a native carriage mode that changes the interoperability trade-off;
- multi-PMT/multi-KLV-service systems become a requirement;
- zero-copy/binary APIs become performance-critical;
- security review identifies an unsafe parser assumption.

## Decision quality criteria

A new design decision should answer four questions:

1. **Problem:** what interoperability or maintainability problem exists?
2. **Decision:** what behaviour is selected?
3. **Alternatives:** what plausible options were rejected?
4. **Consequences:** what new limitations or obligations result?

This is especially important for standards-sensitive changes, where a convenient implementation shortcut can accidentally become a public compatibility promise.

## Decisions that deserve explicit revision entries

Examples include:

- changing ST 0601 revision baseline;
- changing PMT stream type or descriptor model;
- adding semantic parsing for nested Local Sets;
- changing the JSON contract;
- changing timestamp association strategy;
- removing the INI registry;
- supporting multiple metadata services/programs.

Each should update tests, Wiki, CHANGELOG and the decision log together.

## Standards-first review rule

When implementation convenience and standard text conflict, document the conflict explicitly. Do not silently relabel an implementation-specific workaround as normative standard behaviour.

## References

- [Project Design Decision Log](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/design_decisions.md)
- [doc/standards.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/standards.md)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
