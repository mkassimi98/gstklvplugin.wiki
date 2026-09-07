# Checksums, BER and Universal Labels

This page describes the wire-level mechanisms behind KLV packets used by `gstklvplugin`, with particular focus on:

- the **SMPTE Universal Label** used by MISB ST 0601.8;
- ASN.1 **BER Length** encoding;
- Local Set **BER-OID tag identifiers**;
- byte order;
- the MISB ST 0601 **BCC-16 checksum**;
- how the current `gstklvplugin v1.0.2` implementation handles these mechanisms;
- known differences between the standalone encoder/decoder path and `klvframeinject`.

> [!IMPORTANT]
> This page distinguishes between **normative packet rules** and the **current implementation behaviour**.
>
> The applicable SMPTE/MISB specifications remain authoritative.

---

## 1. Why these details matter

A KLV packet is not simply an arbitrary byte array.

At the outer level, SMPTE ST 336 defines:

```text
Key + Length + Value
```

MISB ST 0601 then defines what the Value means for the **UAS Datalink Local Set**.

A receiver must therefore interpret several different binary mechanisms correctly:

```mermaid
flowchart LR
    PACKET[("ST 0601 KLV packet")]

    PACKET --> KEY["16-byte Universal Label"]
    PACKET --> BER["Outer BER Length"]
    PACKET --> LS["Local Set Value"]

    LS --> TAG["BER-OID Tag"]
    LS --> TLEN["BER Item Length"]
    LS --> VALUE["Encoded Value"]

    LS --> CHECK["Tag 1 BCC-16"]

    classDef packet fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef binary fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef syntax fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef checksum fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;

    class PACKET packet;
    class KEY,BER,LS binary;
    class TAG,TLEN,VALUE syntax;
    class CHECK checksum;
```

Confusing any of these layers can produce a packet that appears structurally plausible while still being invalid or uninteroperable.

---

# 2. SMPTE ST 336 KLV structure

SMPTE ST 336 defines the generic KLV protocol:

```text
+----------------------+----------------------+----------------------+
| Key                  | Length               | Value                |
+----------------------+----------------------+----------------------+
| SMPTE identifier     | BER                  | application payload  |
+----------------------+----------------------+----------------------+
```

For the ST 0601 UAS Datalink Local Set:

- **Key** = fixed 16-byte UAS Local Set Universal Label;
- **Length** = BER-encoded number of bytes in the Local Set;
- **Value** = ST 0601 Local Set items.

Conceptually:

```mermaid
flowchart LR
    UL[/"16-byte UL"/] --> LEN["BER Length"]
    LEN --> LOCAL[("ST 0601 Local Set")]

    classDef key fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef length fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class UL key;
    class LEN length;
    class LOCAL data;
```

---

# 3. UAS Datalink Local Set Universal Label

The Universal Label used by the project for MISB ST 0601.8 is:

```text
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
```

As one continuous 16-byte sequence:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

This is the outer KLV **Key**.

> [!IMPORTANT]
> The complete 16-byte UL must be considered.
>
> Matching only a generic SMPTE prefix such as:
>
> ```text
> 06 0E 2B 34
> ```
>
> is not sufficient to establish that a packet is an ST 0601 UAS Datalink Local Set.

The current `klvmetadec` path validates the complete project ST 0601 UL before decoding the Local Set.

---

# 4. Universal Label vs Local Set tag

These two concepts should not be confused.

### Outer packet Key

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

This identifies the whole UAS Datalink Local Set.

### Inner Local Set tag

For example:

```text
02
```

identifies:

```text
Tag 2 — UNIX Time Stamp
```

inside the Local Set.

Therefore:

```text
Universal Label
    → identifies the Local Set

Local Set Tag
    → identifies one item inside that Local Set
```

---

# 5. BER Length encoding

Both the outer KLV Length and Local Set item lengths use **Basic Encoding Rules (BER)** length encoding.

The key distinction is:

