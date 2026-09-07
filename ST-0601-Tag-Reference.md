# ST 0601 Tag Reference

Implementation-oriented reference for the **MISB ST 0601.8 Tags 1–95 registry used by gstklvplugin v1.0.2**.

> [!IMPORTANT]
> `data/stanag4609_tags.ini` is the authoritative runtime project registry. The normative MISB standard takes precedence for formal semantics.

## JSON contract

```json
{
  "2": 1770260492651783,
  "5": 120.0,
  "13": 40.7128,
  "14": -74.0060,
  "65": 8
}
```

Byte values use `hex:` or `base64:`.

## Tags 1–95

| Tag | Name | Type | Bytes | Units / encoding | Engineering / registry range |
|---:|---|---|---:|---|---|
| 1 | Checksum | `uint16` | 2 | — | 0..(2^16-1) |
| 2 | UNIX Time Stamp | `uint64` | 8 | Microseconds | 0..(2^64-1) |
| 3 | Mission ID | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 4 | Platform Tail Number | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 5 | Platform Heading Angle | `uint16` | 2 | Degrees | 0..360 |
| 6 | Platform Pitch Angle | `int16` | 2 | Degrees | ±20 |
| 7 | Platform Roll Angle | `int16` | 2 | Degrees | ±50 |
| 8 | Platform True Airspeed | `uint8` | 1 | Meters/Second | 0..255 |
| 9 | Platform Indicated Airspeed | `uint8` | 1 | Meters/Second | 0..255 |
| 10 | Platform Designation | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 11 | Image Source Sensor | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 12 | Image Coordinate System | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 13 | Sensor Latitude | `int32` | 4 | Degrees | ±90 |
| 14 | Sensor Longitude | `int32` | 4 | Degrees | ±180 |
| 15 | Sensor True Altitude | `uint16` | 2 | Meters | -900..19000 |
| 16 | Sensor Horizontal Field of View | `uint16` | 2 | Degrees | 0..180 |
| 17 | Sensor Vertical Field of View | `uint16` | 2 | Degrees | 0..180 |
| 18 | Sensor Relative Azimuth Angle | `uint32` | 4 | Degrees | 0..360 |
| 19 | Sensor Relative Elevation Angle | `int32` | 4 | Degrees | ±180 |
| 20 | Sensor Relative Roll Angle | `uint32` | 4 | Degrees | 0..360 |
| 21 | Slant Range | `uint32` | 4 | Meters | 0..5000000 |
| 22 | Target Width | `uint16` | 2 | Meters | 0..10000 |
| 23 | Frame Center Latitude | `int32` | 4 | Degrees | ±90 |
| 24 | Frame Center Longitude | `int32` | 4 | Degrees | ±180 |
| 25 | Frame Center Elevation | `uint16` | 2 | Meters | -900..19000 |
| 26 | Offset Corner Latitude Point 1 | `int16` | 2 | Degrees | ±0.075 |
| 27 | Offset Corner Longitude Point 1 | `int16` | 2 | Degrees | ±0.075 |
| 28 | Offset Corner Latitude Point 2 | `int16` | 2 | Degrees | ±0.075 |
| 29 | Offset Corner Longitude Point 2 | `int16` | 2 | Degrees | ±0.075 |
| 30 | Offset Corner Latitude Point 3 | `int16` | 2 | Degrees | ±0.075 |
| 31 | Offset Corner Longitude Point 3 | `int16` | 2 | Degrees | ±0.075 |
| 32 | Offset Corner Latitude Point 4 | `int16` | 2 | Degrees | ±0.075 |
| 33 | Offset Corner Longitude Point 4 | `int16` | 2 | Degrees | ±0.075 |
| 34 | Icing Detected | `uint8` | 1 | None | 0..255 |
| 35 | Wind Direction | `uint16` | 2 | Degrees | 0..360 |
| 36 | Wind Speed | `uint8` | 1 | Meters/Second | 0..100 |
| 37 | Static Pressure | `uint16` | 2 | Millibars | 0..5000 |
| 38 | Density Altitude | `uint16` | 2 | Meters | -900..19000 |
| 39 | Outside Air Temperature | `int8` | 1 | Celsius | -128..127 |
| 40 | Target Location Latitude | `int32` | 4 | Degrees | ±90 |
| 41 | Target Location Longitude | `int32` | 4 | Degrees | ±180 |
| 42 | Target Location Elevation | `uint16` | 2 | Meters | -900..19000 |
| 43 | Target Track Gate Width | `uint8` | 1 | Pixels | 0..512 |
| 44 | Target Track Gate Height | `uint8` | 1 | Pixels | 0..512 |
| 45 | Target Error Estimate CE90 | `uint16` | 2 | Meters | 0..4095 |
| 46 | Target Error Estimate LE90 | `uint16` | 2 | Meters | 0..4095 |
| 47 | Generic Flag Data 01 | `uint8` | 1 | None | 0..255 |
| 48 | Security Local Set | `bytes` | variable | — | opaque |
| 49 | Differential Pressure | `uint16` | 2 | Millibars | 0..5000 |
| 50 | Platform Angle of Attack | `int16` | 2 | Degrees | ±20 |
| 51 | Platform Vertical Speed | `int16` | 2 | Meters/Second | ±180 |
| 52 | Platform Sideslip Angle | `int16` | 2 | Degrees | ±20 |
| 53 | Airfield Barometric Pressure | `uint16` | 2 | Millibars | 0..5000 |
| 54 | Airfield Elevation | `uint16` | 2 | Meters | -900..19000 |
| 55 | Relative Humidity | `uint8` | 1 | Percent | 0..100 |
| 56 | Platform Ground Speed | `uint8` | 1 | Meters/Second | 0..255 |
| 57 | Ground Range | `uint32` | 4 | Meters | 0..5000000 |
| 58 | Platform Fuel Remaining | `uint16` | 2 | Kilograms | 0..65535 |
| 59 | Platform Call Sign | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 60 | Weapon Load | `uint16` | 2 | None | 0..65535 |
| 61 | Weapon Fired | `uint8` | 1 | None | 0..255 |
| 62 | Laser PRF Code | `uint16` | 2 | None | 0..65535 |
| 63 | Sensor Field of View Name | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 64 | Platform Magnetic Heading | `uint16` | 2 | Degrees | 0..360 |
| 65 | UAS Datalink LS Version Number | `uint8` | 1 | None | 0..255 |
| 66 | Target Location Covariance Matrix | `bytes` | variable | — | opaque |
| 67 | Alternate Platform Latitude | `int32` | 4 | Degrees | ±90 |
| 68 | Alternate Platform Longitude | `int32` | 4 | Degrees | ±180 |
| 69 | Alternate Platform Altitude | `uint16` | 2 | Meters | -900..19000 |
| 70 | Alternate Platform Name | `String` | 1–127 | ISO 646 | 1..127 bytes |
| 71 | Alternate Platform Heading | `uint16` | 2 | Degrees | 0..360 |
| 72 | Event Start Time | `uint64` | 8 | Microseconds | 0..(2^64-1) |
| 73 | RVT Local Data Set | `bytes` | variable | — | opaque |
| 74 | VMTI Local Data Set | `bytes` | variable | — | opaque |
| 75 | Sensor Ellipsoid Height | `uint16` | 2 | Meters | -900..19000 |
| 76 | Alternate Platform Ellipsoid Height | `uint16` | 2 | Meters | -900..19000 |
| 77 | Operational Mode | `uint8` | 1 | None | 0..255 |
| 78 | Frame Center Height Above Ellipsoid | `uint16` | 2 | Meters | -900..19000 |
| 79 | Sensor North Velocity | `int16` | 2 | Meters/Second | ±327 |
| 80 | Sensor East Velocity | `int16` | 2 | Meters/Second | ±327 |
| 81 | Image Horizon Pixel Pack | `bytes` | variable | — | opaque / RP 0701 |
| 82 | Corner Latitude Point 1 (Full) | `int32` | 4 | Degrees | ±90 |
| 83 | Corner Longitude Point 1 (Full) | `int32` | 4 | Degrees | ±180 |
| 84 | Corner Latitude Point 2 (Full) | `int32` | 4 | Degrees | ±90 |
| 85 | Corner Longitude Point 2 (Full) | `int32` | 4 | Degrees | ±180 |
| 86 | Corner Latitude Point 3 (Full) | `int32` | 4 | Degrees | ±90 |
| 87 | Corner Longitude Point 3 (Full) | `int32` | 4 | Degrees | ±180 |
| 88 | Corner Latitude Point 4 (Full) | `int32` | 4 | Degrees | ±90 |
| 89 | Corner Longitude Point 4 (Full) | `int32` | 4 | Degrees | ±180 |
| 90 | Platform Pitch Angle (Full) | `int32` | 4 | Degrees | ±90 |
| 91 | Platform Roll Angle (Full) | `int32` | 4 | Degrees | ±90 |
| 92 | Platform Angle of Attack (Full) | `int32` | 4 | Degrees | ±90 |
| 93 | Platform Sideslip Angle (Full) | `int32` | 4 | Degrees | ±90* |
| 94 | MIIS Core Identifier | `bytes` | variable | — | opaque / ST 1204 |
| 95 | SAR Motion Imagery Metadata | `bytes` | variable | — | opaque / ST 1206 |

