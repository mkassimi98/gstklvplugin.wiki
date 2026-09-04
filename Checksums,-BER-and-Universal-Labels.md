<html><head></head><body><h1>Checksums, BER and Universal Labels</h1><p>This page describes the binary encoding rules used by <code inline="">gstklvplugin</code> for its <strong>MISB ST 0601.8 UAS Datalink Local Set</strong> baseline.</p><p>It focuses on four concepts that are easy to confuse:</p><pre><code class="language-text">Universal Label
      │
      ├── identifies the outer KLV packet
      │
BER Length
      │
      ├── tells how many Value bytes follow
      │
BER-OID
      │
      ├── identifies Local Set tags
      │
BCC-16 Checksum
      │
      └── detects corruption of the complete ST 0601 packet
</code></pre><p>These mechanisms operate at different levels of the packet and should not be treated as interchangeable.</p><hr><h1>1. Complete ST 0601.8 packet structure</h1><p>A UAS Datalink Local Set is an outer SMPTE KLV triplet:</p><pre><code class="language-text">+----------------------+----------------------+----------------------+
|         Key          |        Length        |        Value         |
+----------------------+----------------------+----------------------+
</code></pre><p>For ST 0601.8:</p><pre><code class="language-text">Key
 │
 └── 16-byte UAS Datalink Local Set Universal Label

Length
 │
 └── BER-encoded size of the complete Local Set Value

Value
 │
 └── sequence of Local Set metadata items
</code></pre><p>The resulting packet is:</p><pre><code class="language-text">┌───────────────────────────────────────────┐
│ 16-byte UAS Local Set Universal Label     │
├───────────────────────────────────────────┤
│ BER Local Set Length                      │
├───────────────────────────────────────────┤
│ Tag 2 │ Length │ Value                    │
├───────┼────────┼──────────────────────────┤
│ Tag X │ Length │ Value                    │
├───────┼────────┼──────────────────────────┤
│ Tag Y │ Length │ Value                    │
├───────┼────────┼──────────────────────────┤
│ ...                                       │
├───────┼────────┼──────────────────────────┤
│ Tag 1 │  0x02  │ 16-bit Checksum          │
└───────────────────────────────────────────┘
</code></pre><hr><h1>2. The KLV Key</h1><p>SMPTE ST 336 uses a fixed <strong>16-byte SMPTE Universal Label (UL)</strong> as the Key of a normal KLV-coded item or group.</p><p>Conceptually:</p><pre><code class="language-text">KLV packet
│
├── Key      16 bytes
├── Length   variable
└── Value    variable
</code></pre><p>The Key tells a decoder how the Value should be interpreted.</p><p>For <code inline="">gstklvplugin</code>, the most important Key is the one identifying the:</p><pre><code class="language-text">MISB ST 0601 UAS Datalink Local Set
</code></pre><hr><h1>3. ST 0601.8 Universal Label</h1><p>The normative ST 0601.8 UAS Datalink Local Set Universal Label is:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
</code></pre><p>or continuously:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
</code></pre><p>Its size is exactly:</p><pre><code class="language-text">16 bytes
</code></pre><p>A hexadecimal dump of an ST 0601 packet therefore begins with:</p><pre><code class="language-text">0000: 06 0E 2B 34 02 0B 01 01
0008: 0E 01 03 01 01 00 00 00
</code></pre><p>After these 16 bytes comes the BER-encoded Length.</p><hr><h1>4. Why the complete 16-byte UL matters</h1><p>A partial match is not sufficient to uniquely identify the complete UAS Local Set Key.</p><p>For example, many SMPTE Universal Labels begin with:</p><pre><code class="language-text">06 0E 2B 34
</code></pre><p>That prefix alone does <strong>not</strong> mean:</p><pre><code class="language-text">MISB ST 0601
</code></pre><p>Likewise, checking only the first eight or twelve bytes can accept a different metadata structure.</p><p>For ST 0601.8 the complete expected Key is:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
</code></pre><p><code inline="">gstklvplugin</code> validates the complete 16-byte key.</p><hr><h1>5. Historical ST 0601 keys</h1><p>Earlier engineering and development versions of ST 0601 used historical or placeholder Universal Keys.</p><p>ST 0601.8 explicitly states that these historical keys shall <strong>not</strong> be used in future development.</p><p><code inline="">gstklvplugin</code> therefore uses only the normative UAS Local Set key:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
</code></pre><p>and does not intentionally accept the old development keys as valid ST 0601.8 packets.</p><hr><h1>6. BER Length encoding</h1><p>The <strong>Length</strong> field tells the decoder how many bytes belong to the Value that follows.</p><p>SMPTE ST 336 represents KLV lengths using:</p><pre><code class="language-text">ASN.1 Basic Encoding Rules
</code></pre><p>or:</p><pre><code class="language-text">BER
</code></pre><p>Two normal forms are used:</p><pre><code class="language-text">BER Short Form
BER Long Form
</code></pre><p>ST 0601.8 requires Length fields to use the <strong>fewest possible bytes</strong>.</p><hr><h1>7. BER Short Form</h1><p>For Value lengths from:</p><pre><code class="language-text">0 ... 127 bytes
</code></pre><p>the Length is encoded directly in a single byte.</p><p>Examples:</p>
Value length | BER
-- | --
0 | 00
1 | 01
2 | 02
8 | 08
16 | 10
127 | 7F

