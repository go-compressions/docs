---
title: "bzip2"
weight: 47
---

# bzip2 {#bzip2}

The **encoder** Go's standard library does not have: `compress/bzip2` only
reads. Pure Go, `CGO_ENABLED=0`, builds for every target Go builds for. There is
no decoder here on purpose; use the standard library's.
**v0.2.1** compresses about 2 times faster than v0.2.0 on a Go binary and up to
6 times on repetitive input. The API and the format are unchanged.
[Repository →](https://github.com/go-compressions/bzip2)

## Write {#write}

```go
z, err := bzip2.NewWriterLevel(w, 9) // or bzip2.NewWriter(w) for the default level
io.Copy(z, src)
z.Close()                            // the stream is complete only after this returns
```

`NewWriterLevel(w, 1..9)` sets the **block size**, 100 KiB to 900 KiB. It is not an
effort setting: bzip2 does the same work either way, and a bigger block gives the
transform more to find redundancy in.

## An example {#example}

Compiled and run against v0.2.1 (`compress/bzip2` reads the stream back and
checks both checksums):

```go
package main

import (
	"bytes"
	"compress/bzip2"
	"fmt"
	"io"
	"log"

	zip "github.com/go-compressions/bzip2"
)

func main() {
	src := bytes.Repeat([]byte("the quick brown fox jumps over the lazy dog\n"), 5000)

	var out bytes.Buffer
	z, err := zip.NewWriterLevel(&out, 9) // level 9 = 900 KiB blocks
	if err != nil {
		log.Fatal(err)
	}
	if _, err := io.Copy(z, bytes.NewReader(src)); err != nil {
		log.Fatal(err)
	}
	if err := z.Close(); err != nil { // the stream is complete only after this returns
		log.Fatal(err)
	}
	n := out.Len()

	// compress/bzip2 only reads; it checks both checksums.
	got, err := io.ReadAll(bzip2.NewReader(&out))
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("round trip failed: ", err)
	}
	fmt.Println("bzip2:", len(src), "->", n, "bytes, read back by compress/bzip2")
}
```

Output:

```text
bzip2: 220000 -> 183 bytes, read back by compress/bzip2
```

## What v0.2.1 changed {#speed}

The block sort is now **linear-time**: SA-IS applied to the block's least
rotation, adapted from Go's `index/suffixarray` (BSD, see `LICENSE.go-sais`).
It replaces the prefix-doubling sort, which took 76 % of the
compression profile. No input is slow any more: eight MiB of one byte, of period 2, 7 or
255, or of a Fibonacci word, compress in 23 to 185 ms.

Compression time against v0.2.0 and against the reference `bzip2 -9` 1.0.8,
medians of 7 interleaved rounds on one core (CPUs 0 and 16, two hardware
threads) of an AMD Ryzen 9 7950X, Go 1.27.5, 1-minute load about 7. A second
copy of the new code, run as a control, stayed within 7 %. Times in ms:

| input | v0.2.0 | v0.2.1 | `bzip2 -9` | v0.2.0 / v0.2.1 | `bzip2 -9` / v0.2.1 |
|---|---|---|---|---|---|
| text, 100 KiB | 8.91 | 4.57 | 5.40 | 1.95 | 1.18 |
| Go binary, 23.6 MB | 2433 | 1195 | 1152 | 2.04 | 0.964 |
| text tar, 17.0 MB | 1566 | 514 | 1077 | 3.05 | 2.10 |
| random, 8 MiB | 696 | 520 | 557 | 1.34 | 1.07 |
| equal bytes, 8 MiB | 44.3 | 23.3 | 49.1 | 1.90 | 2.11 |
| period 2, 8 MiB | 742 | 141 | 891 | 5.24 | 6.30 |
| Fibonacci word, 8 MiB | 1089 | 183 | 1306 | 5.95 | 7.13 |

It is faster than `bzip2 -9` on every input above except the Go binary, where it
runs at 0.964 of its speed: still slightly slower, and reported as such. The
v0.2.1 release notes give 1.98 and 0.975 for the Go binary from an earlier run
that did not record its processor; the table above is a rerun that did.

## What it does not do {#limits}

**The faster encoder is not a smaller one.** The size gap to `bzip2 -9` is
unchanged by v0.2.1:

| input | size against `bzip2 -9` |
|---|---|
| Go binary, 23.6 MB | +2.8 % |
| text tar, 17.0 MB | +5.6 % |
| text, 100 KiB | +2.7 % |
| English-like text, 106 KB | **+13.9 %** (13 123 bytes where `bzip2 -9` writes 11 526) |
| random bytes | -0.14 % |

The reason is named rather than hidden: bzip2 may use up to **six** Huffman
tables per block and spends several passes choosing which group of fifty symbols
each codes best. This writer emits the **two** that the format requires as a
minimum, identical, with every selector choosing the first. Table selection is
the obvious next step; it costs time.

- **Memory.** Bytes allocated while compressing fall from 545 to 61 MiB on the Go
  binary and from 391 to 39 MiB on the tar. The sorter's buffers belong to the
  `Writer` and are reused from block to block, so they stay allocated as long as
  the `Writer` is reachable. The block buffer is `level * 100 KiB`, fixed by the
  level and never grown.
- **Output bytes.** The format is the same, and the output is byte-identical to
  v0.2.0 on all the inputs above. On some periodic blocks, the 24-bit origin
  pointer can name another, equal rotation: the compressed bytes then differ from
  v0.2.0, with the same length and the same decoded data. This matters only if
  you compare or hash compressed files across versions.
- **Reading** is the standard library's `compress/bzip2`, out of scope here.

## Tests {#tests}

Every archive the tests produce is read back by two decoders this project did not
write: `compress/bzip2`, and the reference `bzip2` binary under `bzip2 -t`, which
verifies rather than merely parses. The old prefix-doubling sort stays in the
tests as the oracle, and a fuzz target compares the two. 100 % statement
coverage.

## License {#license}

BSD-3-Clause. The SA-IS sources adapted from the Go standard library are
BSD-licensed too (`LICENSE.go-sais`).
