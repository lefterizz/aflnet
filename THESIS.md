# AFLNet as used in the thesis (Part A baseline)

> **SUPERSEDED (15 Dec 2026): not used in the thesis.** This branch holds an earlier variant that also changed what
> a state is (reply type plus reason code). That was rejected for the baseline. The thesis baseline is branch
> `thesis-partA-v1`, tag `partA-campaign-v1` (commit `35a4c98`). Kept only as a record of what was tried. The
> statements below describe this old variant, not the thesis code.

This branch (`thesis-partA`) is upstream AFLNet at commit
`96032f86d0005dfeeb41ea7b31103f1d1ff8f168` ("AFLNet extension (#141)", upstream
`master` on 3 Dec 2026), plus the commits listed below, one per change. The thesis
reports results for exactly this code. Compare with upstream:
`git diff 96032f86 thesis-partA`.

## Changes

| Commit | Change | Effect on fuzzing |
|---|---|---|
| `afl-clang-fast: drop -sanitizer-coverage-block-threshold=0 for LLVM 21` | LLVM 21 removed the option, so instrumentation failed to build | none (trace-pc-guard defaults) |
| `aflnet-replay: initialise the message code map` | the replay tool crashed on every MQTT response (same root cause as upstream PR #142) | none: replay tool only |
| `afl-fuzz: add send counters to fuzzer_stats` | `net_sends_total`, `bytes_sent_total`, `mqtt_frames_sent` | none: counters only |
| `MQTT: fix request splitting and response parsing; reason-code states` | correct MQTT remaining-length decoding for requests and replies; all reply types recognised; no read past the buffer; a state is the reply type plus its result code | **yes**: AFLNet's message regions and state model |

## Build (as on the thesis server)

GCC 15 defaults to C23, which AFL 2.x's build probe rejects, so the core is built with an
older C dialect:

```
make afl-fuzz aflnet-replay CC="gcc -std=gnu11 -Wno-error=implicit-int -Wno-error=implicit-function-declaration -DTRUE=1 -DFALSE=0"
cd llvm_mode && make   # afl-clang-fast with Clang/LLVM 21 (for building the target)
```

The fuzzing options, the target builds and the full change record are kept in the thesis
repository (`parrot/KNOWLEDGE BASE/reference/Environment_Record.md`).
