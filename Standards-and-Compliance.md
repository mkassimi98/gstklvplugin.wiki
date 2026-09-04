<html><head></head><body><h1>Standards and Compliance</h1><p><code inline="">gstklvplugin</code> is designed for building GStreamer pipelines that carry <strong>KLV metadata alongside Motion Imagery</strong>, with a particular focus on MISB UAS metadata and MPEG Transport Stream workflows.</p><p>This page defines the standards baseline implemented by the project, the exact scope of that support, and the interoperability decisions made where standards-level signalling and GStreamer behaviour differ.</p><blockquote><p>[!IMPORTANT]<br><code inline="">gstklvplugin</code> does <strong>not</strong> claim that the plugin alone constitutes a fully STANAG 4609-compliant Motion Imagery system.</p><p>Compliance of a complete system depends on the complete Motion Imagery chain, the applicable MISP profile and version, elementary stream encoding, transport, metadata, timing, signalling and other system-level requirements.</p></blockquote><hr><h2>Standards overview</h2><p>The project is built around four layers:</p><pre><code class="language-text">┌───────────────────────────────────────────────┐
│          STANAG 4609 / MISP context           │
│     Motion Imagery system interoperability    │
├───────────────────────────────────────────────┤
│                 MISB ST 1402                  │
│       KLV carriage and signalling in TS       │
├───────────────────────────────────────────────┤
│                MISB ST 0601.8                 │
│          UAS Datalink Local Set model         │
├───────────────────────────────────────────────┤
│                SMPTE ST 336                   │
│               KLV encoding model              │
└───────────────────────────────────────────────┘
                       │
                       ▼
                 GStreamer 1.x
            Runtime implementation
</code></pre><p>These standards solve different parts of the problem and should not be treated as interchangeable.</p>
Specification | Role | gstklvplugin scope
-- | -- | --
SMPTE ST 336:2017 | Defines the KLV encoding protocol | KLV Key-Length-Value representation and BER length encoding
MISB ST 0601.8 | Defines the UAS Datalink Local Set | Primary metadata model implemented by the encoder and decoder
MISB ST 1402 | Defines KLV transport concepts for MPEG-2 TS | Used as the basis for MPEG-TS metadata signalling
STANAG 4609 / MISP | Defines the broader NATO Motion Imagery interoperability context | Target interoperability context; not claimed as complete system certification
GStreamer ≥ 1.20 | Media-processing framework | Runtime implementation, muxing, demuxing and transport integration

<hr><h1>12. ST 0601 version baseline</h1><p>A particularly important distinction is that the current metadata implementation targets:</p><pre><code class="language-text">MISB ST 0601.8
</code></pre><p>Later revisions of MISB ST 0601 exist.</p><p>Those revisions can introduce:</p><ul><li><p>additional metadata items;</p></li><li><p>revised definitions;</p></li><li><p>additional nested Local Sets;</p></li><li><p>modified interpretation rules;</p></li><li><p>new interoperability requirements.</p></li></ul><p>Therefore:</p><blockquote><p>Support for MISB ST 0601.8 does not imply support for every later revision of MISB ST 0601.</p></blockquote><p>Version support will be documented explicitly as the implementation evolves.</p><hr><h1>13. GStreamer interoperability</h1><p>The standards describe what data means and how it should be represented.</p><p>GStreamer determines how that data is handled inside the actual media pipeline.</p><p>These two concerns are related but not identical.</p><p><code inline="">gstklvplugin</code> therefore treats GStreamer interoperability as an explicit design constraint.</p><p>For example:</p><pre><code class="language-text">Standards requirement
        │
        ▼
Desired KLV representation
        │
        ▼
GStreamer caps / buffer model
        │
        ▼
mpegtsmux behaviour
        │
        ▼
Actual MPEG-TS representation
        │
        ▼
