# klvmetaenc

Standalone **JSON → KLV** transform.

## Caps

```text
sink: application/json
src:  meta/x-klv, parsed=true
```

No custom properties.

## Input

```json
{
  "2": 1774034075143563,
  "5": 120.0,
  "13": 40.7128,
  "14": -74.0060,
  "15": 500.0,
  "65": 8
}
```

- flat object only;
- numeric string keys;
- numbers for numeric tags;
- text strings for String tags;
- `hex:`/`base64:` for bytes.

## Important v1.0.2 limitations

- parser handles up to **64 JSON tags per buffer**;
- JSON member order is preserved, so strict ST 0601 requires caller to place Tag 2 first;
- Tag 65 is not automatically inserted;
- Tag 1 is generated internally and appended last.

Use `klvframeinject` for full Tags 1–95 per-frame video workflows.



## Processing path

```mermaid
flowchart LR
    IN[/"application/json"/] --> PARSE["flat JSON parser"]
    PARSE --> LOOKUP[(tag registry)]
    LOOKUP --> ENCODE["type / range encoding"]
    ENCODE --> TLV["Local Set TLVs"]
    TLV --> CHECK["append Tag 1 + BCC"]
    CHECK --> OUT[("meta/x-klv")]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class IN input;
    class PARSE,ENCODE,TLV,CHECK plugin;
    class LOOKUP data;
    class OUT output;
```

## Numeric handling

The encoder contains special direct handling for Tags 2, 5, 13, 14 and 15 and falls back to the INI registry for other numeric tags.

The encoder clamps mapped physical values into the configured range. That prevents integer overflow but also means an out-of-range application value can silently become a boundary value. Validate telemetry before encoding when boundary clamping is undesirable.

## Raw values

When the JSON parser marks a tag as raw, its bytes bypass numeric scaling and are copied directly into the KLV Value. That is the expected path for opaque/nested metadata.

## Buffer timing

The transform copies incoming JSON-buffer PTS/DTS to the generated KLV buffer. This makes `klvmetaenc` usable inside a timed media graph as well as for offline conversion.

## Output sizing

The implementation reserves enough space for long-form BER and then trims the buffer to the actual size. Individual values and the complete Local Set have guards that reject lengths beyond the implementation's reserved BER capacity.

## Strict ST 0601 considerations

`klvmetaenc` is a generic JSON-to-Local-Set encoder, not a policy engine for every packet-level ST 0601 requirement. Current behaviour:

- warns when Tag 2 is absent;
- preserves JSON member order;
- skips any user-supplied Tag 1;
- appends its own Tag 1 last;
- does not automatically add Tag 65.

For strict production packets, construct JSON in the required order and include required control/version tags.

## Good use cases

- protocol adapters;
- offline KLV generation;
- appsrc/appsink pipelines;
- unit tests;
- metadata streams whose timing is already established upstream.

For live "one KLV per video AU", prefer `klvframeinject`.

## Example `appsrc` integration

`klvmetaenc` becomes most useful when an application pushes JSON buffers through `appsrc`:

```text
appsrc (application/json)
        |
        v
   klvmetaenc
        |
        v
  meta/x-klv
```

The application should set meaningful PTS/DTS on its JSON buffers when downstream timing matters; the element copies those timestamps to the encoded KLV buffer.

## Ordering and strict packet authoring

JSON objects are often described as logically unordered data structures, but the current encoder processes members in the order parsed from the input text. For strict ST 0601.8 packet authoring, construct deterministic JSON and place Tag 2 first. Do not depend on an intermediate JSON library that reorders keys unexpectedly.

## Range conversion

For mapped integer tags, the encoder converts engineering units to the encoded integer domain using the registry definition. Values outside the supported engineering range should be treated as input errors/edge cases rather than silently assumed to be meaningful.

## Binary input conventions

Recommended portable convention:

```text
String tag → normal JSON string
Byte tag   → "hex:..." or "base64:..."
```

The implementation also has legacy/helper handling for `ascii:` in the standalone encoder, but plain strings for textual tags and explicit binary prefixes for byte tags are clearer across the whole suite.

## Choosing between `klvmetaenc` and `klvframeinject`

Use `klvmetaenc` when the application already owns the metadata-buffer cadence. Use `klvframeinject` when the **video AU arrival** should be the event that causes a metadata snapshot/KLV packet to be generated.

## References

- [src/plugins/klvencode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvencode.c)
- [src/klv/klv_json.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_json.c)
- [src/klv/klv_scaling.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_scaling.c)
- [GStreamer `GstBaseTransform`](https://gstreamer.freedesktop.org/documentation/base/gstbasetransform.html)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
