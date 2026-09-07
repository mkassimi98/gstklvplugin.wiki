# References and Source Material

This page is the curated bibliography used across the `gstklvplugin` Wiki. Links are intentionally **clean canonical links** without analytics or source-tracking query parameters.

> [!IMPORTANT]
> Normative standards take precedence over this Wiki and over repository explanatory documentation when assessing formal conformance.

## Project source of truth

- [gstklvplugin repository](https://github.com/mkassimi98/gstklvplugin)
- [v1.0.2 release](https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2)
- [README.md](https://github.com/mkassimi98/gstklvplugin/blob/main/README.md)
- [CHANGELOG.md](https://github.com/mkassimi98/gstklvplugin/blob/main/CHANGELOG.md)
- [meson.build](https://github.com/mkassimi98/gstklvplugin/blob/main/meson.build)
- [CMakeLists.txt](https://github.com/mkassimi98/gstklvplugin/blob/main/CMakeLists.txt)
- [data/stanag4609_tags.ini](https://github.com/mkassimi98/gstklvplugin/tree/main/data/stanag4609_tags.ini)
- [doc/index.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/index.md)
- [doc/standards.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/standards.md)
- [doc/klv_tags.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/klv_tags.md)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [doc/compliance_appendix.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/compliance_appendix.md)
- [doc/tests.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/tests.md)
- [doc/design_decisions.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/design_decisions.md)
- [doc/releasing.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/releasing.md)
- [doc/installation.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/installation.md)
- [doc/packaging.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/packaging.md)
- [doc/docker.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/docker.md)

## KLV and MISB standards

### SMPTE ST 336:2017

**Data Encoding Protocol Using Key-Length-Value**

- [Direct SMPTE PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)

Used for the KLV Key/Length/Value model, Universal Labels, Local Sets and BER Length encoding.

### MISB ST 0601.8

**UAS Datalink Local Set — 23 October 2014**

- [Public PDF copy](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [NGA Motion Imagery Standards Board](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)

Used as the project's explicit UAS Local Set baseline through Tags 1–95.

### MISB ST 1402

**MPEG-2 Transport of Compressed Motion Imagery and Metadata**

- [NGA/MISB PDF location](https://gwg.nga.mil/misb/docs/standards/ST1402.pdf)

Used as standards context for MPEG-TS metadata carriage/signalling. The Wiki clearly distinguishes this from the current GStreamer-specific `0x06 + KLVA` interoperability path.

### STANAG 4609 / MISP

- [NATO NSO — STANAG 4609 Edition 5](https://nso.nato.int/nso/nsdd/main/standards/stanag-details/9257/EN)
- [NISP — MISP-2019.1 reference record](https://nisp.nw3.dk/standard/nato-nnstd-misp-2019.1.html)
- [NGA MISB overview](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)

These are system/profile references, not proof that the standalone plugin is a fully conformant Motion Imagery system.

## GStreamer references

- [GStreamer main documentation](https://gstreamer.freedesktop.org/)
- [GstBuffer — PTS/DTS/buffer API](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [GstBaseTransform](https://gstreamer.freedesktop.org/documentation/base/gstbasetransform.html)
- [mpegtsmux](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GstBaseTsMux](https://gstreamer.freedesktop.org/documentation/mpegtsmux/GstBaseTsMux.html)
- [tsdemux](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)
- [tsparse](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsparse.html)
- [appsrc](https://gstreamer.freedesktop.org/documentation/app/appsrc.html)
- [appsink](https://gstreamer.freedesktop.org/documentation/app/appsink.html)
- [srtsrc](https://gstreamer.freedesktop.org/documentation/srt/srtsrc.html)
- [srtsink](https://gstreamer.freedesktop.org/documentation/srt/srtsink.html)
- [udpsrc](https://gstreamer.freedesktop.org/documentation/udp/udpsrc.html)
- [udpsink](https://gstreamer.freedesktop.org/documentation/udp/udpsink.html)
- [GStreamer check framework](https://gstreamer.freedesktop.org/documentation/check/)
- [GstHarness](https://gstreamer.freedesktop.org/documentation/check/gstharness.html)
- [Plugin development guide](https://gstreamer.freedesktop.org/documentation/plugin-development/)

## Build, packaging and deployment

- [Meson](https://mesonbuild.com/)
- [Meson `devenv`](https://mesonbuild.com/Commands.html#devenv)
- [CMake documentation](https://cmake.org/cmake/help/latest/)
- [Debian packaging system overview](https://www.debian.org/doc/manuals/debian-handbook/debian-packaging-system.en.html)
- [Docker Engine](https://docs.docker.com/engine/)
- [Docker networking](https://docs.docker.com/engine/network/)

## GitHub Wiki / Mermaid

- [GitHub — Creating diagrams with Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

This is why architecture/flow diagrams in the Wiki are written as fenced `mermaid` blocks instead of pre-rendered PNGs.

## Additional KLV transport reference

- [RFC 6597 — RTP Payload Format for SMPTE 336M Encoded Data](https://www.rfc-editor.org/rfc/rfc6597.html)

The repository's main path is MPEG-TS, but RFC 6597 is useful background showing that KLV itself is transport-independent.

## Link maintenance policy

When a standards organisation changes a URL:

1. keep the document title/revision explicit in the Wiki;
2. update the link without changing the declared project baseline;
3. prefer standards-body/official locations;
4. use a stable public archival copy when the original legacy host is no longer dependable;
5. never add marketing/source-tracking query parameters to reference links.

## Which reference should I use?

| Question | Best first reference |
|---|---|
| What is a KLV Key/Length/Value packet? | SMPTE ST 336:2017 |
| What does ST 0601 Tag N mean? | MISB ST 0601.8 + current INI registry |
| What bytes does the current plugin actually emit? | current source + tests |
| How does GStreamer interpret PTS/DTS? | upstream `GstBuffer` docs |
| What KLV caps does `mpegtsmux` accept? | upstream `mpegtsmux` docs |
| Why does the project use `0x06 + KLVA`? | project usage/compliance docs + current source |
| Is the full system MISB/STANAG conformant? | applicable MISP + NGA conformance material |

## Version-pinning policy for references

Standards references on a version-specific Wiki page should identify the revision/date, not merely say "the standard". Upstream GStreamer documentation is intentionally linked to canonical current documentation because the project declares a minimum version rather than vendoring a fixed GStreamer manual.

## Public-access note

Some government/NATO standards portals can require account access, session state or may move legacy files. Where a stable official record and a separate stable public PDF copy exist, this bibliography may list both while keeping the exact document title/revision explicit.