tsdemux interoperability
</code></pre><p>Where a standards-level representation cannot be obtained merely by changing signalling fields, the project documents that distinction instead of claiming a representation that is not actually present on the wire.</p><hr><h1>14. Validation and testing</h1><p>Standards-related functionality is covered by automated tests in the repository.</p><p>The test suite includes checks covering areas such as:</p><ul><li><p>KLV encoding;</p></li><li><p>KLV decoding;</p></li><li><p>complete Universal Label validation;</p></li><li><p>JSON ↔ KLV round trips;</p></li><li><p>64-bit integer preservation;</p></li><li><p>raw/binary metadata;</p></li><li><p>video/KLV PTS and DTS synchronization;</p></li><li><p>MPEG-TS structures;</p></li><li><p>PMT manipulation;</p></li><li><p>transport-stream round trips;</p></li><li><p>plugin discovery from staged installations.</p></li></ul><p>The <code inline="">v1.0.1</code> release additionally introduced explicit conformance coverage for the complete 16-byte MISB ST 0601.8 UAS Local Set Universal Label.</p><p>Testing improves confidence in the implementation but should not be confused with formal certification of a complete Motion Imagery system.</p><p>See:</p><p>➡️ <strong>[[Testing and Validation]]</strong></p><hr><h1>15. What gstklvplugin does not claim</h1><p>To make the scope explicit:</p><p><code inline="">gstklvplugin</code> does <strong>not</strong> claim that:</p><ul><li><p>installing the plugin makes an application STANAG 4609 compliant;</p></li><li><p>ST 0601.8 support implies support for all ST 0601 revisions;</p></li><li><p>PMT signalling alone determines transport compliance;</p></li><li><p>every possible MISB metadata Local Set is implemented;</p></li><li><p>every Motion Imagery profile defined by MISP is implemented;</p></li><li><p>every GStreamer pipeline using the plugin is automatically standards-compliant.</p></li></ul><p>Conformance must always be evaluated against the requirements applicable to the <strong>complete system and the specific version of the relevant standards</strong>.</p><hr><h1>16. Standards relationship</h1><p>A useful way to understand the complete stack is:</p><pre><code class="language-text">                    APPLICATION / SYSTEM
                           │
                           ▼
              STANAG 4609 / MISP profile
                           │
                system interoperability
                           │
                           ▼
                     MISB ST 1402
                           │
                  metadata transport
                           │
                           ▼
                     MISB ST 0601.8
                           │
                    metadata semantics
                           │
                           ▼
                     SMPTE ST 336
                           │
                       KLV syntax
                           │
                           ▼
                       RAW BYTES
</code></pre><p>And in <code inline="">gstklvplugin</code>:</p><pre><code class="language-text">                   Application metadata
                           │
                           ▼
                      klvmetaenc
                           │
                    MISB ST 0601.8
                           │
                           ▼
                    SMPTE ST 336 KLV
                           │
                           ▼
                    klvframeinject
                           │
                 synchronized buffers
                           │
                           ▼
                       mpegtsmux
                           │
                           ▼
                     tspmtrewrite
                           │
                           ▼
                       MPEG-TS
                           │
                           ▼
                   SRT / UDP / File
</code></pre><hr><h1>17. Further reading</h1><p>Continue with:</p><p>➡️ <strong>[[Understanding KLV]]</strong></p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>➡️ <strong>[[Pipeline Architecture]]</strong></p><hr><h2>References</h2><p>The implementation and this documentation are based on the relevant specifications and official documentation, including:</p><ul><li><p><strong>SMPTE ST 336:2017 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p><strong>MISB ST 0601 — UAS Datalink Local Set</strong></p></li><li><p><strong>MISB ST 1402 — Motion Imagery metadata transport</strong></p></li><li><p><strong>STANAG 4609 Revision 5 — NATO Digital Motion Imagery Standard / MISP-2019.1</strong></p></li><li><p><strong>NGA Motion Imagery Standards Board (MISB) documentation</strong></p></li><li><p><strong>GStreamer <strong><strong><code inline="">mpegtsmux</code></strong></strong> documentation</strong></p></li><li><p><strong>GStreamer MPEG-TS library documentation</strong></p></li></ul><p>The exact applicable version of each specification should always be considered when evaluating system conformance.</p></body></html>