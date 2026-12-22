---
title: "go-compressions documentation"
linkTitle: "Home"
weight: 10
---

**Pure-Go byte-stream transformation primitives** — lossless compression codecs
and content-addressable hash functions, sitting at the same layer of the stack:
allocation-aware, zero-copy-friendly transforms that turn a byte stream into
another, smaller or fingerprinted, byte stream. **Six compression codecs
(LZ4, LZFSE/LZVN, DEFLATE, bzip2, xz, LZO), three hash functions (BLAKE3, EdonR, Skein), and
their reference CLIs.**

Everything here is **pure Go, `CGO_ENABLED=0`, multi-arch**. Codecs are
fuzz-tested against the upstream reference implementations they are
wire-compatible with; hashes are cross-checked against the official spec test
vectors. **100% statement coverage** is the bar on every module.

## Two concerns, one layer {#two-concerns-one-layer}

Despite the name, this org houses the broader family of byte-stream
transformation primitives — both lossless compression codecs **and**
content-addressable hash functions. They live together because they sit at the
same place in the stack: a content-addressable storage layer hashes its blobs
and compresses its bodies side by side, so it is natural to ship those
primitives side by side too. Different math, same engineering bar.

## The honesty policy {#the-honesty-policy}

The numbers on these pages are benchmarked, not hand-waved. Every page reports
the **honest headline** — the wins **and** the cases where this code trails the
state of the art. [`lz4`]({{< relref "repos/lz4.md" >}}) **beats `pierrec/lz4` on compression
ratio** on every corpus and now **decodes at parity** with `pierrec`'s arm64-asm
decoder, but it is **slower** on encode speed, and that is reported as such. [`blake3`]({{< relref "repos/blake3.md" >}}) is several times slower than a hand-written
AVX2 implementation on a single core in its pure-Go default, and openly says so.
The credibility is the honesty.

## Compression codecs {#compression-codecs}