\* Tag 93: the standard contains an internal ±180 summary vs ±90 conversion-formula inconsistency; the project uses ±90.

## Special handling

- Tag 1 is generated/verified internally and omitted from decoded JSON.
- Tags 2/72 are raw 8-byte unsigned timestamps in microseconds.
- String tags use textual JSON.
- Byte tags decode to `base64:`.
- Tags 81/94/95 remain opaque; there is no semantic RP 0701/ST 1204/ST 1206 parser.

## Producer note

`klvmetaenc` can address registry tag IDs but its current JSON parser handles up to **64 tags per buffer**. Full Tags 1–95 per-frame workflows use `klvframeinject`.

## Source


## How to use this reference in application code

The table above is most useful when paired with the actual source of a value. Before placing a field into `tags-json`, answer:

1. What physical quantity does the sensor/autopilot provide?
2. Is its coordinate frame and sign convention the same as ST 0601?
3. What units does the tag expect?
4. Is the field optional, conditional, or required for the system profile?
5. Does the current project registry represent the tag as numeric, string, or raw bytes?

## Tag-selection strategy

Do not fill the entire Local Set merely because the registry contains 95 IDs. Prefer **valid, time-coherent, sourced metadata** over a large packet filled with placeholders.

A sensible implementation often grows in phases:

