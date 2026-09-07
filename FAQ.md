# FAQ

## Does gstklvplugin implement the latest MISB ST 0601?

No. The explicit current metadata baseline is **MISB ST 0601.8**. Later ST 0601 revisions exist and are not implied by the project name or by general statements such as "ST 0601 support".

## Does installing the plugin make my system STANAG 4609 compliant?

No. The plugin provides building blocks for a Motion Imagery workflow. Formal system conformance depends on the applicable MISP/profile and the complete video, metadata, container, timing, signalling and supporting requirements.

## Why are there 95 tag IDs when older project material said 93?

`v1.0.2` corrected the ST 0601.8 registry through **Tag 95**. Tags 94 and 95 are valid ST 0601.8 allocations, and Tag 81 / Tags 82–95 were corrected/restored in the release audit.

## Why does the current MPEG-TS path use stream type `0x06` instead of `0x15`?

Because the current GStreamer mux path carries raw KLV. Advertising `0x15` without constructing the associated metadata access-unit representation creates a signalling/payload mismatch. The current project uses `0x06 + KLVA + metadata_descriptor 0x26` for the tested GStreamer interoperability path.

## Are Tags 81, 94 and 95 decoded semantically?

No. They are transported byte-exactly as opaque values. The plugin does not claim semantic RP 0701, ST 1204 or ST 1206 parsing.

## Is Tag 2 the same thing as GStreamer PTS?

No. Tag 2 is Unix UTC time in microseconds. PTS/DTS are GStreamer media-timeline values in nanoseconds.

## Should I use `klvmetaenc` or `klvframeinject`?

Use `klvmetaenc` when you already have JSON metadata buffers and need JSON→KLV. Use `klvframeinject` when KLV should be generated for each incoming encoded video AU with matching PTS/DTS.

## Why does my decoder warn about checksum but still produce JSON?

That is current v1.0.2 behaviour: the mismatch is detected and warned, but the Local Set is not automatically discarded. Strict applications should add an acceptance policy or update the decoder implementation.

## Why does `use-system-time` produce a suspicious Tag 2?

The current injector fallback uses Unix seconds while ST 0601 Tag 2 is microseconds. Provide Tag 2 explicitly in production `tags-json`.

## Is the INI registry optional?

Not in practice. It is the source of type/range/scaling information for the registry-driven tag implementation. Deploy it with the plugin and set `KLV_TAGS_INI` explicitly when not using the installed default location.

## Can I send all 95 tags through `klvmetaenc`?

The current standalone encoder parser has a 64-tag-per-buffer limit. The full repository Tags 1–95 per-frame examples use `klvframeinject`.

## Does UDP or SRT change KLV encoding?

No. They transport the MPEG-TS bytes. The ST 0601/KLV packet does not change simply because the network transport changes.

## Where should I start debugging?

Start with `gst-inspect`, verify the registry path, then capture/verify the TS. See [[Troubleshooting]].

## References

See [[References-and-Source-Material|References and Source Material]] for normative standards, upstream GStreamer documentation and project source links.

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
