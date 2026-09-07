# Checksums, BER and Universal Labels

## UAS Local Set UL

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

The full 16-byte key matters.

## BER Length

```text
7F       → 127
81 80    → 128
82 01 00 → 256
```

Use the minimum valid representation.

## BER-OID tags

Local Set tag IDs use BER-OID, not BER Length encoding. Baseline Tags 1–95 fit in one byte.

## Checksum coverage

```mermaid
flowchart LR
    UL["16-byte UL"] --> OUTER["Outer BER Length"]
    OUTER --> DATA["Local Set data"]
    DATA --> TAG1["Tag 1"]
    TAG1 --> L1["Length = 2"]
    L1 -. "coverage stops" .-> VALUE[/"Checksum value"/]

    classDef covered fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef value fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    class UL,OUTER,DATA,TAG1,L1 covered;
    class VALUE value;
```

The BCC is a 16-bit running sum over big-endian words, not a CRC and not cryptographic integrity.

## v1.0.2 implementation paths

| Path | Status |
|---|---|
| `klvmetaenc` checksum coverage | full normative range |
| `klvmetadec` mismatch detection | detects mismatch |
| `klvmetadec` strict rejection | warning-only |
| `klvframeinject` checksum coverage | known limitation; not full normative range |

## Debug order

1. full UL;
2. outer BER;
3. Tag 2 ordering if strict;
4. each Tag/Length/Value;
5. Tag 65 presence if strict;
6. Tag 1 last;
7. BCC over correct byte range.

## BCC-16 algorithm model

The checksum helper treats the covered byte range as big-endian 16-bit words and accumulates the low 16 bits.

Equivalent conceptual pseudocode:

```c
uint16_t sum = 0;

for (size_t i = 0; i < covered_length; i += 2) {
    uint16_t word = ((uint16_t)data[i] << 8);
    if (i + 1 < covered_length)
        word |= data[i + 1];

    sum = (uint16_t)(sum + word);
}
```

If the covered length is odd, the final byte occupies the high byte of the final word.

## Why the outer BER Length changes the checksum

The outer Length field is part of the covered data. Therefore adding enough metadata to cross a BER threshold can alter both:

1. the value represented by the Length field;
2. the number of bytes used to encode that Length.

Both effects change the checksum input.

For example, a Local Set growing from 127 to 128 bytes changes the outer Length representation from one byte to two bytes (`81 80`).

## BER canonicality checklist

| Value length | Canonical BER |
|---:|---|
| 0 | `00` |
| 127 | `7F` |
| 128 | `81 80` |
| 255 | `81 FF` |
| 256 | `82 01 00` |
| 65535 | `82 FF FF` |

Avoid non-minimal encodings such as `81 7F` or `82 00 80`.

## Universal Label validation

A decoder should not identify ST 0601 from only `06 0E 2B 34`. The full UAS Local Set UL is the type identity. `klvmetadec` performs a complete 16-byte comparison before interpreting the Value as ST 0601.

## Common packet-level mistakes

- checksum computed only over TLVs;
- checksum includes its own two Value bytes;
- checksum inserted before outer BER length is final;
- checksum TLV not last;
- non-minimal BER;
- using little-endian integer serialization;
- treating BER-OID tag encoding as BER Length encoding;
- accepting an ST 0601 packet on a prefix-only UL match.

## Binary verification workflow

When interoperability fails, save the exact KLV packet and inspect it before involving MPEG-TS. This isolates:

```text
KLV semantic/wire problem
        vs
transport/signalling problem
```

A clean approach is to validate:

1. UL;
2. outer BER;
3. Local Set boundaries;
4. each item boundary;
5. expected tag widths;
6. Tag 1 placement;
7. BCC value.

Only then inspect PAT/PMT/PES transport.

## BER threshold table

The boundary values are worth memorising because they are common sources of off-by-one bugs:

| Value length | Minimal BER bytes |
|---:|---|
| 0 | `00` |
| 1 | `01` |
| 127 | `7F` |
| 128 | `81 80` |
| 255 | `81 FF` |
| 256 | `82 01 00` |
| 65535 | `82 FF FF` |
| 65536 | `83 01 00 00` |

The encoder helper currently supports the practical ranges used by this project; values represented with unnecessarily long encodings should not be generated as canonical ST 0601 output.

## BER Length is not BER-OID

These two mechanisms are often confused because both come from ASN.1 BER concepts:

```text
outer KLV Length  → BER Length
Local Set Length  → BER Length
item Length       → BER Length
Local Tag ID      → BER-OID concept
```

The current v1.0.2 ST 0601 implementation reads/writes tag IDs as one byte because the explicit baseline is Tags 1–95. A future standards revision with tag IDs above 127 would require deliberate multi-byte tag-ID support; it must not be assumed to exist simply because BER Length support exists.

## BCC-16 pseudocode

Conceptually:

```c
uint16_t sum = 0;
for (size_t i = 0; i < covered_len; i += 2) {
    uint16_t word = (uint16_t)data[i] << 8;
    if (i + 1 < covered_len)
        word |= data[i + 1];
    sum = (uint16_t)(sum + word);
}
```

If the covered byte count is odd, the final byte occupies the high-order octet of the final 16-bit word.

## Why checksum order affects encoder architecture

The outer Local Set BER Length includes the checksum TLV, while the **bytes of that BER Length are themselves covered by the checksum**. A correct encoder therefore has to know the final Local Set size before it can calculate Tag 1.

A reliable construction order is:

```mermaid
flowchart LR
    META["Encode metadata TLVs"] --> CSLOT["Append Tag 1 placeholder"]
    CSLOT --> SIZE["Determine final Local Set length"]
    SIZE --> BER["Encode outer BER Length"]
    BER --> BCC["Calculate BCC over final covered bytes"]
    BCC --> WRITE["Write checksum value"]

    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    class META,CSLOT,SIZE,BER process;
    class BCC,WRITE validation;
```

This ordering is exactly why calculating a checksum only over an intermediate TLV array is not equivalent to ST 0601 packet checksum coverage.

## Hex-dump review example

When inspecting a packet, the first bytes should be recognisable immediately:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
^^ ------------------------------------------------ ST 0601 UAS UL

<BER Local Set Length>
<Tag 2> <Length> <8-byte timestamp>
...
01 02 <checksum_hi> <checksum_lo>
```

The checksum item should be the last Local Set item, even though the checksum's covered range stops before its two Value bytes.

## References

- [SMPTE ST 336:2017 PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [src/klv/klv_ber.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_ber.c)
- [src/klv/klv_checksum.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_checksum.c)
- [src/klv/klv_ul.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_ul.c)
- [src/plugins/klvencode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvencode.c)
- [src/plugins/klvdecode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvdecode.c)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