<p>Therefore a Tag 95 item begins conceptually as:</p><pre><code class="language-text">5F LL VV...
│  │  │
│  │  └── Value
│  └───── BER Length
└──────── BER-OID Tag 95
</code></pre><hr><h1>15. Multi-byte BER-OID Tags</h1><p>BER-OID also allows Local Sets to grow beyond Tag 127.</p><p>For identifiers greater than 127, more than one byte is required.</p><p>Conceptually:</p><pre><code class="language-text">1xxxxxxx 0xxxxxxx
   │        │
   │        └── final seven bits
   └────────── higher seven bits
</code></pre><p>This provides extensibility without permanently fixing the Local Set tag identifier to a large field.</p><p>The <code inline="">gstklvplugin</code> <strong>ST 0601.8 baseline does not require multi-byte BER-OID tags</strong>, because all Tags 1–95 fit in one byte.</p><p>Support for a future ST 0601 revision must not assume that this will always remain true.</p><hr><h1>16. Big-endian representation</h1><p>ST 0601.8 requires metadata to use <strong>big-endian</strong> byte ordering.</p><p>For example:</p><pre><code class="language-text">uint32 = 0x12345678
</code></pre><p>is transmitted as:</p><pre><code class="language-text">12 34 56 78
</code></pre><p>not:</p><pre><code class="language-text">78 56 34 12
</code></pre><p>The same most-significant-byte-first convention is used when interpreting multi-byte numeric metadata and the 16-bit checksum.</p><hr><h1>17. Tag 1 — Checksum</h1><p>Every ST 0601.8 UAS Datalink Local Set must contain:</p><pre><code class="language-text">Tag 1 — Checksum
</code></pre><p>as the <strong>final metadata item</strong>.</p><p>Its encoded TLV structure is always:</p><pre><code class="language-text">01 02 XX XX
│  │  └──── 16-bit checksum Value
│  └─────── Length = 2
└────────── Tag 1
</code></pre><p>The checksum itself is a:</p><pre><code class="language-text">16-bit running summation
</code></pre><p>commonly referred to in the project as:</p><pre><code class="language-text">BCC-16
</code></pre><hr><h1>18. Checksum coverage</h1><p>A very important detail is <strong>which bytes are included</strong>.</p><p>The checksum begins at the <strong>first byte of the 16-byte UAS Local Set Universal Label</strong>.</p><p>It includes:</p><pre><code class="language-text">Universal Label
+
outer BER Length
+
Tag 2 and its contents
+
all other Local Set items
+
Tag 1 identifier
+
Tag 1 Length byte
</code></pre><p>It stops <strong>before the two checksum Value bytes</strong>.</p><p>Conceptually:</p><pre><code class="language-text">CHECKSUM START
      │
      ▼
