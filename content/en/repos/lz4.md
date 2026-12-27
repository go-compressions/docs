---
title: "lz4"
weight: 40
---

A clean pure-Go implementation of the **LZ4 block format** —
`CompressBlock` / `DecompressBlock` — wire-compatible with the reference and
cross-checked against `pierrec/lz4`, plus (v0.7.0) the standard **`.lz4` frame**
(`CompressFrame` / `DecompressFrame`). Blocks are mutually decodable with
`pierrec` in **both** directions, verified on arm64 and amd64.
[Repository →](https://github.com/go-compressions/lz4)

## API {#api}

```go
c := lz4.CompressBlock(src)
out, _ := lz4.DecompressBlock(c, len(src))
```

### Reusable compressor state {#compressor-state}

Before v0.6.0, `CompressBlock` used to allocate and zero a 256 KiB match table per call: 264,470 B
and 2 allocations for a 4 KiB block. It now borrows a reusable state from a pool
(1 allocation, the result). To own the state, or to compress into your own
buffer:

```go
c := lz4.NewCompressor()                 // one per goroutine
dst = c.AppendCompress(dst[:0], blk)     // 0 allocations when dst is big enough
out := c.Compress(blk)                   // or a fresh slice
```

As in liblz4's `LZ4_resetStream_fast`, the table is never cleared between blocks
(slots carry a generation offset) and, for inputs under 64 KiB, it is only as
wide as the input needs. Output for small inputs may differ from earlier
releases and decodes with every LZ4 decoder; it is checked against liblz4 1.11
(`go test -tags liblz4`, cgo) and fuzzed.

`DecodeBlock` (v0.5.1) is the allocation-free decoder: you pass the destination
buffer, an asm fast path runs on amd64 and arm64, and on arm64 it is ahead of
`liblz4`. It is the single LZ4 decoder used by
[go-filesystems/zfs](https://github.com/go-filesystems/zfs) and squashfs.

The compressor delegates LZ4's hot "count the matching bytes" inner loop
(`LZ4_count`) to [`go-simd/matchlen`](https://github.com/go-simd/matchlen)
(pinned at **v0.3.1**), whose SIMD common-prefix kernel makes match extension
fast. As of `go-simd/matchlen` **v0.3** that kernel ships SIMD on **all six** of Go's 64-bit SIMD targets —
amd64 (SSE2), arm64 (NEON), riscv64 (RVV), loong64 (LSX), ppc64le (VSX) and
s390x (vector facility). lz4 needs **no code change** to benefit: `MatchLen`
dispatches per-arch, so the bulk match runs vectorized on ppc64le and s390x too.
**ppc64le is now natively measured on real POWER10 silicon**
([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4): lz4 encode runs
**1.8× scalar** (1174 vs 644 MB/s) and **beats `pierrec/lz4`** (1174 vs 1012 MB/s).
**riscv64 is now natively measured too** on a SpacemiT X60 (RVV 1.0, a low-power
in-order core — the only widely-available RVV silicon; GCC Compile Farm, Go
1.26.4): encode runs **1.45× scalar** (110 vs 76 MB/s) and **beats `pierrec/lz4`**
(110 vs 83 MB/s, ~1.32×); an out-of-order RVV core would likely do better.
The s390x path stays qemu-validated — correct and bit-identical to scalar — with
native throughput pending an IBM Z runner.

Beyond the six SIMD targets, `lz4` also **builds and passes its tests bit-exact
on a seventh architecture, ppc64 (big-endian)**, on real POWER9 silicon via the
portable fallback path — six SIMD targets, validated on seven architectures.

## The compressor {#the-compressor}

The parse is a single-cell hash table keyed on a **6-byte sequence** (the
reference LZ4 / `pierrec` fast-mode hash, far better dispersed than a 4-byte
key). Each step probes three adjacent positions (`ip`, `ip+1`, `ip+2`) from one
8-byte load, inserting every position so later matches see more candidates, and
ramps its skip distance on incompressible spans. On a hit it applies **lazy
matching** — it peeks one byte ahead and, if `ip+1` yields a strictly longer
match, defers the current one — capped to short matches so the lookahead cost is
only paid where it can help. Match-length extension is delegated to `matchlen`'s
SIMD kernel.

LZ4 is the ideal `matchlen` consumer because it has **no entropy-coding stage** —
encode time is dominated by match-finding and extension, so a faster `MatchLen`
shows up end-to-end (unlike codecs whose time goes to FSE/Huffman).

## Performance {#performance}

Encoded as single LZ4 blocks, three representative corpora — two text (Project
Gutenberg `pg1661` Mark Twain, and the Twain corpus) and one binary (a kernel
`bzImage`) — `-count=8` medians, **native arm64 (Apple Silicon)**:

| corpus | this package | `pierrec/lz4` | speed vs `pierrec` | our size | `pierrec` size | size vs `pierrec` |
|---|---:|---:|---:|---:|---:|---:|
| text `pg1661` | 208 MB/s | 301 MB/s | 0.69× | **0.528** | 0.553 | **−4.6%** |
| text Twain | 205 MB/s | 285 MB/s | 0.72× | **0.548** | 0.575 | **−4.6%** |
| binary `bzImage` | 249 MB/s | 370 MB/s | 0.67× | **0.638** | 0.653 | **−2.2%** |

On the QEMU x86_64 lima VM (TCG, so absolutes are low and noisy) the encoder
lands at ≈0.5–0.7× `pierrec`'s throughput with the **same** size advantage — the
parse is deterministic, so sizes match arm64 exactly, and the compressed output
is byte-identical and decodes both ways with `pierrec`.

### Decode — at parity with the asm reference {#decode-at-parity-with-the-asm-reference}

After the decode hot loop was reshaped to `pierrec`'s pure-Go structure
(preallocated index-written buffer + two ≤16-byte fixed-copy shortcuts,
2026-06-24), real-file decode is now **1.9–5.0× faster** than the prior decoder,
and the gap to `pierrec`'s *hand-written arm64-assembly* decoder collapsed from
**3–6×** down to **~1.0–1.4×** — effective parity. We *beat* it on ooffice
(0.95×) and sao (0.83×) and stay within ~25% on the remaining Silesia text files;
against `pierrec`'s pure-Go decoder (`-tags noasm`) we are roughly **2× faster**,
so the residual is purely `pierrec`'s per-arch asm, not an algorithmic gap.

## Honest verdict {#honest-verdict}

This pass **beats `pierrec` on compression ratio** on every corpus (text ≈4.6%
smaller, binary ≈2.2% smaller) — the 6-byte hash, 3-position probe and lazy
matching are real wins, and they fixed the prior parse, which was actually 7–8%
*worse* than `pierrec` on text. On **decode** it now reaches **parity** with
`pierrec`'s arm64-asm decoder (~1.0–1.4×, beating it on ooffice and sao). It does
**not** beat `pierrec` on **encode speed**: `pierrec` stays ahead at ≈1.4× (we
are at ~0.67–0.72× native arm64). That encode gap is
the parse/table, not the kernel — `pierrec` uses a half-the-size 16-bit position
table (better cache footprint) and skips lazy matching in fast mode, trading a
little ratio for speed; we make the opposite trade. The SIMD `matchlen`
extension is correct and in use, but match extension is only ~10% of encode time
here — the bottleneck is match-*finding*.

## Standard LZ4 frame {#standard-frame}

Since v0.7.0, the package reads and writes the standard LZ4 frame (`.lz4`, magic
`0x184D2204`), the container `lz4(1)`, U-Boot (`uImage -C lz4`) and every LZ4
library read
([spec](https://github.com/lz4/lz4/blob/dev/doc/lz4_Frame_format.md)):

```go
f := lz4.CompressFrame(data)
f = lz4.CompressFrameOptions(data, lz4.FrameOptions{ContentChecksum: true})
out, err := lz4.DecompressFrame(f)             // up to 1 GiB
out, err = lz4.DecompressFrameLimit(f, 64<<20) // ErrTooLarge past 64 MiB

out, rest, err := lz4.DecompressOneFrame(f, 64<<20) // v0.8.0: the first frame only
```

`DecompressFrame` appends the content of every frame it finds. Some readers stop
after the first one, U-Boot among them. For a format that holds a single frame,
use `DecompressOneFrame` (v0.8.0): it returns the content of the first frame and
the bytes that follow, neither read nor counted against the limit. Refuse a
`rest` that is not empty to accept one frame and nothing else. A skippable frame
in first place is `ErrFrame`.

`CompressFrame` is deterministic and writes **independent** blocks of up to
4 MiB, the content size in the header, **no block or content checksum**, a
header checksum and an end mark; a block that does not shrink is stored. That is
exactly what U-Boot's `ulz4fn` accepts (it refuses linked blocks and reserved
bits). `FrameOptions{ContentChecksum, BlockChecksum}` turns the checksums on.
The consumer is `go-binfmt/fwimg`, which builds lz4-compressed uImage payloads
for U-Boot.

`DecompressFrame` also reads linked blocks, both checksums, concatenated and
skippable frames. It returns `ErrFrame` for a bad magic, header checksum or
reserved bits, a dictionary frame, a block past the declared maximum, a content
size that disagrees with the content, and truncation. A declared content size
never drives an allocation by itself: a `1<<62` header on a 20-byte frame
allocates nothing. The format is checked against `lz4(1)` in both directions
(every level, linked and independent blocks, every block size, all checksums),
against `pierrec/lz4`'s frame code and against XXH32 vectors, and fuzzed.

## Untrusted input {#untrusted-input}

As of v0.4.0 every size taken from the input is bounded before anything is
allocated from it. A block can expand 255:1, so `DecompressBlock` stops at
`DefaultMaxOutput` (1 GiB) with `ErrTooLarge`; `DecompressBlockLimit` sets
another ceiling; `DecompressFrameLimit` and `DecompressOneFrame` do the same for standard frames. Apple frames are bounded by `DefaultMaxBlock` (16 MiB), with
`DecompressAppleLimit` and `DecompressAppleStreamLimit` for other ceilings.

## License {#license}

BSD-3-Clause.
