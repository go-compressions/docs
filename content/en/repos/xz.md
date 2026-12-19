---
title: "xz"
weight: 70
---

# xz {#xz}

[![CI](https://github.com/go-compressions/xz/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/xz/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

Pure-Go (`CGO=0`) **decoder** for `.xz`, raw **LZMA2** (7z, zip method 14) and
`.lzma` ("LZMA alone"), whose memory follows the decoded data and not the sizes
a header declares. It replaces the decode side of `github.com/ulikunitz/xz`:
the API has the same shape, so a consumer swaps the import path. Since
**v0.4.0** it also has an **encoder** for `.lzma` (see
[The `.lzma` encoder](#lzma-encoder)); there is no LZMA2 or `.xz` writer yet.
[Repository →](https://github.com/go-compressions/xz)

## Why {#why}

`ulikunitz/xz` v0.5.17 allocates every LZMA2 dictionary whole, from the block
header: `lzmafilter.go:75-77` takes `max(ReaderConfig.DictCap, header)` and
`lzma/buffer.go:23` does `make([]byte, size+1)` — up to 4 GiB per block from
about a hundred bytes, and no option bounds it. Here a block that declares a
dictionary of 1 GiB, 1.5 GiB or 4 GiB - 1 over 44 bytes of data allocates
22 672 bytes (`ulikunitz/xz`: 1 073 793 080 and 1 610 658 656 bytes for the
first two).

## API {#api}

```go
import (
    "github.com/go-compressions/xz"
    "github.com/go-compressions/xz/lzma"
)

r, err := xz.NewReader(file)                       // .xz, concatenated streams and padding
r, err := xz.ReaderConfig{MaxDictionary: 64 << 20, // ceiling, default 256 MiB
    SingleStream: true}.NewReader(file)

l, err := lzma.NewReader(file)                     // .lzma
l2, err := lzma.Reader2Config{DictCap: 8 << 20}.NewReader2(raw) // raw LZMA2, dictionary from the container
```

All readers stream; output is never buffered whole. Errors are typed and work
with `errors.Is`: `ErrCorrupt` (all malformed input; `ErrChecksum` and
`ErrTruncated` are also `ErrCorrupt`), `ErrTooLarge`, `ErrUnsupported`. Nothing
panics on input.

## The lazy window {#lazy-window}

The LZMA reference decoder (LZMA SDK `LzmaSpec.cpp`, public domain) allocates the
dictionary up front. This port starts the window at 16 KiB and doubles it as the
write position advances, wrapping only once it has reached the dictionary size.
The reference's own distance check is `dist <= Pos || IsFull`: before the window
is full every valid distance points into bytes already written, so the output is
exactly the reference's. Growth is checked only when the write position reaches
the end of the buffer, never per byte, and a growth that would pass
`MaxDictionary` returns `ErrTooLarge` before anything is allocated. The ceiling is
exact: data that fits decodes whatever dictionary the header declares, one byte
more is refused.

Block sizes and Index counts are validated against what arrives and never used to
size a buffer; the Index is checked with a running SHA-256 in constant memory.

## The `.lzma` encoder {#lzma-encoder}

Since v0.4.0, `lzma.NewWriter` writes the legacy `.lzma` ("LZMA alone") format,
which U-Boot reads for uImage `-C lzma`. It is a port of the liblzma 5.8.4
sources (0BSD), function by function: range encoder, the `hc3`, `hc4` and `bt4`
match finders, the fast and normal parsers, and the presets.

```go
w, err := lzma.NewWriter(out)                        // preset 6: lc=3 lp=0 pb=2, 8 MiB dictionary

cfg, err := lzma.PresetWriterConfig(9, true)         // preset 9e; the full config of a preset
cfg.DictSize = 1 << 20                               // override the preset's dictionary
cfg.LC, cfg.LP, cfg.PB = 0, 2, 0                     // lc/lp/pb as in xz --lzma1
w, err = lzma.NewWriterConfig(out, cfg)              // a writer with the adjusted config

_, err = w.Write(data)                               // may be called many times
err = w.Close()                                      // writes the end marker; does not close out
```

- **Presets 0 to 9, each with `Extreme`.** Presets 0 to 3 use the fast parser
  with a hash chain (`hc3`, `hc4`); 4 to 9 the normal parser with the binary
  tree `bt4`. The extreme variants of 0 to 3 (0e to 3e) switch to the normal
  parser with `bt4` too. A non-zero `DictSize` overrides the preset's
  dictionary.
- **A literal `WriterConfig{Preset: 9}` is refused** (`ErrWriterConfig`): it
  would silently mean lc=lp=pb=0. Build the config with `PresetWriterConfig` or
  `DefaultWriterConfig` and adjust it. Every out-of-range value is refused too,
  with the range checked before any conversion to 32 bits.
- **Byte-identical to `xz --format=lzma -T1`.** For the tested inputs the
  output is the same bytes as xz 5.8.4 writes: presets 0 to 9 and the extreme
  presets 0e, 3e, 6e and 9e, a set of non-default lc/lp/pb, and a 1.3 MiB input
  through a 4 KiB dictionary so that the window moves. The other extreme
  presets (1e, 2e, 4e, 5e, 7e, 8e) are not checked against xz. The check is
  `TestWriterGolden` (SHA-256 sums of the xz output, committed) and
  `TestWriterMatchesXZ` (runs `xz`, when it is installed).
- **Bounded.** `DictSize` is 4 KiB to 1.5 GiB. The encoder allocates a window of
  about 1.5 times the dictionary plus 512 KiB and the match-finder tables, in
  all about 7.75 to 11.63 times the dictionary size (97.5 MB at preset 6,
  705.7 MB at preset 9): a program that takes the dictionary size from
  untrusted input must lower it itself. A size whose tables do not fit is
  refused, not wrapped. `Write` hands the underlying writer pieces of about one
  window, and reports `io.ErrShortWrite` if the writer drops bytes.
- **Verification.** `FuzzWriterRoundTrip` (corpus committed) through the
  encoder and the decoder; the encoder is inside the 100 % coverage gate; the
  guards of the encoder were swept with mutation testing.

**What it does not do yet.** No LZMA2 encoder and no `.xz` container writer: they
are the next steps of
[issue #11](https://github.com/go-compressions/xz/issues/11) and will reuse the
same encoder. Only the match finders the presets name are implemented (hc3,
hc4, bt4). Encoder speed against `xz` has **not been measured**: no figure is
claimed.

## Container and filters {#filters}

Stream header and footer, block headers, Index, Stream Padding, concatenated
streams, checks None / CRC32 / CRC64 / SHA-256 (verified). Filters: LZMA2,
Delta, and the BCJ filters x86, PowerPC, IA-64, ARM, ARM Thumb, SPARC, ARM64 and
RISC-V — every filter squashfs XZ images can use. Unknown filters and reserved
check types are `ErrUnsupported`.

## Verification {#verification}

- Fixtures written by the `xz` command line tool (all checks, presets, wrapping
  window, lc/lp/pb, multi-block, all filters, `.lzma`), the 80 test files of XZ
  Utils (every good file decodes, every bad file is refused), and the output of
  `ulikunitz/xz`'s own writer.
- A symbol-level LZMA encoder in the tests reaches every decoder path, valid or
  not; truncation of every prefix; bit flips; bomb tests under `ulimit -v`.
- `FuzzXZ`, `FuzzLZMA`, `FuzzLZMA2`, differential against `ulikunitz/xz` where both
  decode: 6.83 M, 3.76 M and 5.96 M executions in 100 s each, no crasher.
- **100 % statement coverage**, gated on amd64, arm64, windows, 386 and — through
  test binaries under QEMU — riscv64, ppc64le, s390x and loong64.

## Performance {#performance}

Decode throughput against `ulikunitz/xz` and the C `xz -dc`, single core, is
measured by `go run ./internal/benchxz` on a 64 MiB corpus, in interleaved
rounds, and the tool refuses to run above a 1-minute load of 8. The v0.4.0
[README](https://github.com/go-compressions/xz/blob/v0.4.0/README.md#performance)
publishes the figures with their conditions (measured on v0.3.1, an Apple M4
Max, 1-minute load 5.6 to 5.8, 5 rounds): it states that the decoder is still
slower than the C reference, an open performance defect. Read the ratios there
rather than MB/s across runs; this page repeats no figure. The decoder was not
re-measured for v0.4.0, and the `.lzma` encoder against `xz --format=lzma -T1`
is not measured: no figure.

## License {#license}

BSD-3-Clause. Ported from public-domain (LZMA SDK) and 0BSD (XZ Utils) sources,
credited in the code.