┌───────────────────────────────┐
│ UAS Local Set UL              │
├───────────────────────────────┤
│ BER Local Set Length          │
├───────────────────────────────┤
│ Tag 2                         │
│ Length                        │
│ Value                         │
├───────────────────────────────┤
│ Tag ...                       │
│ Length                        │
│ Value                         │
├───────────────────────────────┤
│ Tag 65                        │
│ Length                        │
│ Value                         │
├───────────────────────────────┤
│ 01                            │ ← Tag 1
│ 02                            │ ← Length
└───────────────────────────────┘
      ▲
      │
CHECKSUM END

┌───────────────────────────────┐
│ XX XX                         │ ← NOT included
└───────────────────────────────┘
</code></pre><p>This distinction is essential.</p><p>Calculating the checksum over only the Local Set TLVs is <strong>not equivalent</strong> to the ST 0601.8 checksum.</p><hr><h1>19. BCC-16 calculation</h1><p>The ST 0601.8 checksum treats the covered bytes as a sequence of big-endian 16-bit words.</p><p>Conceptually:</p><pre><code class="language-text">byte 0   byte 1
  │        │
  └────┬───┘
       ▼
    16-bit word

byte 2   byte 3
  │        │
  └────┬───┘
       ▼
    16-bit word

...
</code></pre><p>The words are added together while retaining the lower 16 bits.</p><p>In pseudo-code:</p><pre><code class="language-c">uint16_t bcc16(const uint8_t *data, size_t len)
{
    uint32_t sum = 0;

    for (size_t i = 0; i &lt; len; i += 2) {
        uint16_t word = (uint16_t)data[i] &lt;&lt; 8;

        if (i + 1 &lt; len)
            word |= data[i + 1];

        sum = (sum + word) &amp; 0xFFFF;
    }

    return (uint16_t)sum;
}
</code></pre><p>If an odd number of bytes is covered, the final byte occupies the high-order position of the final 16-bit word.</p><hr><h1>20. A complete minimal example</h1><p>Consider this deliberately simple Local Set containing:</p><pre><code class="language-text">Tag 2  → timestamp = 0
Tag 65 → version = 8
Tag 1  → checksum
</code></pre><blockquote><p>[!NOTE]<br>A zero timestamp is used here only to keep the hexadecimal example readable. It is not an appropriate current timestamp for a real ST 0601 stream.</p></blockquote><p>The metadata TLVs before the checksum are:</p><pre><code class="language-text">02 08
00 00 00 00 00 00 00 00

41 01 08
</code></pre><p>The checksum item requires:</p><pre><code class="language-text">01 02 XX XX
</code></pre><p>The Local Set Value therefore has:</p><pre><code class="language-text">10 bytes  Tag 2
 3 bytes  Tag 65
 4 bytes  Tag 1
----------------
17 bytes
</code></pre><p>17 decimal is:</p><pre><code class="language-text">0x11
</code></pre><p>so the outer BER Length is:</p><pre><code class="language-text">11
</code></pre><p>The complete packet before filling in the checksum is:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
11
02 08 00 00 00 00 00 00 00 00
41 01 08
01 02
XX XX
</code></pre><p>The BCC-16 is calculated over everything through:</p><pre><code class="language-text">01 02
</code></pre><p>but <strong>not</strong> over:</p><pre><code class="language-text">XX XX
</code></pre><p>For this illustrative packet the resulting checksum is:</p><pre><code class="language-text">61 9D
</code></pre><p>so the final byte sequence is:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
11
02 08 00 00 00 00 00 00 00 00
41 01 08
01 02 61 9D
</code></pre><p>The structure can now be read directly:</p><pre><code class="language-text">06 ... 00 00 00    UAS Local Set UL
11                  Local Set length = 17
02                  Tag 2
08                  Tag 2 length = 8
00 ... 00            Tag 2 value
41                  Tag 65
01                  Tag 65 length = 1
08                  ST 0601 version 8
01                  Tag 1
02                  Tag 1 length = 2
61 9D               Checksum
</code></pre><hr><h1>21. Checksum validation</h1><p>A receiver performs the same calculation over the received packet.</p><p>Conceptually:</p><pre><code class="language-text">received packet
      │
      ▼
read Tag 1 checksum
      │
      ▼
