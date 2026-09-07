# Known Issues and Limitations

This page centralises limitations observed in the **v1.0.2 / current `main` baseline**. It exists so users do not have to infer caveats from source code.

> [!NOTE]
> A limitation listed here is not necessarily a blocker for normal demos/examples. It means the behaviour should be understood before claiming strict standards conformance or deploying in a production interoperability environment.

## Standards / KLV

### `klvframeinject` checksum coverage

The current injector calculates BCC before constructing the complete outer KLV wrapper, so the covered byte range does not match the complete ST 0601.8 checksum range.

**Mitigation:** use `klvmetaenc` for a strict standalone encoder path, or fix the injector checksum construction before strict deployment.

### `klvmetadec` checksum policy

The decoder detects mismatch and logs a warning but does not discard the Local Set.

**Mitigation:** add strict rejection policy in the application/plugin if required.

### `klvframeinject use-system-time`

The property/fallback uses Unix seconds. Tag 2 is defined in microseconds.

**Mitigation:** supply Tag 2 explicitly in `tags-json`.

### Tag 65 is not universally auto-inserted

Strict packet policy remains the application's responsibility on producer paths.

### `klvmetaenc` JSON capacity

The current parser uses a fixed array of 64 parsed JSON tags per buffer.

**Mitigation:** use `klvframeinject` for the full Tags 1–95 per-frame example, or expand/refactor the encoder parser.

## Metadata scope

### Opaque nested/referenced payloads

Tags 48, 66, 73, 74, 81, 94 and 95 are transported as bytes. The plugin does not validate the inner schemas.

### Multi-byte Local Set tag IDs

Not implemented; the current ST 0601.8 1–95 baseline does not need them.

## MPEG-TS

### PMT rewrite size

Only PMT sections fitting the current single-TS-packet implementation are rewritten.

### KLV service count

The normal architecture targets one KLV PID per PMT/program.

### Literal `0x15` metadata AU carriage

Not implemented. The current working path is raw KLV with `0x06 + KLVA + metadata_descriptor`.

## How to interpret this page

These items fall into three categories:

| Category | Meaning |
|---|---|
| strict-conformance gap | current behaviour differs from a normative requirement |
| implementation limit | design/code supports a bounded subset of a broader format |
| scope boundary | capability is intentionally outside the project |

They should not all be treated as the same severity.

## Recommended priority for future fixes

### High priority for strict ST 0601 sender claims

1. fix `klvframeinject` checksum coverage;
2. make the system-time fallback produce Tag 2 microseconds or clearly remove it from standards-facing usage;
3. decide/enforce Tag 65 and mandatory ordering policy consistently.

### High priority for strict receiver claims

1. provide a strict checksum rejection mode/policy;
2. decide how mandatory-tag violations are surfaced to applications.

### Scalability / future-revision work

- remove the `klvmetaenc` 64-tag fixed capacity;
- implement multi-byte BER-OID tag identifiers if/when a targeted metadata standard needs them;
- extend PMT rewriting beyond the current one-packet/single-KLV-service common case.

## Regression rule

When one of these issues is fixed, remove it from the Wiki only after adding a test that would fail with the old behaviour. That prevents documentation from getting ahead of the implementation.

## References

- [src/plugins/klvframeinject.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvframeinject.c)
- [src/plugins/klvdecode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvdecode.c)
- [src/plugins/klvencode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvencode.c)
- [[Standards-and-Compliance|Standards and Compliance]]

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
