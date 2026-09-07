# Troubleshooting

```mermaid
flowchart TD
    START(["Symptom"]) --> LOAD{"Plugin visible?"}
    LOAD -->|No| REG["Discovery / registry"]
    LOAD -->|Yes| DATA{"Tags correct?"}
    DATA -->|No| INI["KLV_TAGS_INI / JSON contract"]
    DATA -->|Yes| TS{"KLV at receiver?"}
    TS -->|No| PMT["Mux / PMT / tsdemux"]
    TS -->|Yes| SYNC{"Timing correct?"}
    SYNC -->|No| TIME["PTS/DTS / sink sync / pacing"]
    SYNC -->|Yes| OK(["Pipeline healthy"])

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef error fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START start;
    class LOAD,DATA,TS,SYNC decision;
    class REG,INI,PMT,TIME error;
    class OK success;
```

## Plugin not visible

```bash
gst-inspect-1.0 --plugin klvplugin
gst-inspect-1.0 -b
```

```bash
GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6 \
  gst-inspect-1.0 --plugin klvplugin

ldd build/src/gstklvplugin.so
```

Use a clean registry when debugging stale blacklist state.

## Tags wrong/missing

Check `KLV_TAGS_INI`, numeric string keys, byte prefixes, and that `tags-json` is used instead of fallback mode.

## KLV missing at receiver

Check injector KLV branch, parsed KLV caps, `tspmtrewrite` placement, PMT verification and `tsdemux` dynamic-pad routing.

## Video missing while KLV works

Verify example tuning (`alignment=7`, SRT `blocksize=1316 latency=125`) and use an explicit parser/decoder.

## Timing drift

Keep video and metadata outputs clocked consistently; avoid asymmetric leaky queues and unpaced file-reader mode.

## Checksum/time warnings

See [[Standards-and-Compliance|Standards and Compliance]] for current v1.0.2 checksum and system-time caveats.



## Troubleshoot by layer, not by symptom alone

"Metadata missing" can mean at least five different things:

1. metadata was never encoded;
2. KLV exists but was not muxed;
3. PMT does not identify the KLV stream;
4. `tsdemux` did not expose/link the pad;
5. JSON was decoded but the output sink/application did not consume it.

Use probes/inspection at each boundary rather than changing several pipeline parameters at once.

## Diagnostic command set

### Plugin discovery

```bash
gst-inspect-1.0 --plugin klvplugin
gst-inspect-1.0 -b
```

### Registry

```bash
printf '%s
' "$KLV_TAGS_INI"
test -r "$KLV_TAGS_INI" && echo OK
```

### Pipeline debug

```bash
GST_DEBUG=3 your-command
```

### Plugin loader debug

```bash
GST_DEBUG=GST_PLUGIN_LOADING:6,gst_registry:6   gst-inspect-1.0 --plugin klvplugin
```

### TS structure

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

## Failure matrix

| Symptom | First checks |
|---|---|
| plugin absent | `GST_PLUGIN_PATH`, blacklist, `ldd` |
| only fallback tags | `tags-json` is empty or parse failed |
| high tags absent | registry path / ID range / raw representation |
| wrong physical value | registry type/range/units and source units |
| checksum warning | packet producer path and coverage |
| KLV PID absent | mux link and KLV caps |
| KLV PID present but not demuxed | PMT registration/descriptor and receiver |
| video only broken | parser/decoder/sink/network loss |
| console metadata early | sink `sync`, decode latency, queue policy |
| Tag 2 off by ×1,000,000 | seconds vs microseconds |

## Known source/documentation maintenance findings

This Wiki audit found repository items worth fixing separately:

- stale `PACKAGE_VERSION="1.0.1"` in `src/meson.build`;
- stale `1.0.1` package filenames in `doc/packaging.md`;
- `doc/design_decisions.md` D014 overstates GOnce use for tag-registry initialisation across all elements; current code clearly uses GOnce for injector regex caching, while other registry loading paths use their own locking/state.

These do not prevent the Wiki package from documenting the intended v1.0.2 baseline, but maintainers should clean them up.

## Triage artifacts to collect

Before changing the pipeline, capture:

```bash
gst-inspect-1.0 --version
gst-inspect-1.0 --plugin klvplugin
echo "$KLV_TAGS_INI"
sha256sum "$KLV_TAGS_INI"
```

For transport problems, save a short `.ts` capture and the output of:

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

This evidence usually distinguishes a source-code/registry problem from a network or receiver problem much faster than trial-and-error pipeline edits.

## Debug categories

Use focused `GST_DEBUG` categories when the global level becomes too noisy. Plugin-loading problems and MPEG-TS demux problems need different logs; dumping every GStreamer category at maximum level can hide the useful signal.

## Reproduce locally first

If a remote SRT/UDP deployment fails, reproduce with:

1. local file recording;
2. local loopback transport;
3. same-host sender/receiver;
4. only then the real network.

Each step removes one failure domain.

## Do not mask standards errors

Avoid making a warning disappear by relaxing parsing or deleting descriptors without understanding the original cause. In particular, checksum warnings, unexpected ULs and PMT mismatches indicate different layers and should be investigated independently.

## References

- [doc/installation.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/installation.md)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [SECURITY.md](https://github.com/mkassimi98/gstklvplugin/blob/main/SECURITY.md)
- [GStreamer plugin development / loading context](https://gstreamer.freedesktop.org/documentation/plugin-development/)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