recalculate BCC-16
      │
      ▼
┌───────────────────────────────┐
│ calculated == received ?      │
└───────────────────────────────┘
        │                 │
       YES               NO
        │                 │
        ▼                 ▼
     valid             invalid
</code></pre><p>MISB ST 0601.8 explicitly requires a UAS Local Set whose calculated checksum does not match the included checksum to be <strong>discarded</strong>.</p><hr><h1>22. Checksum is not a CRC</h1><p>Although some MISB tables contain values labelled <code inline="">CRC</code> for metadata dictionary references, the ST 0601 Tag 1 packet integrity mechanism is <strong>not a conventional CRC-16 polynomial calculation</strong>.</p><p>The packet checksum is the running 16-bit summation described by ST 0601.8.</p><p>Therefore:</p><pre><code class="language-text">ST 0601 Tag 1
      ≠
generic CRC-16
</code></pre><p>Do not substitute a CRC-16 implementation simply because both produce a 16-bit result.</p><hr><h1>23. Checksum is not cryptographic integrity</h1><p>BCC-16 is designed for <strong>error detection</strong>, not security.</p><p>It can detect many forms of accidental packet corruption, but it does not provide:</p><pre><code class="language-text">authentication
integrity against an attacker
source identity
anti-replay protection
confidentiality
</code></pre><p>Conceptually:</p><pre><code class="language-text">BCC-16
│
└── accidental corruption detection

Cryptographic authentication
│
└── deliberate tampering protection
</code></pre><p>Applications requiring security need additional security mechanisms outside the ST 0601 checksum.</p><hr><h1>24. <code inline="">gstklvplugin</code> BER implementation</h1><p>The project centralizes BER helpers in:</p><pre><code class="language-text">src/klv/klv_ber.c
</code></pre><p>The encoder follows the normal minimal representation:</p><pre><code class="language-text">length &lt; 128
     │
     └── one-byte short form

length &gt;= 128
     │
     └── long form with only the required length bytes
</code></pre><p>For example:</p><pre><code class="language-text">127 → 7F
128 → 81 80
255 → 81 FF
256 → 82 01 00
</code></pre><p>These helpers are shared by the plugin implementation rather than requiring every element to implement BER independently.</p><hr><h1>25. <code inline="">gstklvplugin</code> checksum helper</h1><p>The shared checksum implementation is located in:</p><pre><code class="language-text">src/klv/klv_checksum.c
</code></pre><p>and exposed internally as:</p><pre><code class="language-c">klv_bcc_16(...)
</code></pre><p>It performs the 16-bit big-endian running summation used by ST 0601.8.</p><p>The helper itself does not decide <strong>which bytes</strong> belong to the checksum.</p><p>That responsibility belongs to the caller.</p><p>This distinction is important:</p><pre><code class="language-text">klv_bcc_16()
      │
      └── checksum algorithm

caller
      │
      └── chooses checksum coverage range
</code></pre><p>Both must be correct for the resulting Tag 1 Value to be valid.</p><hr><h1>26. <code inline="">klvmetaenc</code> checksum generation</h1><p>The standard JSON → KLV encoder:</p><pre><code class="language-text">klvmetaenc
</code></pre><p>does not expect the application to calculate Tag 1 manually.</p><p>Instead:</p><pre><code class="language-text">JSON metadata
      │
      ▼
encode metadata TLVs
      │
      ▼
append Tag 1 + Length
      │
      ▼
encode outer BER Length
      │
      ▼
calculate BCC-16
      │
      ▼
write checksum Value
</code></pre><p>If the input JSON contains:</p><pre><code class="language-json">{
  "1": 1234
}
</code></pre><p>the user-supplied Tag 1 is not used as the final packet checksum.</p><p>The checksum is generated from the actual encoded packet.</p><hr><h1>27. Decoder behaviour</h1><p><code inline="">klvmetadec</code> validates:</p><pre><code class="language-text">16-byte ST 0601 Universal Label
</code></pre><p>before interpreting the packet.</p><p>It also recalculates the BCC-16 when it encounters:</p><pre><code class="language-text">Tag 1
</code></pre><p>and can detect a checksum mismatch.</p><h3>ST 0601.8 normative requirement</h3><p>The standard requires:</p><pre><code class="language-text">checksum mismatch
        │
        ▼