```text
0..127 bytes
    → short form

128 bytes and above
    → long form
```

---

## 5.1 BER short form

For values shorter than 128 bytes, the length is encoded directly.

Examples:

| Length | BER |
|---:|---|
| 0 | `00` |
| 1 | `01` |
| 2 | `02` |
| 16 | `10` |
| 127 | `7F` |

For example:

```text
02 08 <8 bytes>
```

means:

```text
Tag 2
Length = 8
Value = 8 bytes
```

---

## 5.2 BER long form

For lengths of 128 bytes or more, the high bit of the first Length byte is set.

The remaining seven bits indicate how many additional bytes contain the actual length.

### 128 bytes

```text
81 80
```

Interpretation:

```text
81
│
├── high bit = long form
└── 1 following length byte

80
└── 128
```

### 256 bytes

```text
82 01 00
```

Interpretation:

```text
82
│
└── 2 following bytes

01 00
└── 0x0100 = 256
```

---

## 5.3 Common BER examples

| Payload length | Encoding |
|---:|---|
| 1 | `01` |
| 32 | `20` |
| 127 | `7F` |
| 128 | `81 80` |
| 255 | `81 FF` |
| 256 | `82 01 00` |
| 1000 | `82 03 E8` |
| 65535 | `82 FF FF` |
| 65536 | `83 01 00 00` |

---

# 6. Minimal BER representation

The project encoder emits the shortest representation required for a given Length.

```mermaid
flowchart TD
    LEN{"Payload length"}

    LEN -->|0..127| B1["1-byte BER"]
    LEN -->|128..255| B2["0x81 + 1 byte"]
    LEN -->|256..65535| B3["0x82 + 2 bytes"]
    LEN -->|65536..16777215| B4["0x83 + 3 bytes"]

    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef encode fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class LEN decision;
    class B1,B2,B3,B4 encode;
```

The current `klvmetaenc` construction path explicitly rejects a Local Set payload larger than:

```text
0xFFFFFF
```

or:

```text
16,777,215 bytes
```

This is an implementation limit, not a practical limitation for ordinary ST 0601 telemetry packets.

---

# 7. BER Length is not BER-OID

ST 0601 Local Set **tag identifiers** use BER-OID encoding.

This is a different concept from BER Length encoding.

```text
BER Length
    → describes how many bytes a Value contains

BER-OID
    → identifies a Local Set item
```

For the current ST 0601.8 allocation:

```text
Tags 1–95
```

all identifiers fit in one BER-OID byte.

Examples:

```text
01 → Tag 1
02 → Tag 2
41 → Tag 65
5F → Tag 95
```

The project should nevertheless keep the conceptual distinction clear, because Local Sets outside this specific 1–95 allocation can require multi-byte BER-OID identifiers.

---

# 8. Local Set item anatomy

A normal ST 0601 Local Set item therefore looks like:

```text
+----------+-------------+---------------------+
| Tag      | Length      | Value               |
+----------+-------------+---------------------+
| BER-OID  | BER         | tag-specific bytes  |
+----------+-------------+---------------------+
```

Example for Tag 2:

```text
02 08 XX XX XX XX XX XX XX XX
```

where:

```text
02
└── Tag 2

08
└── Value length = 8

XX ... XX
└── uint64 timestamp
```

---

# 9. Byte order

Multi-byte ST 0601 numeric values are represented in **network byte order / big-endian order**.

For example, the integer:

```text
0x12345678
```

is serialized as:

```text
12 34 56 78
```

not:

```text
78 56 34 12
```

This applies to:

- encoded integer metadata fields;
- 64-bit timestamps;
- the two-byte BCC checksum representation;
- other multi-octet integer values used by the project.

---

# 10. Tag 1 — Checksum

MISB ST 0601 defines:

```text
Tag 1 — Checksum
```

as a two-byte checksum item.

Its TLV representation is:

```text
01 02 XX XX
```

where:

