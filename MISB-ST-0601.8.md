# MISB ST 0601.8

`gstklvplugin v1.0.2` explicitly targets **MISB ST 0601.8 — UAS Datalink Local Set, 23 October 2014**.

> [!IMPORTANT]
> Later ST 0601 revisions exist. This page describes the project's explicit ST 0601.8 baseline.

## Universal Label

```text
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
```

## Packet model

```mermaid
flowchart TD
    UL["16-byte UAS Local Set UL"] --> LEN["BER Local Set Length"]
    LEN --> T2["Tag 2 — UNIX Time Stamp"]
    T2 --> META["Other metadata"]
    META --> T65["Tag 65 — UAS LS Version"]
    T65 --> T1["Tag 1 — Checksum"]

    classDef key fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef length fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef required fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef checksum fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;

    class UL key;
    class LEN length;
    class T2,T65 required;
    class META metadata;
    class T1 checksum;
```

### Tag 2

`uint64`, 8 bytes, microseconds since Unix epoch.

### Tag 65

`8` identifies the ST 0601.8 baseline. Strict generation should include the version tag according to the normative packet-level requirement.

### Tag 1

Final Local Set item; 16-bit BCC checksum.

## v1.0.2 registry corrections

- Tag 12 → Image Coordinate System, String
- Tag 20 → unsigned 0..360 Sensor Relative Roll
- Tags 43/44 → Target Track Gate Width/Height
- Tags 79/80 → Sensor North/East Velocity, ±327
- Tag 81 → Image Horizon Pixel Pack
- Tags 82–89 → Full Corner coordinates
- Tags 90–93 → Full attitude fields
- Tag 94 → MIIS Core Identifier
- Tag 95 → SAR Motion Imagery Metadata

The previous `klvframeinject` ceiling above Tag 93 was removed.

## Opaque payloads

| Tag | Name | Current handling |
|---:|---|---|
| 48 | Security Local Set | bytes |
| 66 | Target Location Covariance Matrix | bytes |
| 73 | RVT Local Data Set | bytes |
| 74 | VMTI Local Data Set | bytes |
| 81 | Image Horizon Pixel Pack | bytes |
| 94 | MIIS Core Identifier | bytes |
| 95 | SAR Motion Imagery Metadata | bytes |

The inner referenced formats are not semantically validated.

## Tag 93 ambiguity

The standard's section contains an internal ±180 summary vs ±90 formula inconsistency. The project uses **±90**.

## JSON

```json
{
  "2": 1770260492651783,
  "5": 34.5,
  "13": 40.63919,
  "14": -73.92060,
  "15": 486.7,
  "65": 8
}
```

## Producer responsibilities

For strict packet construction:

- `klvmetaenc` caller must order Tag 2 first;
- Tag 65 must be supplied where required;
- production injector code should set Tag 2 explicitly rather than use the second-based fallback;
- current injector checksum limitation is documented separately.

## What ST 0601 contributes on top of ST 336

SMPTE ST 336 defines the KLV mechanism. ST 0601 adds the UAS-specific data dictionary, field encodings, UAS Local Set key, packet rules and interpretation of each tag.

Think of the relationship as:

```text
ST 336  -> container grammar
ST 0601 -> UAS metadata vocabulary + rules
```

## Practical tag families

The 1–95 baseline can be grouped conceptually:

| Family | Examples |
|---|---|
| packet/time/version | 1, 2, 65, 72 |
| platform identity/state | 3–10, 50–52, 56–61, 64 |
| sensor identity/state | 11–20, 35–39, 49, 53–55, 63, 75, 79, 80 |
| geometry / frame center | 21–33, 57, 78, 82–89 |
| target data | 40–46, 66 |
| alternate platform | 67–71, 76 |
| nested/referenced metadata | 48, 73, 74, 81, 94, 95 |

This grouping is for navigation; the normative tag meanings come from ST 0601.8.

## Packet-order responsibilities

ST 0601 packet-level rules matter independently of whether each individual tag is correctly encoded. A packet can contain semantically valid tag values and still be non-conformant because of ordering/version/checksum behaviour.

In this repository:

- `klvframeinject` sorts ordinary tags by numeric ID and appends checksum last;
- `klvmetaenc` preserves JSON order and appends checksum last;
- strict applications should therefore supply Tag 2 first to `klvmetaenc`;
- strict ST 0601.8 applications should include Tag 65 (`8`) explicitly.

## Invalid/out-of-range semantics

Some MISB fields reserve raw codes for "out of range", "unknown", or other special states. The project's current registry is intentionally simplified around physical ranges and fixed types; do not assume that every possible reserved wire value has a dedicated high-level JSON sentinel.

If an application needs exact handling of a reserved code, compare the specific tag section in the ST 0601.8 PDF with the current registry implementation and add a test before deployment.

## Nested metadata policy

The opaque-byte policy is deliberately conservative. Carrying a valid ST 1204 or ST 1206 payload is supported as binary transport, but the plugin does not validate the inner structure. That means "Tag 95 supported" means **Tag 95 can be carried**, not "ST 1206 implemented".

## Version evolution

The project should not merge tags from newer ST 0601 revisions into the ST 0601.8 registry without changing the declared baseline. Doing so would make captured streams difficult to reason about and could mislabel later semantics as 0601.8.

## References

- [MISB ST 0601.8 public PDF copy](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [NGA MISB standards context](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)
- [data/stanag4609_tags.ini](https://github.com/mkassimi98/gstklvplugin/tree/main/data/stanag4609_tags.ini)
- [doc/klv_tags.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/klv_tags.md)
- [doc/95_tags.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/95_tags.md)
- [CHANGELOG.md](https://github.com/mkassimi98/gstklvplugin/blob/main/CHANGELOG.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