discard Local Set
</code></pre><h3>Current v1.0.2 behaviour</h3><p>In <code inline="">gstklvplugin</code> v1.0.2, <code inline="">klvmetadec</code> currently reports a checksum mismatch with a warning but continues decoding the Local Set.</p><p>Therefore:</p><blockquote><p>[!WARNING]<br>The current decoder can <strong>detect</strong> a checksum mismatch, but its warning-only behaviour is less strict than the ST 0601.8 requirement to discard the invalid Local Set.</p></blockquote><p>Applications requiring strict ST 0601.8 acceptance semantics should take this distinction into account.</p><hr><h1>28. <code inline="">klvframeinject</code> implementation note</h1><p><code inline="">klvframeinject</code> contains its own KLV packet-construction path because it generates metadata alongside incoming video frames.</p><p>In the current v1.0.2 implementation, the checksum is calculated over the Local Set TLVs preceding Tag 1 rather than over the complete ST 0601.8 range beginning at the 16-byte Universal Label and ending at the Tag 1 Length byte.</p><p>Therefore:</p><blockquote><p>[!WARNING]<br>KLV generated through the current <code inline="">klvframeinject</code> packet-construction path does not yet use the complete ST 0601.8 checksum coverage range.</p><p>This is an implementation limitation of that path and should not be confused with the correct checksum generation used by <code inline="">klvmetaenc</code>.</p></blockquote><p>This page documents the normative ST 0601.8 calculation so that the distinction remains explicit.</p><hr><h1>29. Why the outer BER Length must be known before checksum generation</h1><p>Notice that:</p><pre><code class="language-text">outer BER Length
</code></pre><p>is itself part of the checksum.</p><p>Therefore a correct encoder cannot simply:</p><pre><code class="language-text">calculate checksum
then later decide packet length
</code></pre><p>The correct conceptual order is:</p><pre><code class="language-text">encode metadata
      │
      ▼
append checksum placeholder
      │
      ▼
calculate complete Local Set size
      │
      ▼
encode outer BER Length
      │
      ▼
calculate checksum over final packet bytes
      │
      ▼
fill checksum Value
</code></pre><p>Any change to the outer BER Length representation changes the bytes covered by the checksum and therefore can change the checksum result.</p><hr><h1>30. Parser safety</h1><p>A robust KLV parser must validate lengths before advancing through memory.</p><p>Conceptually:</p><pre><code class="language-text">read BER Length
      │
      ▼
does Value fit inside remaining buffer?
      │
   ┌──┴──┐
  YES   NO
   │     │
   ▼     ▼
parse   reject
</code></pre><p>A Length field must never be trusted without checking it against the actual available buffer size.</p><p>This applies to:</p><pre><code class="language-text">outer KLV Value length
individual Local Set item lengths
nested Local Sets
opaque binary metadata
</code></pre><p><code inline="">gstklvplugin</code> performs bounds checks while parsing the Local Set to prevent a declared Value from extending beyond the supplied buffer.</p><hr><h1>31. Unknown tags</h1><p>BER Length encoding also enables forward compatibility.</p><p>If a decoder encounters:</p><pre><code class="language-text">unknown Tag
</code></pre><p>it does not need to understand the Value in order to continue.</p><p>It can:</p><pre><code class="language-text">read Tag
   │
   ▼
read Length
   │
   ▼
skip exactly Length bytes
   │
   ▼
continue with next item
</code></pre><p>This is one of the reasons KLV is well suited to evolving metadata standards.</p><p>ST 0601.8 explicitly requires implementations to tolerate unknown but properly formatted items without preventing recognized tags in the same Local Set from being read.</p><hr><h1>32. Binary debugging checklist</h1><p>When examining an ST 0601 packet in a hex dump, check it in this order:</p><pre><code class="language-text">1. Universal Label
      │
      ▼
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00

2. Outer BER Length
      │
      ▼
Does it exactly describe the remaining Local Set?

3. First Local Set item
      │
      ▼
Is it Tag 2?

4. Each Tag
      │
      ▼
