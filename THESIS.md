# AFLNet as used in the thesis (Part A baseline)

This branch (`thesis-partA-v1`) is upstream AFLNet at commit
`96032f86d0005dfeeb41ea7b31103f1d1ff8f168` ("AFLNet extension (#141)", upstream
`master` on 3 Dec 2026), plus the commits listed below, one per change. The thesis
reports results for exactly this code. Compare with upstream:
`git diff 96032f86 thesis-partA-v1`; the list of changes: `git log 96032f86..thesis-partA-v1`.

Every change made to upstream AFLNet for the thesis is one commit on this branch and one row in the table below. A later change gets a new commit and a new row.

## Changes

| Commit | Change | Effect on fuzzing |
|---|---|---|
| `afl-clang-fast: drop -sanitizer-coverage-block-threshold=0 for LLVM 21` | LLVM 21 removed the option, so instrumentation failed to build | none (trace-pc-guard defaults) |
| `aflnet-replay: initialise the message code map` | the replay tool crashed on every MQTT response (same root cause as upstream PR #142) | none: replay tool only |
| `afl-fuzz: add send counters to fuzzer_stats` | `net_sends_total`, `bytes_sent_total`, `mqtt_frames_sent` | none: counters only |
| `MQTT: decode the variable-length remaining length in both parsers` | requests: one region per MQTT packet using the 1-4 byte remaining length (was one byte, so packets of 128 bytes or more merged the rest of the input into one region). Replies: every packet framed by its length, unlisted packets such as a forwarded PUBLISH skipped instead of hiding all later replies, no read past the buffer. **State definition unchanged** (reply first byte, same ten reply types) | **yes**: message regions and the observed state sequence, now as AFLNet intends |

## Build (as on the thesis server)

GCC 15 defaults to C23, which AFL 2.x's build probe rejects, so the core is built with an
older C dialect:

```
make afl-fuzz aflnet-replay CC="gcc -std=gnu11 -Wno-error=implicit-int -Wno-error=implicit-function-declaration -DTRUE=1 -DFALSE=0"
cd llvm_mode && make   # afl-clang-fast with Clang/LLVM 21 (for building the target)
```

The fuzzing options, the target builds and the full change record are kept in the thesis
repository (`parrot/KNOWLEDGE BASE/reference/Environment_Record.md`).