| Package | Format | Honest headline |
| --- | --- | --- |
| [`lz4`]({{< relref "repos/lz4.md" >}}) | LZ4 block format | **beats `pierrec/lz4` on ratio** (text ≈4.6% smaller, binary ≈2.2%); **decodes at parity** with `pierrec`'s arm64-asm decoder (~1.0–1.4×, beating it on ooffice/sao); v0.5.1 `DecodeBlock` is allocation-free with an amd64/arm64 asm fast path, ahead of `liblz4` on arm64; **trails on encode speed** (~0.67–0.72× native arm64) — the encode gap is match-*finding*, not the SIMD match-extension kernel |
| [`bzip2`]({{< relref "repos/bzip2.md" >}}) | bzip2 **encoder** (the standard library only reads) | v0.2.1 compresses **2.04× faster than v0.2.0 on a Go binary and 3.05× on a text tar** (linear-time SA-IS block sort; one core of a Ryzen 9 7950X, Go 1.27.5), faster than `bzip2 -9` on every input measured except a Go binary (0.964 of its speed); **the output is not smaller**: +2.8 % on the binary, +5.6 % on the tar, +2.7 % on 100 KiB of text and **+13.9 % on 106 KB of English-like text**, against `bzip2 -9` (two Huffman tables per block, where bzip2 may use six) |
| [`lzo`]({{< relref "repos/lzo.md" >}}) | LZO1X block compressor and decoder + lzop (`.lzo`) container reader and writer | v0.5.1 reads lzop files **2.5× faster on an executable and 2.3× on Go sources** (30.3 to 12.2 ms and 42.6 to 18.4 ms, in library, Ryzen 9 7950X) and writes an executable 1.20× faster, with output about 1.8 % larger on Go sources; v0.5.0 adds `Compress` (LZO1X-1, valid but not byte-identical to `liblzo2`) and the lzop container `Writer`; v0.4.0 `DecodeBlock` is **about 1.7× `liblzo2` single-core on text**, the shared LZO decoder behind btrfs and squashfs |
| [`lzfse`]({{< relref "repos/lzfse.md" >}}) | Apple LZFSE + LZVN | byte-compatible with Apple's `liblzfse` (round-trips both ways); ratio within ~1–3% of Apple, **decode now within ~1.6–2.1×** of Apple's `-O3` C reference (was ~2–3×); auto-picks LZVN ≤ 4 KiB, LZFSE above; 100% coverage with no-panic fuzz on adversarial input |
| [`deflate`]({{< relref "repos/deflate.md" >}}) | DEFLATE (RFC 1951) | **bidirectionally wire-compatible with `compress/flate`** (each decodes the other's streams, differential-fuzzed); correctness-first — **competitive encode on text** (1.08× default, **1.49× best**) and json best (**2.14×**), **whole-buffer `Inflate` at 2.5 to 3 times klauspost/compress** (libdeflate-class), streaming `NewReader` and a `zlib` reader (v0.4.0) **about twice `compress/flate` / `compress/zlib` on small streams, 0 allocations per `Reset`**, and since v0.4.1 ahead on highly repetitive data too (~1.15×); match extension via `matchlen` SIMD |
| [`xz`]({{< relref "repos/xz.md" >}}) | `.xz`, raw LZMA2, `.lzma` (decoder); `.lzma` encoder since v0.4.0 | **memory follows the decoded data**, not the sizes a header declares: a block declaring a 1–4 GiB dictionary over 44 bytes allocates 22 672 bytes (`ulikunitz/xz`: ≈1 GiB and ≈1.6 GiB for the first two sizes); exact `MaxDictionary` ceiling (`ErrTooLarge`); all eight BCJ filters + Delta; the 80 XZ Utils test files pass; decode speed measured at v0.3.1 and published with its conditions in the [README](https://github.com/go-compressions/xz/blob/v0.4.0/README.md#performance) (still slower than `xz -dc`, an open performance defect); v0.4.0 adds the `.lzma` encoder (liblzma 5.8.4 port, presets 0–9 and extreme, **byte-identical to `xz --format=lzma`** on the tested inputs; no LZMA2 or `.xz` writer yet; encode speed **not measured**) |
| [`lzfsec`]({{< relref "repos/lzfsec.md" >}}) | LZFSE/LZVN CLI | cobra CLI over `lzfse` — `compress`/`decompress`, stdin/stdout by default, optional timing+ratio summary; pipe-safe |

## Content-addressable hashes {#content-addressable-hashes}

| Package | Algorithm | Honest headline |
| --- | --- | --- |
| [`blake3`]({{< relref "repos/blake3.md" >}}) | BLAKE3 (unkeyed) | pure-Go, verified vs official vectors; **multi-core one-shot** + precomputed message schedule; **default build is SIMD on all 6 arches** (`mix4` via [go-asmgen](https://github.com/go-asmgen/asmgen)); optional `archsimd` path. Honest: hand-written AVX2 (`lukechampine`) still faster on a single core |
| [`b3sum`]({{< relref "repos/b3sum.md" >}}) | BLAKE3 checksum CLI | reference-compatible `b3sum` (`<hex>  <name>`); `--check`, `--length`, `--no-names`; rides blake3's six-arch SIMD; ~1.5× end-to-end on a 1 GiB file vs the scalar build |
| [`edonr`]({{< relref "repos/edonr.md" >}}) | Edon-R′ 512 (unkeyed and ZFS keyed) | pure-Go, **clean-room** BSD-3 implementation from the published specification, checked against the OpenZFS oracle; multi-buffer SIMD and multi-core hashing are being added; measured numbers in the README |
| [`skein`]({{< relref "repos/skein.md" >}}) | Skein-512 (Skein 1.3), keyed | pure-Go port of the OpenZFS implementation, any output length, MAC key pre-processing; 1092 vectors generated from the OpenZFS C sources; measured numbers in the README |

The `matchlen` SIMD common-prefix primitive that powers [`lz4`]({{< relref "repos/lz4.md" >}})'s
match extension lives in the [go-simd](https://github.com/go-simd) family
([go-simd/matchlen](https://github.com/go-simd/matchlen), the dependency `lz4`
pins) — its kernel ships real SIMD on all six of Go's 64-bit SIMD targets (amd64, arm64,
riscv64, loong64, ppc64le, s390x). **ppc64le is now natively measured on real
POWER10 silicon** ([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4):
`lz4` encode runs **1.8× scalar** (1174 vs 644 MB/s) and **beats `pierrec/lz4`**
(1174 vs 1012 MB/s), with `blake3` `mix4` at **4.5× scalar**. **riscv64 is now
natively measured too** on a SpacemiT X60 (RVV 1.0, a low-power in-order core —
the only widely-available RVV silicon; GCC Compile Farm, Go 1.26.4): `lz4` encode
runs **1.45× scalar** (110 vs 76 MB/s) and **beats `pierrec/lz4`** (110 vs 83 MB/s,
~1.32×), with `blake3` `mix4` at **2.9× scalar**; an out-of-order RVV core would
likely do better. The s390x path stays
**qemu-validated for correctness** (bit-identical to scalar); its native throughput
is **pending an IBM Z runner** and is never quoted as a headline.

Beyond the six SIMD targets, every library (`lz4`, `lzfse`, `blake3` / `b3sum`)
also **builds and passes its tests bit-exact on a seventh architecture, ppc64
(big-endian)**, on real POWER9 silicon via the portable fallback path — proving
big-endian correctness distinct from the s390x vector kernel. **Six SIMD targets,
validated on seven architectures.**

Read the [methodology]({{< relref "methodology.md" >}}) for the wire-compat → fuzz →
real-hardware → 100%-coverage pipeline every repo follows.

Source lives under
[github.com/go-compressions](https://github.com/go-compressions).
