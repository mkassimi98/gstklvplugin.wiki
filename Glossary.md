# Glossary

A compact vocabulary for the Wiki.

| Term | Meaning in this project |
|---|---|
| **AU** | Access Unit. The encoded H.264/H.265 unit used by `klvframeinject` for per-frame association. |
| **BCC-16** | 16-bit running checksum used by ST 0601 Tag 1. Not a CRC and not cryptographic integrity. |
| **BER** | ASN.1 Basic Encoding Rules. Used for KLV Length fields. |
| **BER-OID** | BER object-identifier-style encoding used for Local Set tag IDs. |
| **Caps** | GStreamer media-type/capability description used during negotiation. |
| **DTS** | Decode Timestamp on the GStreamer media timeline. |
| **ES** | Elementary Stream inside MPEG-TS, e.g. H.264 video or KLV metadata. |
| **KLV** | Key-Length-Value binary encoding model. |
| **KLVA** | Four-character registration identifier used to signal KLV asynchronous metadata in the current MPEG-TS path. |
| **Local Set** | KLV group in which compact local tag IDs identify values defined by the set's specification. |
| **MISB** | Motion Imagery Standards Board. |
| **MISP** | Motion Imagery Standards Profile; system/profile-level requirements context. |
| **MPEG-TS** | MPEG Transport Stream, a packetised multiplex carrying elementary streams and PSI. |
| **PAT** | Program Association Table. Maps programs to PMT PIDs. |
| **PES** | Packetized Elementary Stream. Carries elementary-stream payloads inside MPEG-TS. |
| **PID** | Packet Identifier in MPEG-TS. |
| **PMT** | Program Map Table. Describes program elementary streams and descriptors. |
| **PSI** | Program Specific Information such as PAT and PMT. |
| **PTS** | Presentation Timestamp on the GStreamer media timeline. |
| **ST 0601.8** | MISB UAS Datalink Local Set revision explicitly targeted by this project. |
| **ST 1402** | MISB MPEG-2 TS Motion Imagery/metadata transport specification used as signalling context. |
| **ST 336** | SMPTE KLV encoding standard. |
| **STANAG 4609** | NATO Digital Motion Imagery interoperability standard/profile context. |
| **Tag 1** | ST 0601 checksum item. |
| **Tag 2** | ST 0601 Unix Time Stamp in microseconds since epoch. |
| **Tag 65** | UAS Datalink Local Set Version Number. `8` identifies ST 0601.8. |
| **UL** | SMPTE Universal Label; the 16-byte outer ST 0601 UAS Local Set key in this project. |

## Time-domain shorthand

```text
Tag 2     = absolute UTC metadata time
PTS / DTS = GStreamer media timeline
arrival   = wall-clock/network callback time
```

These three concepts should not be conflated.

## Related pages

- [[Understanding-KLV|Understanding KLV]]
- [[Standards-and-Compliance|Standards and Compliance]]
- [[Video-Metadata-Synchronization|Video-Metadata Synchronization]]
- [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]]

## References

- [SMPTE ST 336:2017 PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [NGA MISB overview](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)
- [GStreamer documentation](https://gstreamer.freedesktop.org/)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
