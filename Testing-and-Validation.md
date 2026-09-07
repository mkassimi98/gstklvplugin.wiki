# Testing and Validation

The project uses Meson + gst-check/GstHarness + Meson-owned smoke tests.

## Layout

```text
tests/
  check/
    elements/
    libs/
  smoke/
```

Element suites cover all four plugin elements. Utility suites cover KLV helpers and TS PSI. Smoke tests cover Python TS round trip, UDP loopback, staged-install discovery and optional C++ TS round trip.

## Run

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
```

## Typical suites

| Suite | Focus |
|---|---|
| `elements/test_klvmetaenc` | UL, checksum TLV, large integers, raw tags |
| `elements/test_klvmetadec` | UL validation, JSON recovery, PTS/DTS |
| `elements/test_klvframeinject` | dual outputs, passthrough, per-frame KLV |
| `elements/test_tspmtrewrite` | `0x06 + KLVA`, descriptor serialization |
| `libs/test_klv_utils` | BER, BCC, scaling, registry, JSON |
| `libs/test_ts_psi` | PAT/PMT/PSI/CRC |
| smoke tests | TS/UDP/staged install/C++ |

## Compliance evidence

```bash
./scripts/check_all.sh
GST_PLUGIN_PATH=build/src python3 examples/test_95_tags.py
python3 tools/verify_ts_klv.py capture.ts --list-all
```

Passing tests are not formal MISB/STANAG system certification.

## Testing pyramid

```mermaid
flowchart TD
    HELP["KLV / TS helper tests"] --> ELEM["Element contract tests"]
    ELEM --> SMOKE["In-process / example smoke tests"]
    SMOKE --> INSTALL["Staged-install discovery"]
    INSTALL --> SYSTEM["External/system interoperability testing"]

    classDef unit fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef integration fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef system fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class HELP,ELEM unit;
    class SMOKE,INSTALL integration;
    class SYSTEM system;
```

The repository automates the first four levels. External equipment/network/profile conformance remains a separate system-test responsibility.

## Standards-sensitive regression targets

High-value regression tests include:

- exact 16-byte UL;
- BER threshold transitions;
- large 64-bit timestamps;
- signed/unsigned range endpoints;
- corrected v1.0.2 tag definitions;
- raw-byte round trips;
- checksum coverage/value;
- PMT descriptors and CRC;
- video/KLV PTS/DTS equality;
- plugin discovery from a clean registry.

## Test data philosophy

Prefer small targeted vectors whose expected bytes/values are independently understandable. Large end-to-end examples are useful, but they should not be the only evidence for a low-level standard rule.

## Negative testing

A robust suite should include malformed inputs:

- invalid UL;
- truncated BER;
- declared Value past buffer end;
- malformed JSON;
- invalid raw encoding;
- checksum mismatch;
- oversized PMT;
- missing plugin registry.

## CI recommendation

A strong CI pipeline can run:

```bash
./scripts/check_all.sh
./packaging/deb/build_deb.sh --run-checks
```

then install/stage the result and run a clean-registry `gst-inspect` smoke.

## Suggested test layers for future changes

| Change | Minimum tests to add/update |
|---|---|
| tag registry correction | KLV utils + encode/decode round trip + example expectations |
| BER/checksum helper | focused utility vectors + malformed input cases |
| `klvframeinject` timing | multi-pad pipeline test asserting PTS/DTS |
| PMT signalling | PSI unit vectors + captured-TS smoke verification |
| packaging/install | staged install with clean `GST_REGISTRY` |
| receiver pacing | integration test or reproducible manual test procedure |

## Golden byte vectors

Standards-sensitive encoding is strongest when tests include known expected bytes rather than only encode→decode round trips. A round trip can pass even if encoder and decoder share the same wrong assumption.

Useful golden vectors include:

- complete 16-byte UL;
- BER thresholds 127/128/255/256;
- known BCC checksum vectors;
- minimum/maximum mapped numeric values;
- PMT descriptor bytes;
- large uint64 timestamps.

## Clean-environment testing

The staged-install smoke is particularly valuable because it catches failures hidden by the developer's source-tree environment: wrong install path, missing registry, stale plugin cache or missing runtime dependency.

## Test-reporting recommendation

For release evidence, retain the exact commands, Meson summary, GStreamer version and package hash. A simple "tests passed" statement is less useful when reproducing interoperability issues months later.

## References

- [doc/tests.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/tests.md)
- [gst-check suites](https://github.com/mkassimi98/gstklvplugin/tree/main/tests/check/)
- [Smoke tests](https://github.com/mkassimi98/gstklvplugin/tree/main/tests/smoke/)
- [GStreamer check framework](https://gstreamer.freedesktop.org/documentation/check/)
- [GstHarness](https://gstreamer.freedesktop.org/documentation/check/gstharness.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
