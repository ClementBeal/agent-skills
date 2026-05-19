---
name: binary-protocol-implementation
description: Implement, review, or optimize binary protocol code for audio/image codecs and communication formats (parser, encoder, decoder, frame/packet handling, bitstream logic). Use when working from complex binary specifications and when the task requires strict byte/bit-level documentation, maintainable clean architecture, and explicit performance rationale.
---

# Binary Protocol Implementation

## Execution Contract

Produce code and documentation together.
Keep behavior faithful to the specification first, then optimize with measurable intent.
Explain protocol structure in each touched file with concrete byte and bit layouts.

## Documentation Rules (Mandatory)

Write a protocol summary at the top of each core parser/encoder file.
Document field order, field width, endianness, flags, sentinel values, and CRC/checksum semantics.
Add one concrete section for frame or packet anatomy when relevant.

Use this byte-group format when the specification is described as grouped bytes:

```text
AAAA AABB
BBCC DDDD
```

Use this bit-precise format when the specification is described per bit:

```text
AAAAAAAA BBBBBBBB CCCCCCCC DDDDDDDD
```

Label each symbol block with semantic meaning immediately below the layout.
State valid ranges and invalid combinations.

Template to apply in source files:

```text
Protocol section: <name>
Bytes: <start..end>
Layout:
AAAAAAAA BBBBBBBB CCCCCCCC DDDDDDDD
Meaning:
- A: <field>, <bit width>, <endianness if multi-byte>
- B: <field>, ...
Constraints:
- <rule 1>
- <rule 2>
```

## Implementation Workflow

1. Read and restate the spec section before coding.
2. Build a field table (offset, size, meaning, constraints, default).
3. Define invariants and failure behavior (reject, clamp, recover, resync).
4. Implement minimal correct parsing/encoding path.
5. Add boundary tests and malformed-input tests.
6. Add performance changes only after correctness is locked.
7. Document each optimization and heuristic with rationale.

## Code Architecture Rules

Separate concerns:
- Bit/byte reader-writer primitives.
- Pure parse/encode logic.
- Validation and policy rules.
- I/O boundaries and buffering strategy.

Keep hot paths small and predictable.
Avoid hidden allocations in tight loops.
Prefer explicit names over short clever expressions.

## Performance Rules

Favor language primitives close to memory/CPU representation.
Example in Dart: prefer `Uint8List`, `ByteData`, and typed views over generic `List<int>`.
Use contiguous buffers and explicit offsets.
Avoid repeated bounds checks when safe batching is possible and documented.
Avoid conversions between representations unless required at API boundaries.

If adding a micro-optimization, include:
- what changed,
- why it is faster,
- tradeoff in readability,
- scope where it matters.

## Optimization and Heuristic Justification (Mandatory)

Never leave an optimization unexplained.
Place rationale in code comments near the optimized block and in commit or PR notes.

For heuristics (example: "cases above X are not useful"), always document:
- observed distribution or benchmark source,
- threshold value and unit,
- expected win (latency, throughput, memory),
- failure mode if the heuristic is wrong,
- override strategy.

Template:

```text
Heuristic: <name>
Rule: apply when <condition>, skip when <condition>
Reason: <measured or observed evidence>
Threshold choice: <why X>
Risk: <what can degrade>
Fallback: <how to disable or recover>
```

## Validation Checklist

Verify before delivery:
- Protocol mapping matches spec byte-for-byte and bit-for-bit.
- Endianness handling is explicit in code and docs.
- Error paths are deterministic and tested.
- Round-trip tests exist for encoder/decoder when applicable.
- Fuzz or malformed-input coverage exists for parser paths.
- Performance-sensitive paths avoid unnecessary allocations.
- Every optimization and heuristic has written rationale.
