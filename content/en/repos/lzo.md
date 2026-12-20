---
title: "lzo"
weight: 45
---

# lzo {#lzo}

A pure-Go **LZO1X** codec and **lzop (`.lzo`) container** reader and writer,
written from a published prose description of the byte stream: liblzo2 is
GPL-2.0 and this module is BSD-3-Clause, so no liblzo2 code was read, ported or
adapted. Since **v0.5.0** it compresses as well as decompresses.
**v0.5.1** reads lzop files up to 2.5× faster (2.5× on an executable, 2.3× on
Go sources, no change on stored blocks); the format and the API are
unchanged.
[Repository →](https://github.com/go-compressions/lzo)

## Compress {#compress}

```go
block := lzo.Compress(nil, src)                  // one raw LZO1X-1 block, appended to dst
back, err := lzo.Decompress(block, len(src))     // the decoder needs the uncompressed length
```

`Compress(dst, src []byte) []byte` is an LZO1X-1-style compressor: a single hash
probe, M2/M3/M4 matches and literal runs. Its blocks decode with `Decompress`,
`DecodeBlock` and `lzop -d`.

- **The output is valid, not byte-identical to liblzo2's.** The two encoders
  choose different matches, so compare by decoding, never by bytes.
- **`dst` and `src` must not overlap.** `Compress(buf[:0], buf)` corrupts the
  input while reading it.
- **`MaxCompressedLen(n)`** is the worst-case block size, `n + n/16 + 67`, or
  `-1` when that does not fit an `int`. Size a buffer with it once and
  `Compress` never reallocates.

**What v0.5.1 changed.** `Compress` hashes into a 12-bit table (16 KiB, which
stays in the L1 cache) instead of a 14-bit one, and skips through incompressible
data faster. Measured through the lzop `Writer`, in the library, on one core of
a Ryzen 9 7950X:

| input | v0.5.0 | v0.5.1 | speed | ratio |
|---|---|---|---|---|
| x86-64 executable, 17.3 MB | 52.7 ms | 43.8 ms | 1.20× | 1.834 → 1.838 |
| tar of Go sources | 63.9 ms | 62.5 ms | 1.02× | 3.879 → 3.809 (ratio 1.8 % lower: the output is larger) |

The output of `Compress` therefore **differs from v0.5.0's**, byte for byte. It is
still valid LZO1X and every decoder reads it, but do not compare or hash
compressed blocks across versions. On Go sources the writer is barely faster and
its output is slightly larger: the cost there is per match, not per byte.

## The lzop container {#writer}

```go
var out bytes.Buffer
w := lzo.NewWriter(&out)             // 256 KiB blocks
w.Write(data)
w.Close()                            // writes the end marker; a second Close returns the first one's error

w, err := lzo.NewWriterSize(&out, 64<<10) // another block size
```

`NewWriter` and `NewWriterSize` write the container `lzop(1)` reads, and the one
U-Boot reads for a uImage with `IH_COMP=lzo`. Each block carries an Adler-32 of its data, and a block that
does not shrink is stored.

**`DefaultBlockSize` is 256 KiB because `lzop -d` refuses larger blocks** (it
fails with "block size too small" at 262145 bytes). `NewWriterSize` accepts
sizes up to the reader's 64 MiB range, and returns `ErrBlockSize` outside it;
use a block above 256 KiB only for readers that are not lzop. Writing after
`Close` returns `ErrClosed`.

## An example {#example}

Compiled and run against v0.5.1:

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"log"

	"github.com/go-compressions/lzo"
)

func main() {
	src := bytes.Repeat([]byte("hello, lzo "), 1000)

	// One raw LZO1X block. dst and src must not overlap.
	block := lzo.Compress(nil, src)
	back, err := lzo.Decompress(block, len(src))
	if err != nil || !bytes.Equal(back, src) {
		log.Fatal("block round trip failed: ", err)
	}
	fmt.Println("block:", len(src), "->", len(block), "bytes; bound", lzo.MaxCompressedLen(len(src)))

	// An lzop (.lzo) container, 256 KiB blocks by default.
	var out bytes.Buffer
	w := lzo.NewWriter(&out)
	if _, err := w.Write(src); err != nil {
		log.Fatal(err)
	}
	if err := w.Close(); err != nil {
		log.Fatal(err)
	}
	r, err := lzo.NewReader(&out)
	if err != nil {
		log.Fatal(err)
	}
	got, err := io.ReadAll(r)
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("container round trip failed: ", err)
	}
	fmt.Println("lzop container round trip ok:", len(got), "bytes")
}
```

Output:

```text
block: 11000 -> 61 bytes; bound 11754
lzop container round trip ok: 11000 bytes
```

## Decoding {#decoding}

`DecodeBlock` (v0.4.0) decodes into your own buffer, at about 1.7× `liblzo2`
single-core **on text**; it is the LZO decoder
behind btrfs and squashfs.

**The lzop `Reader` uses it since v0.5.1.** Before, `NewReader` decoded every
block with the instrumented reference decoder, which is now kept only as the
test oracle. Every refusal is unchanged: the same corrupt, truncated, oversized
and checksum errors. Reading the streams the `Writer` produces
(`BenchmarkReader`, in the library, one core of a Ryzen 9 7950X, median of 5
interleaved rounds):

| input | v0.5.0 | v0.5.1 | speed |
|---|---|---|---|
| x86-64 executable, 17.3 MB | 30.3 ms (571 MB/s) | 12.2 ms (1415 MB/s) | 2.5× |
| Go sources | 42.6 ms (788 MB/s) | 18.4 ms (1824 MB/s) | 2.3× |
| random data (stored blocks) | 0.86 ms | 0.87 ms | no change |

These are times in the library, not process times. Decoding on arm64 was not
measured for the `Reader`.

Input-driven allocations are bounded, and each limit belongs to one API:

- `Decompress(src, n)`: `n` above `DefaultMaxOutput` (1 GiB) is `ErrTooLarge`,
  and `n` above 255 × `len(src)` (LZO1X's expansion limit) is `ErrCorrupt`,
  both before anything is allocated.
- `NewReader` has **no total cap** on a stream. It is bounded per block: a
  block above 64 MiB is `ErrHeader`, as is a block whose uncompressed length
  exceeds 255 × its compressed length, and the payload buffer grows with the
  bytes that actually arrive.

## Tests {#tests}

Every block is judged by this module's decoder and by `lzop -d` used as a black
box, and the distance and length limits of each M2/M3/M4 instruction are tested
directly. A fuzz target round-trips random input.

## License {#license}

BSD-3-Clause.