```text
01
└── Tag 1

02
└── two-byte Value

XX XX
└── BCC-16
```

Tag 1 is the final Local Set item.

---

# 11. BCC-16 is not a CRC

The ST 0601 checksum used by the project is a **16-bit Block Check Character** based on a running sum of 16-bit words.

It must not be confused with:

- CRC-16;
- CRC-32;
- a cryptographic hash;
- a Message Authentication Code.

The project implementation groups input bytes into big-endian 16-bit words:

```text
byte 0 = high byte
byte 1 = low byte
```

and adds each word modulo `2^16`.

If the covered byte count is odd, the final byte becomes the high byte of the last word and the low byte is effectively zero.

Equivalent pseudocode:

```text
sum = 0
i = 0

while at least 2 bytes remain:
    word = (data[i] << 8) | data[i + 1]
    sum = (sum + word) & 0xFFFF
    i += 2

if one byte remains:
    word = data[i] << 8
    sum = (sum + word) & 0xFFFF

return sum
```

---

# 12. Normative checksum coverage

The most important checksum rule is **which bytes are included**.

For an ST 0601 Local Set, checksum coverage begins at:

```text
the first byte of the 16-byte UAS Local Set Universal Label
```

and continues through:

```text
the Length byte of Tag 1
```

The two checksum Value bytes themselves are excluded.

```mermaid
flowchart LR
    UL["16-byte UL"]
    BER["Outer BER Length"]
    DATA["Local Set items"]
    T1["Tag 1"]
    L1["Length = 2"]
    VALUE[/"Checksum value"/]

    UL --> BER --> DATA --> T1 --> L1
    L1 -. "BCC coverage ends here" .-> VALUE

    classDef covered fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef excluded fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;

    class UL,BER,DATA,T1,L1 covered;
    class VALUE excluded;
```

Or visually:

```text
<---------------------- CHECKSUM COVERAGE ---------------------->

UL
│
├── Outer BER Length
│
├── Tag 2
├── Tag 5
├── ...
├── Tag 65
│
├── Tag 1 ID
└── Tag 1 Length

                    Checksum Value
                    XX XX
                    ^^^^^
                    NOT included
```

---

# 13. Why the outer BER Length matters

A common implementation mistake is to calculate BCC only over the Local Set TLVs.

That misses:

```text
16-byte UL
+
outer BER Length
```

and therefore produces a different checksum.

Another mistake is to stop before:

```text
Tag 1 ID + Tag 1 Length
```

These bytes are also part of the normative covered range.

---

# 14. `klvmetaenc` checksum behaviour

The standalone JSON → KLV encoder follows the complete coverage model.

Its sequence is effectively:

```mermaid
flowchart TD
    JSON[/"JSON tags"/] --> TLV["Encode Local Set TLVs"]
    TLV --> T1["Append Tag 1 placeholder"]
    T1 --> BER["Encode final outer BER Length"]
    BER --> BCC["BCC from UL through Tag 1 Length"]
    BCC --> WRITE["Write two checksum bytes"]
    WRITE --> KLV[("Final KLV packet")]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef checksum fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class JSON input;
    class TLV,T1,BER,WRITE process;
    class BCC checksum;
    class KLV output;
```

Tag 1 supplied by the JSON application is ignored because the encoder calculates its own checksum.

---

# 15. `klvmetadec` checksum behaviour

`klvmetadec`:

1. parses Tag 1;
2. reads the received two-byte checksum;
3. recomputes BCC over the expected packet range;
4. compares the two values;
5. warns if they differ;
6. checks whether Tag 1 is the final Local Set item;
7. omits Tag 1 from decoded JSON.

Current `v1.0.2` behaviour on mismatch is:

```text
checksum mismatch
       │
       ▼
GST_WARNING
       │
       ▼
continue decoding when possible
```

A strict ST 0601 acceptance policy would instead reject/discard an invalid Local Set.

Therefore:

