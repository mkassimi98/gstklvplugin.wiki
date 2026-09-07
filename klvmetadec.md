# klvmetadec

Standalone **KLV → JSON** transform.

## Caps

```text
sink: meta/x-klv
src:  application/json
```

## Behaviour

- validate complete UAS Local Set UL;
- parse BER and Local Set items;
- apply registry-driven inverse numeric mapping;
- text → JSON strings;
- bytes → `base64:`;
- verify Tag 1 and omit it from JSON;
- preserve relevant PTS/DTS.

## Checksum policy

v1.0.2 detects checksum mismatch and logs a warning but continues decoding when possible. Strict ST 0601 would discard an invalid Local Set.



## Processing path

```mermaid
flowchart LR
    IN[("meta/x-klv")] --> UL{"full UL match"}
    UL --> BER{"outer BER valid"}
    BER --> ITEMS["walk TLVs"]
    ITEMS --> REG[(tag registry)]
    REG --> DECODE["decode / inverse scale"]
    DECODE --> JSON[/"application/json"/]

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class IN,REG data;
    class UL,BER validation;
    class ITEMS,DECODE plugin;
    class JSON output;
```

## Bounds checking

The decoder validates that:

- enough bytes exist for the outer UL/BER;
- the declared Local Set fits in the input buffer;
- each TLV Value fits before advancing.

Malformed data that violates these boundaries is not blindly indexed.

## Output representation

| Registry type | JSON output |
|---|---|
| mapped numeric | engineering value |
| signed raw integer | signed JSON integer |
| unsigned raw integer | JSON integer |
| Tags 2/72 | exact 64-bit integer text |
| valid textual String | JSON string |
| invalid textual bytes | `base64:` string |
| `bytes` | `base64:` string |
| Tag 1 | validated internally, omitted |

## Checksum semantics

A mismatch currently produces `GST_WARNING`. The decoded JSON may still be produced. This behaviour is useful during diagnostics but is less strict than the ST 0601 discard requirement.

If your receiver must enforce strict integrity, add an acceptance gate at the application/plugin layer or change the decoder implementation and corresponding tests.

## Unknown / registry-missing tags

When a tag is absent from the registry, the decoder has less semantic information. Treat an incomplete registry as a deployment fault rather than relying on fallback interpretation for a standards-sensitive system.

## Buffer timing

The element preserves KLV PTS/DTS onto its JSON output buffer, which lets a downstream clocked sink or `appsink` retain the metadata's media-time context.

## Application consumption patterns

The JSON output is a normal `GstBuffer`. Typical consumers are:

```text
appsink  → application callback
fakesink → handoff callback / debug print
filesink → diagnostic output
```

If the JSON is shown to a human beside video, keep the sink clocked so it follows media presentation time. If the goal is bulk extraction, an unsynchronised sink may be appropriate.

## Invalid and unknown data

Bounds checks protect against declared item lengths extending past the current KLV buffer. Unknown/undefined registry tags can be skipped according to their encoded length so later known items remain parseable.

The registry is required for correct type/range interpretation of most tags. A missing registry is therefore an integration error even when basic KLV parsing still succeeds.

## Precision-sensitive values

Tags 2 and 72 are handled as 64-bit integer timestamps. Do not convert them to floating point in the application unless you explicitly accept the precision consequences.

## Strict receiver policy

A security- or conformance-sensitive application may want a stricter acceptance layer than the current decoder's warning policy. Such a layer can reject:

- checksum mismatches;
- missing mandatory tags;
- unexpected tag ordering;
- unsupported/forbidden profile content;
- application-specific range or freshness violations.

## References

- [src/plugins/klvdecode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvdecode.c)
- [src/klv/klv_tag_defs.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_tag_defs.c)
- [GStreamer `GstBaseTransform`](https://gstreamer.freedesktop.org/documentation/base/gstbasetransform.html)
- [GStreamer `GstBuffer`](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
