---
title: "deflate"
weight: 60
---

Pure-Go (`CGO=0`) implementation of the **DEFLATE** compressed data format
([RFC 1951](https://www.rfc-editor.org/rfc/rfc1951)) — both the encoder
(*deflate*) and the decoder (*inflate*). The DEFLATE bit stream is the payload
carried inside zlib (RFC 1950) and gzip (RFC 1952), and exactly what the
standard library's `compress/flate` reads and writes.
[Repository →](https://github.com/go-compressions/deflate)

`deflate` is **bidirectionally wire-compatible with `compress/flate`**, verified
by differential fuzzing: `flate.NewReader` decodes every stream our `Writer`
produces, and our `NewReader` decodes every stream `flate.NewWriter` produces —
both back to the original bytes.

## API {#api}

```go
import "github.com/go-compressions/deflate"

// Streaming.
var buf bytes.Buffer
w, _ := deflate.NewWriter(&buf, deflate.DefaultCompression)
w.Write(data)
w.Close()

r := deflate.NewReader(&buf)
out, _ := io.ReadAll(r)

// One-shot convenience helpers.
comp := deflate.Deflate(nil, src)          // src -> DEFLATE
orig, _ := deflate.Inflate(nil, comp)      // DEFLATE -> src

// A stream followed by more bytes (zlib's Adler-32): n = input bytes it occupied.
orig, n, err := deflate.InflatePrefix(nil, zlibBody, 64<<20)
```

`NewWriter` accepts `DefaultCompression`, `NoCompression` and the range
`BestSpeed`..`BestCompression` (`-1`, `0`, `1`..`9`), mirroring `compress/flate`.

### zlib (v0.4.0) {#zlib}

The subpackage `github.com/go-compressions/deflate/zlib` reads the zlib format
([RFC 1950](https://www.rfc-editor.org/rfc/rfc1950)) with the reading half of
`compress/zlib`'s API: `NewReader`, `NewReaderDict`, `Resetter`, `ErrChecksum`,
`ErrDictionary`, `ErrHeader`. A reader reused with `Reset` **allocates nothing per
stream**, whatever the source; the raw `deflate.NewReader` implements
`deflate.Resetter` the same way.

```go
zr, err := zlib.NewReader(src)
// ... read it, then for each next stream:
err = zr.(zlib.Resetter).Reset(next, nil)
```

A corrupt deflate stream fails with this module's sentinel errors
(`deflate.ErrHuffman`, `ErrDistance`, `ErrCodeLength`, `ErrStored`, `ErrHeader`),
not a `flate.CorruptInputError`: test them with `errors.Is`. One deliberate
difference from `compress/flate` and C zlib: a Huffman code reduced to a single
length-1 codeword is accepted by all three, but when the block later reads it with
the bit value 1, they stop with a corruption error while this package decodes the
lone symbol, as libdeflate does.

"Allocates nothing" is asserted by `testing.AllocsPerRun` with the garbage
collector held off; after a collection empties the internal `sync.Pool`, the
next stream may allocate once to refill it.

Since v0.5.0 every malformed-stream error also matches `deflate.ErrCorrupt` with
`errors.Is`, the zlib header and checksum errors included. A truncated stream
(`io.ErrUnexpectedEOF`), an error from the source, `ErrTooLarge` and
`zlib.ErrDictionary` do not.

### A smaller reader (v0.5.0) {#smaller-reader}

`NewReader` decodes through pooled buffers of about 370 KiB. A program that
accounts for its memory can choose the output chunk instead:

```go
r := deflate.NewReaderSize(src, 32<<10)
zr, err := zlib.NewReaderSize(src, 32<<10) // the zlib form also returns an error
need := deflate.ReaderFootprint(32 << 10)  // bytes of heap the reader holds
```

The chunk is clamped to `MinOutChunk` (4 KiB) .. `DefaultOutChunk` (256 KiB).
The buffers are the reader's own: `Reset` keeps them and allocates nothing.

| outChunk | `ReaderFootprint` | `zlib.ReaderFootprint` |
| --- | ---: | ---: |
| 4 KiB | 57344 | 57424 |
| 32 KiB | 98304 | 98384 |
| 256 KiB | 327680 | 327760 |

The figures are for 64-bit platforms and are checked against the measured heap
by the tests. They exclude the source, and two cases hold more: a bare
`io.ByteReader` (neither seekable nor lending a buffer with `Peek`) is decoded
by the bit-serial decoder, and the zlib reader wraps a source without
`ReadByte` in a 4 KiB `bufio.Reader`, which may read past the stream.

A small chunk costs speed on streams longer than the chunk. Decode time of
`NewReaderSize(r, 32<<10)` against `NewReader`, reusing one reader
(linux/amd64, Ryzen 9 7950X, one core, ABBA interleaved, n=12, as of
2026-12-24):

| input | 256 KiB (default) | 32 KiB | difference |
| --- | ---: | ---: | ---: |
| 4000 git-like objects (zlib) | 15.15 ms | 15.04 ms | no significant difference |
| 512 KiB text | 304.5 µs | 314.7 µs | +3.4 % |
| 512 KiB json | 138.5 µs | 151.1 µs | +9.1 % |
| 512 KiB binary | 319.9 µs | 329.0 µs | +2.8 % |
| 512 KiB repetitive | 49.87 µs | 57.29 µs | +14.9 % |

## How it works {#how-it-works}

**Whole-buffer decoder (v0.2.0).** `Inflate`, `InflateLimit` and `InflatePrefix`
follow libdeflate's design (11-bit literal/length and 8-bit offset tables, a
branchless 64-bit refill, word-copy matches). **Streaming decoder (v0.3.0).**
`NewReader` runs the same table decoder over a 64 KiB input window and a 32 KiB
history plus 256 KiB of output, resuming a block whenever it needs more input or the
output is full. A bare `io.ByteReader` source cannot be read ahead, so it keeps the
bit-serial count/symbol canonical-Huffman decoder (the zlib *puff* method). It handles all three block types — stored, fixed
Huffman and dynamic Huffman (including the code-length run-length alphabet) —
plus LZ77 back-reference copies over a 32 KiB sliding window, with every
malformed-input path (reserved block type, bad stored length, over-subscribed or
truncated codes, out-of-range distances) returning a typed error.

**Encoder.** A hash-chain match-finder (4-byte hash, per-level chain depth)
produces LZ77 tokens; match *extension* runs through the
[`matchlen`](https://github.com/go-simd/matchlen) SIMD common-prefix
kernel. Each block is emitted as whichever of **stored / fixed / dynamic** is
smallest, with length-limited (≤ 15-bit, ≤ 7-bit for the code-length alphabet)
Huffman codes generated so they are always *complete* — accepted by any RFC 1951
decoder without single-code special cases.

`deflate` pins [`go-simd/matchlen`](https://github.com/go-simd/matchlen)
v0.5.0, whose kernel uses SIMD where the target has it and a portable scalar
fallback elsewhere. As with the sibling [`lz4`]({{< relref "lz4.md" >}}), the kernel is
in the encoder's hot path, but end-to-end gains are bounded because encode time
is dominated by match-*finding* (hash chains), not match-*extension*.

## Performance {#performance}

Benchmarks are reproducible from committed, deterministically-generated corpora —
no external data:

```sh
go test -run=^$ -bench=. -benchmem
```

Encode numbers below are from an **Apple M4 Max** (`darwin/arm64`), Go 1.26.4, on
four 512 KiB corpora (2026-07-03). Throughput is MB/s (higher is better); *ratio* is
compressed ÷ original (lower is better).

### Encode (this package vs `compress/flate`) {#encode-this-package-vs-compressflate}

| corpus | level | ours MB/s | `flate` MB/s | ours vs `flate` | ratio ours | ratio `flate` |
|---|---|--:|--:|--:|--:|--:|
| text       | default | 18.2 | 16.9 | **1.08×** | 0.203  | 0.205  |
| text       | best    | 17.2 | 11.5 | **1.49×** | 0.203  | 0.202  |
| json       | default | 103  | 131  | 0.79×     | 0.105  | 0.100  |
| json       | best    | 97.7 | 45.6 | **2.14×** | 0.105  | 0.091  |
| binary     | default | 71.5 | 99.7 | 0.72×     | 0.834  | 0.835  |
| repetitive | default | 690  | 790  | 0.87×     | 0.0034 | 0.0030 |

### Decode (whole-buffer `Inflate`, v0.2.0, 2026-11-22) {#decode}

Apple M4 Max, single core, 128 KiB blocks, MB/s of output, decoding the same
streams (`l3` and `l9` are the levels that compressed them):

| corpus | ours | klauspost | libdeflate | zlib |
|---|--:|--:|--:|--:|
| synth-l3  | 1435 | 522 | 1714 | 1604 |
| synth-l9  | 1596 | 543 | 1414 | 1735 |
| gosrc-l3  | 1579 | 629 | 1692 | 1798 |
| gosrc-l9  | 2076 | 737 | 2120 | 2135 |
| binary-l3 | 665  | 251 | 704  | 700  |
| binary-l9 | 654  | 244 | 679  | 663  |

The streaming `NewReader` runs the same decoder since v0.3.0; its throughput is in
the next table (measured for v0.4.0). Exact allocation per full
read of a 512 KiB stream (4 MiB for `gosrc`), v0.2.0 against v0.3.0: `text` 390 KB /
39 allocs against 138 KB / 3, `json` 384 KB / 31 against 12 KB / 3, `binary` 373 KB /
19 against 12 KB / 3, `repetitive` 373 KB / 19 against 138 KB / 3, `gosrc` 569 KB /
251 against 138 KB / 3.

### Decode, many small streams (`zlib` and `NewReader` with `Reset`, v0.4.0, 2026-12-22) {#decode-small-streams}

The workload of a git pack reader: 4000 synthetic git objects (tens of bytes to a
few KiB, trees dominating), each decoded by one reader reset per stream. AMD Ryzen 9
7950X, one core (`-cpu 1`), six interleaved rounds:

| decoder | MiB/s | ms per 4000 streams | allocs per 4000 streams |
|---|--:|--:|--:|
| `zlib` (ours) | ~228 | 15.3 | 0 |
| C zlib 1.3.1 | ~213 | 16.4 | — |
| `compress/zlib` | ~116 | 30.1 | 31311 |
| `NewReader` (ours, raw deflate) | ~243 | 14.4 | 0 |
| `compress/flate` | ~120 | 29.1 | 27311 |

On large streams (512 KiB, same host, `NewReader` against `compress/flate`):
`text` 1.62 against 0.35 GiB/s, `json` 3.6 against 0.80–0.94, `binary` 1.53
against 0.62, `repetitive` **10.3 against 8.3–9.2 GiB/s (~1.15×)**. Our figures
were measured for v0.4.2
([deflate#28](https://github.com/go-compressions/deflate/pull/28)), the
`compress/flate` ones in earlier runs. v0.4.1 copies long matches with doubling
`copy()` calls: +53 % on `repetitive`, which was 0.72× `compress/flate` in
v0.4.0. v0.4.2 removes most bounds checks from the fast decode loop (its
condition already proves the margins; the loop now indexes fixed-size array
views): against v0.4.1, `text` −11 % time, `json` −8 %, `binary` −2.5 %,
`repetitive` unchanged, two interleaved rounds against a clean clone of the tag.

Reproduce: `go test -run=^$ -bench=SmallStreams -cpu 1 . ./zlib`
(`BenchmarkSmallStreams` in `reset_test.go` and `zlib/zlib_test.go`); add
`-tags zlibref` (cgo and the C zlib) for the C zlib column. The 512 KiB figures
come from `BenchmarkDecode` in `bench_test.go`.

## Honest verdict {#honest-verdict}

- **Encode is a mixed picture, not a blanket win.** Faster on `text` (1.08×
  default, **1.49× best**) and `json` at the best level (**2.14×**, because
  `flate`'s `BestCompression` pays for exhaustive lazy matching), at essentially
  equal ratio on `text`. **Slower on `binary` (0.72×), `repetitive` (0.87×) and
  `json` at the default level (0.79×)** — roughly parity-to-slightly-slower on a
  mixed corpus. It also **allocates far more per operation (~390–400 vs ~27)** —
  per-block frequency/code/token buffers, the clearest thing left to optimize.
- **Whole-buffer decode is fast.** Since v0.2.0
  `Inflate`, `InflateLimit` and `InflatePrefix` use a libdeflate-style decoder that
  runs at 2.5 to 3 times klauspost/compress and close to libdeflate and zlib
  (table above). The streaming `NewReader` and the `zlib` reader run about twice
  as fast as the standard library on small streams, slightly ahead of C zlib,
  with no allocation per stream; since v0.4.1 they are also ahead on highly
  repetitive data (~1.15×).

In short: **correctness-first and wire-compatible; competitive encode on text,
libdeflate-class whole-buffer decode, streaming decode about twice the standard
library's.** The encoder on `binary` and `json` at the default level is still
slower than `compress/flate`;
the value here is a clean, fully-tested, SIMD-`matchlen` DEFLATE that
interoperates with it exactly.

## Untrusted input {#untrusted-input}

As of v0.1.0 `NewReader` buffers a bounded amount whatever the stream says (a
block yields to `Read` every 64 KiB of undelivered output), and `Inflate` stops
at `DefaultMaxOutput` (1 GiB) with `ErrTooLarge`; `InflateLimit` sets another
ceiling. A caller that collects a reader with `io.ReadAll` should still cap it
with `io.LimitReader`: DEFLATE expands up to 1032:1.

## License {#license}

BSD-3-Clause.