> [!WARNING]
> `klvmetadec v1.0.2` detects checksum corruption but currently does not enforce strict packet rejection.

See also:

➡️ **[[Known Issues and Limitations]]**

➡️ **[[Standards and Compliance]]**

---

# 16. `klvframeinject` checksum behaviour

The current `klvframeinject v1.0.2` packet builder follows a different internal path.

It first builds the Local Set TLV byte array, appends Tag 1, and calculates:

```text
klv_bcc_16(tlv->data, checksum_tag_offset_in_tlv)
```

before constructing:

```text
UL + outer BER Length + TLV data
```

Therefore its current BCC input excludes:

```text
the Universal Label
the outer BER Length
the Tag 1 identifier
the Tag 1 Length
```

and covers only the Local Set TLVs before Tag 1.

```mermaid
flowchart TD
    NORM["Normative ST 0601 coverage"]
    CURRENT["Current klvframeinject v1.0.2 coverage"]

    NORM --> N1["UL"]
    NORM --> N2["Outer BER Length"]
    NORM --> N3["Local Set before Tag 1"]
    NORM --> N4["Tag 1 ID + Length"]

    CURRENT --> C1["Local Set before Tag 1"]

    classDef normative fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    classDef current fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef normal fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class NORM normative;
    class CURRENT current;
    class N1,N2,N3,N4,C1 normal;
```

> [!WARNING]
> This is a **known strict-conformance limitation of the current `klvframeinject` implementation**.
>
> It does not apply to the normal `klvmetaenc` checksum path.

---

# 17. Checksum and transport CRC are different

An MPEG-TS carrying KLV may contain several integrity mechanisms at different layers.

For example:

```text
ST 0601 Tag 1
    → protects KLV Local Set bytes

MPEG-TS PSI CRC-32
    → protects PAT / PMT sections

UDP checksum
    → transport-layer mechanism

SRT mechanisms
    → reliable transport / packet recovery
```

These mechanisms do not replace each other.

A correct MPEG-TS PMT CRC does not prove that the ST 0601 BCC is correct.

Likewise, a correct ST 0601 BCC does not prove that the MPEG-TS signalling is correct.

---

# 18. Checksum is not security

BCC-16 provides accidental corruption detection.

It does **not** provide:

```text
authentication
integrity against an active attacker
origin verification
anti-replay protection
confidentiality
```

An attacker capable of changing KLV bytes can also recompute BCC-16.

Applications requiring security must use suitable transport/application security mechanisms independently of Tag 1.

➡️ **[[Security and Robustness]]**

---

# 19. Decoder safety

A safe KLV parser must never trust an encoded Length blindly.

Before reading a Value:

```text
current_position + declared_length
```

must remain inside the received buffer.

The same principle applies recursively to nested payloads.

Useful validation sequence:

```mermaid
flowchart TD
    BUF[/"Input KLV buffer"/] --> UL{"Full UL valid?"}
    UL -->|No| FAIL(["Reject"])
    UL -->|Yes| OUTER{"Outer BER fits buffer?"}
    OUTER -->|No| FAIL
    OUTER -->|Yes| ITEM["Read next Tag"]
    ITEM --> LEN{"BER Length valid?"}
    LEN -->|No| FAIL
    LEN -->|Yes| FIT{"Value inside Local Set?"}
    FIT -->|No| FAIL
    FIT -->|Yes| NEXT{"More items?"}
    NEXT -->|Yes| ITEM
    NEXT -->|No| CHECK{"Tag 1 valid?"}
    CHECK --> DONE(["Packet parsed"])

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    classDef error fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;

    class BUF input;
    class UL,OUTER,LEN,FIT,NEXT,CHECK decision;
    class ITEM process;
    class DONE success;
    class FAIL error;
```

---

# 20. Practical packet debugging

When a packet cannot be decoded, inspect it in this order.

### Step 1 — Universal Label

Expected:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

### Step 2 — Outer BER Length

