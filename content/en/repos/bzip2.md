---
title: "bzip2"
weight: 47
---

A bzip2 **encoder and decoder** in pure Go: `CGO_ENABLED=0`, for every target Go
builds for. The standard library's `compress/bzip2` only reads, on one core. This
package also writes, reads 1.6 to 1.9 times faster than it on one core, and uses
several cores in both directions.
[Repository →](https://github.com/go-compressions/bzip2)

## Write {#write}

```go
z, err := bzip2.NewWriterLevel(w, 9) // or bzip2.NewWriter(w) for the default level
io.Copy(z, src)
z.Close()                            // the stream is complete only after this returns
```

`NewWriterLevel(w, 1..9)` sets the **block size**, 100 KB to 900 KB. It is not an
effort setting: bzip2 does the same work either way, and a bigger block gives the
transform more to find redundancy in.

## Read {#read}

```go
r := bzip2.NewReader(src)
defer r.Close()
io.Copy(dst, r)
```

The reader checks the checksum of every block and of the stream. Streams written
one after the other are read as one, as `bzip2 -d` does. With `WithConcurrency(1)`,
a `Reader` reused through `Reset` allocates nothing per stream.

Invalid data is reported as a `StructuralError`, and a truncated stream as
`io.ErrUnexpectedEOF`. The `StructuralError` type belongs to **this** package:
`errors.As` with the type of `compress/bzip2` does not match it.

### Exactly one stream {#single-stream}

Since v0.5.0, `WithSingleStream()` accepts one stream and nothing after it:

```go
r := bzip2.NewReaderOptions(src, bzip2.WithSingleStream())
```

Whatever follows gives a `StructuralError`, « data after the end of the stream »,
once the bytes of the first stream have been returned. Use it for a format that
holds a single stream and whose other readers stop there. Otherwise your program
and those readers see different contents in the same file.

## Several cores {#cores}

```go
z, err := bzip2.NewWriterOptions(w, bzip2.WithLevel(9), bzip2.WithConcurrency(4))
r := bzip2.NewReaderOptions(src, bzip2.WithConcurrency(4))
```

The default is `runtime.GOMAXPROCS(0)`, capped at `MaxConcurrency` (64), and
`WithConcurrency(1)` is the serial path. The compressed bytes are the same
whatever the number. Call `Close` on a `Reader` you stop reading early: it ends
its goroutines.

More cores take more memory. For 24 MB of text at level 9, bytes allocated:

| cores | compress | decompress |
|---|---|---|
| 1 | 15.7 MB | 3.7 MB |
| 2 | 26.0 MB | 30.3 MB |
| 4 | 43.5 MB | 41.8 MB |
| 8 | 78.2 MB | 64.7 MB |

## An example {#example}

Compiled and run against v0.5.0:

```go
package main

import (
	"bytes"
	stdbzip2 "compress/bzip2"
	"fmt"
	"io"
	"log"

	"github.com/go-compressions/bzip2"
)

func main() {
	src := bytes.Repeat([]byte("the quick brown fox jumps over the lazy dog\n"), 5000)

	var out bytes.Buffer
	z, err := bzip2.NewWriterLevel(&out, 9) // level 9 = 900 KB blocks
	if err != nil {
		log.Fatal(err)
	}
	if _, err := z.Write(src); err != nil {
		log.Fatal(err)
	}
	if err := z.Close(); err != nil { // the stream is complete only after this returns
		log.Fatal(err)
	}
	one := out.Bytes()

	// The standard library reads it back, and so does this package.
	std, err := io.ReadAll(stdbzip2.NewReader(bytes.NewReader(one)))
	if err != nil || !bytes.Equal(std, src) {
		log.Fatal("compress/bzip2: ", err)
	}
	r := bzip2.NewReader(bytes.NewReader(one))
	defer r.Close()
	got, err := io.ReadAll(r)
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("bzip2: ", err)
	}
	fmt.Println(len(src), "->", len(one), "bytes, read back by both decoders")

	// Two streams, one after the other: appended by default, refused on request.
	two := append(bytes.Clone(one), one...)
	all := bzip2.NewReader(bytes.NewReader(two))
	defer all.Close()
	n, err := io.Copy(io.Discard, all)
	fmt.Println("default:", n, err)

	single := bzip2.NewReaderOptions(bytes.NewReader(two), bzip2.WithSingleStream())
	defer single.Close()
	n, err = io.Copy(io.Discard, single)
	fmt.Println("single stream:", n, err)
}
```

Output:

```text
220000 -> 209 bytes, read back by both decoders
default: 440000 <nil>
single stream: 220000 bzip2 data invalid: data after the end of the stream
```

## Speed {#speed}

All the figures below come from interleaved rounds with Go 1.27.5. The
decompression figures are medians.

**Decompression, one core** of an AMD Ryzen 9 7950X, in ms:

| input | `compress/bzip2` | this package | ratio |
|---|---|---|---|
| Go binary, 17.3 MB | 544 | 283 | 1.92 |
| text tar | 563 | 355 | 1.58 |

**Decompression, six cores** of the same processor, against the distribution's
`bzip2`, `lbzip2` 2.5 and `pbzip2` 1.1.13, in ms:

| input | this package | `bzip2` | `lbzip2` | `pbzip2` |
|---|---|---|---|---|
| Go binary | 57 | 448 | 75 | 439 |
| text tar | 73 | 492 | 89 | 472 |

**Compression, one core** of an AMD EPYC 7702, against `bzip2` 1.0.8, in ms:

| input | this package | `bzip2 -9` | `bzip2 -9` / this package |
|---|---|---|---|
| Go binary, 17.3 MB | 1410 | 1225 | **0.87** |
| text tar, 33.6 MB | 2072 | 3108 | 1.50 |
| random, 8 MiB | 895 | 982 | 1.10 |
| equal bytes | 71.5 | 159.5 | 2.23 |
| period 2 | 264 | 1605 | 6.07 |
| Fibonacci word | 332 | 2142 | 6.45 |

On the Go binary this encoder is slower than `bzip2 -9`, which is an open defect.
`lbzip2` compresses both files faster than this package: the text tar about 1.2
times on one core and 1.3 times on four, the Go binary about 1.2 and 1.55 times.
Those ratios were measured on the Ryzen before v0.3.1, and not since. The block
sort takes linear time on any input: it is SA-IS, adapted from Go's
`index/suffixarray`.

## Size {#size}

Since v0.3.1 each block uses two to six Huffman tables, as the reference does:

| input | this package | `bzip2 -9` | difference |
|---|---|---|---|
| Go binary, 17.3 MB | 6 423 718 | 6 422 514 | +0.02 % |
| text tar, 33.6 MB | 4 269 278 | 4 230 132 | +0.93 % |
| random bytes | | | -0.05 % |

## Differences from the other decoders {#limits}

- **Bytes after the last stream** that are not a stream are an error here.
  `bzip2 -dc` ignores them and exits 0.
- **An incomplete Huffman code** is decoded here. `bzip2` refuses it.
- **After a repeat count**, the previous byte is forgotten, as in the reference.
  `compress/bzip2` keeps it, so the two decode `AAAA`, a count of 0, then `AAAA`
  differently.
- **Memory.** One serial `Reader` holds `level * 400 KB`, the level being the one
  the stream declares.

## Tests {#tests}

What the encoder writes is read back by two decoders this project did not write:
`compress/bzip2`, and the reference `bzip2` binary under `bzip2 -t`. Fuzz targets
cover the round trip, the single-stream option, the parallel decoder against the
serial one, and the decoder against `compress/bzip2`, with a second, simple
decoder deciding when the two disagree. 100 % statement coverage.

## License {#license}

BSD-3-Clause. The SA-IS sources adapted from the Go standard library are
BSD-licensed too (`LICENSE.go-sais`).
