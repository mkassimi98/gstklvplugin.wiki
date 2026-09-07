# MPEG-TS Recording

## Python

```bash
python3 examples/ts/python/klv_recorder.py \
  --output examples/ts/recordings/capture.ts --count 50

python3 examples/ts/python/klv_video_reader.py \
  examples/ts/recordings/capture.ts --print-all
```

The Python reader paces metadata against playback.

## C++

```bash
./build-cmake/gstklv_ts_recorder \
  --output examples/ts/recordings/capture.ts --count 50

./build-cmake/gstklv_ts_reader \
  --input examples/ts/recordings/capture.ts --print-all
```

The C++ reader tolerates legacy `0x15` and current `0x06 + KLVA` captures and paces by PES PTS unless `--no-pace` is requested.

## Verify PMT

```bash
python3 tools/verify_ts_klv.py \
  examples/ts/recordings/capture.ts --list-all
```

## Reader note

Some raw demux/file paths can expose KLV without the full expected UL prefix. The repository readers contain restoration logic before feeding KLV into `klvmetadec`; study those examples when implementing a custom PES reader.



## Why record after `tspmtrewrite`

A recording intended for later interoperability testing should capture the **same TS that would have gone on the network**. Therefore the normal recording point is after `tspmtrewrite`, not directly after `mpegtsmux`.

That preserves:

- final PAT/PMT;
- KLV registration/metadata descriptors;
- actual stream types;
- video/KLV timestamps;
- transport continuity state.

## Offline validation advantages

A `.ts` file is ideal for separating deterministic metadata bugs from live-network issues. You can repeatedly inspect the same bytes with:

- the project verifier;
- the project Python reader;
- the C++ reader;
- external MPEG-TS analysers.

## Reader pacing

The repository readers support two distinct goals:

### Playback-like inspection

Pace KLV by PTS so console output follows video presentation.

### Fast metadata extraction

Disable pacing only when you intentionally want to scan the file as quickly as possible.

Do not compare a fast unpaced metadata dump visually against real-time video playback and call the result a synchronisation error.

## Legacy capture compatibility

The C++ reader can recognise legacy `0x15` captures as well as current `0x06 + KLVA` streams. This is useful for archives, but new generated streams should follow the current v1.0.2 signalling model.

## Archival metadata

For long-term recording, store alongside the TS:

- gstklvplugin release/tag;
- registry revision/hash;
- GStreamer version;
- pipeline configuration;
- relevant sensor/software version;
- capture UTC interval.

That turns a TS file into a reproducible engineering artefact rather than an anonymous binary.

## Why file recording is an important test path

A TS recording freezes the exact bytes that crossed the mux/signalling boundary. This makes it ideal for:

- PMT inspection;
- KLV byte-level validation;
- repeatable receiver regression tests;
- external-tool interoperability checks;
- comparing releases without live-network noise.

## What a healthy capture should contain

At minimum, inspect:

```text
PAT
PMT
video elementary-stream PID
KLV elementary-stream PID
KLVA registration descriptor
metadata descriptor 0x26
PES timestamps
ST 0601 UL / BER / checksum
```

Transport correctness and KLV correctness are separate. A valid PMT can point to invalid KLV; valid KLV can also be placed in a poorly signalled TS.

## Playback timing

The reader examples intentionally distinguish **playback-timed inspection** from **fast extraction**. Pacing metadata by PTS is useful when an operator is watching the corresponding video. `--no-pace` is useful for offline analysis where wall-clock playback is irrelevant.

## External inspection

The repository's own `verify_ts_klv.py` is the primary project-specific inspection tool. General MPEG-TS analyzers can complement it when checking continuity counters, PES structure, PCR/PTS and codec details.

## Archive/reproducibility recommendation

When using TS captures as regression evidence, record:

- project release/tag;
- exact sender command;
- GStreamer version;
- registry file hash;
- capture SHA-256;
- verifier output.

That turns a demo capture into a reproducible interoperability artifact.

## References

- [examples/ts/python/klv_recorder.py](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/ts/python/klv_recorder.py)
- [examples/ts/python/klv_video_reader.py](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/ts/python/klv_video_reader.py)
- [C++ TS examples](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/ts/cpp/)
- [tools/verify_ts_klv.py](https://github.com/mkassimi98/gstklvplugin/tree/main/tools/verify_ts_klv.py)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