Decode the byte immediately after the UL.

Confirm:

```text
UL size + BER field size + declared Local Set length
```

is consistent with the received buffer.

### Step 3 — Tag 2

For strict ST 0601:

```text
Tag 2 should be first
```

and should contain:

```text
8-byte uint64 Unix microseconds
```

### Step 4 — Walk Local Set TLVs

For every item:

```text
BER-OID Tag
BER Length
Value
```

### Step 5 — Tag definitions

Check:

```text
data/stanag4609_tags.ini
```

for:

```text
type
length
signedness
range
units
```

### Step 6 — Tag 65

For strict ST 0601.8 generation, verify the UAS Local Set version field is present and identifies revision 8.

### Step 7 — Tag 1

Verify:

```text
Tag 1 is last
Length = 2
```

### Step 8 — Recalculate BCC

Use exactly the expected byte range.

---

# 21. Useful repository code

The wire-level implementation is intentionally split into small helpers.

| File | Responsibility |
|---|---|
| [`src/klv/klv_ber.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_ber.c) | BER Length encoding and decoding |
| [`src/klv/klv_checksum.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_checksum.c) | BCC-16 implementation |
| [`src/klv/klv_ul.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_ul.c) | Universal Label helpers |
| [`src/plugins/klvencode.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvencode.c) | JSON → KLV packet construction |
| [`src/plugins/klvdecode.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvdecode.c) | KLV parsing and checksum verification |
| [`src/plugins/klvframeinject.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvframeinject.c) | per-frame video/KLV packet generation |
| [`tests/check/libs/test_klv_utils.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/tests/check/libs/test_klv_utils.c) | BER/checksum/scaling utility regression tests |

---

# 22. Common mistakes

| Mistake | Consequence |
|---|---|
| Matching only `06 0E 2B 34` | wrong Local Set may be accepted |
| Treating BER Length as a normal fixed integer | packet boundary becomes wrong |
| Confusing BER with BER-OID | Local Set cannot be parsed correctly |
| Using little-endian numeric values | metadata values decode incorrectly |
| Calculating BCC only over Local Set values | invalid Tag 1 |
| Excluding Tag 1 ID/Length from BCC | invalid Tag 1 |
| Including checksum Value bytes | invalid Tag 1 |
| Treating BCC as CRC | incompatible implementation |
| Treating BCC as security | false integrity assumptions |
| Ignoring declared Length bounds | parser robustness/security risk |

---

# 23. Related Wiki pages

➡️ **[[Understanding KLV]]**

General KLV fundamentals.

➡️ **[[MISB ST 0601.8]]**

Metadata semantics and packet-level rules.

➡️ **[[ST 0601 Tag Reference]]**

Complete project Tag 1–95 registry.

➡️ **[[Standards and Compliance]]**

Normative scope and current implementation status.

➡️ **[[Security and Robustness]]**

Security implications and parser hardening.

➡️ **[[Known Issues and Limitations]]**

Current implementation differences.

---

# 24. External references

### SMPTE ST 336:2017

**Data Encoding Protocol Using Key-Length-Value**

Official SMPTE PDF:

https://pub.smpte.org/latest/st336/st0336-2017.pdf

Relevant topics include:

- KLV protocol;
- SMPTE Universal Labels;
- BER Length fields;
- Local Sets and other KLV group forms.

---

### MISB ST 0601.8

**UAS Datalink Local Set**

Public PDF:

https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf

Relevant topics include:

- UAS Local Set UL;
- Local Set item definitions;
- Tag 1 checksum;
- Tag 2 timestamp;
- Tag 65 version number;
- metadata mappings.

---

### Project source

Repository:

https://github.com/mkassimi98/gstklvplugin

Standards documentation:

https://github.com/mkassimi98/gstklvplugin/blob/main/doc/standards.md

Full tag registry:

https://github.com/mkassimi98/gstklvplugin/blob/main/data/stanag4609_tags.ini