```mermaid
flowchart LR
    P1["Timestamp + position"] --> P2["Platform / sensor attitude"]
    P2 --> P3["Frame geometry"]
    P3 --> P4["Target / mission data"]
    P4 --> P5["Nested / mission-specific metadata"]

    classDef stage fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    class P1,P2,P3,P4,P5 stage;
```

## Full corner vs offset corner fields

Tags 26–33 encode corner offsets relative to the frame center with a limited range. Tags 82–89 encode full corner latitude/longitude values. Choose the representation that matches the actual geometry and required precision; do not populate both sets with inconsistent coordinates.

## Opaque field checklist

Before sending Tags 48, 66, 73, 74, 81, 94 or 95:

- construct the inner payload with the standard responsible for that structure;
- serialize it to exact bytes;
- pass those bytes through `hex:` or `base64:`;
- validate byte-for-byte round trip separately from semantic validation;
- do not expect `klvmetadec` to turn the nested structure into sub-objects.

## Registry maintenance rules

When changing a tag definition:

- verify the exact ST 0601.8 tag section;
- update `data/stanag4609_tags.ini`;
- update generated/reference documentation;
- add focused regression tests;
- test both encode and decode;
- verify no earlier tag IDs were displaced;
- keep the declared baseline unchanged unless the entire revision is intentionally upgraded.

## References

- [MISB ST 0601.8 public PDF copy](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [Authoritative project registry](https://github.com/mkassimi98/gstklvplugin/tree/main/data/stanag4609_tags.ini)
- [Repository-generated tag reference](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/klv_tags.md)
- [v1.0.2 registry audit](https://github.com/mkassimi98/gstklvplugin/blob/main/CHANGELOG.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