Valid BER-OID?

5. Each Length
      │
      ▼
Minimal BER and inside packet bounds?

6. Each Value
      │
      ▼
Correct size / representation?

7. Tag 65
      │
      ▼
Present?

8. Final item
      │
      ▼
Tag 1?

9. Checksum
      │
      ▼
Does calculated BCC-16 match?
</code></pre><p>This sequence is useful when debugging interoperability with:</p><pre><code class="language-text">other KLV libraries
MISB equipment
recorded MPEG-TS files
GStreamer pipelines
custom UAV payload software
</code></pre><hr><h1>33. Common mistakes</h1><h3>Incorrect Universal Label</h3><pre><code class="language-text">06 0E 2B 34 ...
</code></pre><p>alone is not sufficient identification.</p><p>Use the complete 16-byte ST 0601 key.</p><hr><h3>Using normal integers for Length without BER</h3><p>Incorrect:</p><pre><code class="language-text">00 00 01 00
</code></pre><p>for a 256-byte KLV Length.</p><p>Correct BER representation:</p><pre><code class="language-text">82 01 00
</code></pre><hr><h3>Using BER Length rules for Tag IDs</h3><p>Tags use:</p><pre><code class="language-text">BER-OID
</code></pre><p>not BER Short/Long Length encoding.</p><hr><h3>Non-minimal BER</h3><p>Incorrect:</p><pre><code class="language-text">81 7F
</code></pre><p>for 127 bytes.</p><p>Correct:</p><pre><code class="language-text">7F
</code></pre><hr><h3>Calculating checksum only over metadata TLVs</h3><p>Incorrect:</p><pre><code class="language-text">Tag 2 → ... → last metadata item
</code></pre><p>Correct:</p><pre><code class="language-text">16-byte UL
→ outer BER Length
→ all Local Set data
→ Tag 1
→ checksum Length byte
</code></pre><hr><h3>Including checksum Value in its own calculation</h3><p>Incorrect:</p><pre><code class="language-text">... 01 02 XX XX
            ↑ ↑
         included
</code></pre><p>Correct:</p><pre><code class="language-text">... 01 02 | XX XX
          │
          └── checksum stops here
</code></pre><hr><h3>Using CRC-16 instead of BCC-16</h3><p>They are not interchangeable.</p><hr><h1>34. Standards relationship</h1><p>The binary responsibilities can be summarized as:</p><pre><code class="language-text">SMPTE ST 336
│
├── 16-byte KLV Key
├── BER Length
├── KLV Value
└── Local Set framework
        │
        ▼
MISB ST 0601.8
│
├── exact UAS Local Set UL
├── BER-OID Tag rules
├── minimal BER requirements
├── metadata definitions
├── packet ordering requirements
└── Tag 1 BCC-16 checksum
</code></pre><p><code inline="">gstklvplugin</code> implements these rules as part of its ST 0601.8 metadata workflow.</p><hr><h1>35. Related source files</h1><p>Relevant implementation files include:</p><pre><code class="language-text">src/klv/klv_ber.c
src/klv/klv_checksum.c
src/klv/klv_ul.c

src/plugins/klvencode.c
src/plugins/klvdecode.c
src/plugins/klvframeinject.c
</code></pre><p>with corresponding internal headers under:</p><pre><code class="language-text">include/gstklv/internal/
</code></pre><hr><h1>36. Related pages</h1><p>For the general KLV model:</p><p>➡️ <strong>[[Understanding KLV]]</strong></p><p>For the metadata standard:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>For the complete tag registry:</p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>For timing:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>For transport:</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>For overall standards scope:</p><p>➡️ <strong>[[Standards and Compliance]]</strong></p><hr><h2>References</h2><p>This page is based primarily on:</p><ul><li><p><strong>SMPTE ST 336:2017 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set, 23 October 2014</strong></p></li><li><p>the current <code inline="">gstklvplugin</code> KLV helper implementation;</p></li><li><p>the <code inline="">gstklvplugin</code> v1.0.2 encoder, decoder and frame-injection paths.</p></li></ul><p>The normative standards remain authoritative for exact wire-level conformance.</p></body></html>