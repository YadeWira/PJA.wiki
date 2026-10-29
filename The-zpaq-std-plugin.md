# The zpaq-std plugin

PJA also ships as a codec plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std), so JPEG and JPEG-LS
files inside a zpaq archive get PJA's compression. It is used through
zpaq-std's `-sat` (codecs for specific formats), on its plugin ABI 1.

## Installing

Each release has the plugin built for the same six platforms as the
command: `pja-VERSION-zpaqstd-plugin-PLATFORM` (`pja.so`, `pja.dylib` or
`pja.dll`). Put that file in zpaq-std's `codecs/` folder.
`pja-VERSION-zpaqstd.tar.gz` has the plugin's sources as zpaq-std vendors
them, with build instructions in its `VENDOR.md`.

## Five codecs in one file

zpaq-std tries them in this order:

| codec | takes |
|---|---|
| `pjax` | Huffman JPEGs that need stream version 6: 12 bits, a height in a DNL, a DRI with no restarts, or 256 KiB or more of JPEGs after the end (an MPO's or Ultra HDR's further images) |
| `pja` | every other JPEG, Huffman or arithmetic, EXIF thumbnails included |
| `pjall` | lossless JPEG (SOF3), 2 to 16 bits |
| `pjals` | JPEG-LS |
| `pjalsx` | JPEG-LS with subsampled components |

Each codec recognises its files by their bytes; zpaq-std decodes every
block before writing it.

## Any zpaq can extract the archive

Every block carries the codec's decoder written in ZPAQL, zpaq's own
decoding language, so a plain zpaq (7.15, zpaqfranz) extracts the files
without the plugin. Several files may share a block.

## Frozen codecs

An archive written today has to open forever, so each codec's stream and
ZPAQL never change under its name: `pja` and `pjals` are as 0.0.1 left
them, `pjax` as 0.0.3, `pjall` as 0.0.5, `pjalsx` as 0.0.6. New formats
come as new codecs.

Because of that, the plugin takes a little less than the `pja` command:
Photoshop's progressive JPEGs (handled by the command since 0.0.8) and
12-bit arithmetic-coded progressive JPEGs go through none of its codecs,
and zpaq-std compresses them its usual way.

## The ZPAQL decoders

They are compiled from `pas/plugin/zpaql/` with `tools/zpaql/` (Python,
build time only):

| codec | ZPAQL | covers |
|---|---|---|
| `pja` | 62,294 bytes | every JPEG PJA handles as of 0.0.1, Huffman or arithmetic, sequential or progressive |
| `pjals` | 55,989 bytes | every JPEG-LS file, with either of its two models |
| `pjax` | 57,709 bytes | the Huffman JPEGs of stream version 6 |
| `pjall` | 30,508 bytes | lossless JPEG, 2 to 16 bits, through JPEG-LS's samples model |
| `pjalsx` | 60,776 bytes | JPEG-LS whose components are of other sizes than the frame |

Their memory is sized for each block: the plugin tells zpaq-std how much
the decoder will need for that file (2 MB for a small one, 16 MB for a
photo of 200 KB, at most 256 MB).

Checked with zpaq-std's test build on Linux and on Windows 10 (64 and 32
bits): every block decoded by the ZPAQL as by the plugin, and every file
back without the plugin, plain zpaq 7.15 included
([doc/CODEC.md](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md)
has the sets).

## Building it

`pas/plugin/build.sh DIR` builds `pja.so`, `pja.dll` and, with `PPC386`
and `RTL386`, the 32-bit `pja.dll`.
