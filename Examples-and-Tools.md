# Examples and Tools

The repository examples are intended as **reproducible integration references**, not only demonstrations.

## Example map

```text
examples/
├── test_95_tags.py
├── srt-pipelines/
│   ├── python/
│   └── cpp/
├── udp-pipelines/
│   ├── python/
│   └── cpp/
└── ts/
    ├── python/
    ├── cpp/
    └── recordings/
```

## Choose an example

```mermaid
flowchart TD
    START(["What do you want to validate?"])
    START --> LOCAL{"KLV only"}
    START --> LIVE{"Live network"}
    START --> FILE{"Recorded TS"}
    LOCAL --> TAGS["test_95_tags.py"]
    LIVE --> SRT["SRT sender / receiver"]
    LIVE --> UDP["UDP sender / receiver"]
    FILE --> REC["TS recorder / reader"]
    FILE --> VERIFY["verify_ts_klv.py"]

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef example fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    class START start;
    class LOCAL,LIVE,FILE decision;
    class TAGS,SRT,UDP,REC,VERIFY example;
```

## Full Tags 1–95 exercise

```bash
python3 examples/test_95_tags.py
```

This is the fastest functional check of the current registry-driven encode/decode path.

## SRT examples

Python and C++ implementations demonstrate the same topology and current SRT tuning. Start the receiver first. Prefer `--print-summary` for live visual inspection when available because full console output can add jitter.

See [[SRT-Streaming|SRT Streaming]].

## UDP examples

Use these to validate the same TS/KLV pipeline without SRT recovery/latency behaviour.

See [[UDP-Streaming|UDP Streaming]].

## File examples

The TS recorder/reader pair is the most reproducible way to investigate PMT, KLV bytes and playback timing.

See [[MPEG-TS-Recording|MPEG-TS Recording]].

## Inspection tools

### `verify_ts_klv.py`

Inspects PAT/PMT and identifies current `0x06 + KLVA` KLV signalling; it also tolerates legacy `0x15` captures.

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

### `capture_ts_from_srt.py`

Captures a short SRT transport stream to disk so signalling and KLV can be inspected independently of live receiver behaviour.

### `ts_pmt_rewrite.py`

Utility/reference code around PMT rewriting; useful when comparing offline transport transformations with the in-pipeline `tspmtrewrite` element.

## Reproducible example practice

When reporting a problem, include:

- example command;
- release/tag;
- GStreamer version;
- whether Python or C++ implementation was used;
- short TS capture when transport is involved;
- verifier output.

## Example matrix

| Workflow | Python | C++ | Network required | Best for |
|---|:---:|:---:|:---:|---|
| Tags 1–95 local exercise | ✅ | — | No | registry/encoding sanity |
| SRT live sender/receiver | ✅ | ✅ | Yes/loopback | live reliable transport |
| UDP live sender/receiver | ✅ | ✅ | Yes/loopback | simple TS transport |
| TS recorder/reader | ✅ | ✅ | No | reproducible byte-level analysis |
| PMT verifier | ✅ | — | No | signalling inspection |

## Common CLI behaviour

Use `--help` on the examples because exact options live with the current source. Common options include host/port, frame count, output path, print mode and video sink selection.

```bash
python3 examples/srt-pipelines/python/srt_sender_95tags.py --help
./build/gstklv_ts_reader --help
```

## Why both Python and C++ examples exist

The Python implementations are useful for rapid integration and readable GStreamer application structure. The C++ applications demonstrate the same architecture in a native compiled context and are particularly useful for projects embedding GStreamer into larger C++ systems.

The plugin's wire output should not depend on the application language when both applications provide equivalent metadata and timestamps.

## Tooling vs runtime

The Python tools are validation/inspection utilities. `gstklvplugin.so` does not shell out to them at runtime. That separation is intentional: deployment can use the native plugin without carrying development verification scripts, while CI can use the scripts for independent evidence.

## Capture-first debugging

For live failures, a short captured TS often saves time:

```bash
python3 tools/capture_ts_from_srt.py \
  --host 127.0.0.1 --port 5000 \
  --output capture.ts --duration 5

python3 tools/verify_ts_klv.py capture.ts --list-all
```

Once a capture is valid, receiver/network issues can be investigated independently from sender KLV/PMT construction.

## References

- [Repository examples](https://github.com/mkassimi98/gstklvplugin/tree/main/examples)
- [doc/examples.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/examples.md)
- [tools/](https://github.com/mkassimi98/gstklvplugin/tree/main/tools)
- [doc/95_tags.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/95_tags.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
