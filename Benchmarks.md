# Benchmarks

PJA 0.5.1 against other lossless JPEG compressors, file by file, and inside
archivers against an archiver that recompresses JPEG itself.

## Against other compressors

One file at a time: [packJPG](https://github.com/YadeWira/packJPG) 5.0g and
JPEG XL's lossless transcoding of a JPEG (`cjxl`/`djxl` 0.11.2), which both
give the JPEG back byte for byte too, against `pja` 0.5.1. Measured on
30/10/2026 ([how](#how-it-was-measured)): each set's whole output against its input, every
file decompressed and compared with the original; a file a tool does not
take, or that does not come back the same, counts at its own size.

| set | files | size | packJPG 5.0g | JPEG XL | PJA 0.5.1 |
|---|---|---|---|---|---|
| photos (Huffman JPEG) | 151 | 78.4 MB | 76.62% | 79.80% | **72.60%** |
| corpus of JPEGs of every kind | 78 | 33.0 MB | 77.23% (takes 65) | 86.03% (takes 56) | **70.39%** |
| MPO (stereo pairs) | 6 | 41.0 MB | 86.54% | takes none | **73.38%** |
| arithmetic-coded JPEG | 244 | 6.7 MB | 78.52% | takes none | **74.59%** |
| generated JPEGs | 640 | 18.3 MB | 77.48% | 85.35% (takes 528) | **73.72%** |
| 12-bit JPEG | 10 | 83 KB | takes none | takes none | **88.14%** |
| lossless JPEG | 36 | 390 KB | takes none | takes none | **96.04%** |

And how fast, on the 151 photos (two Xeon E5-2697A v4, 64 threads, with
other work running). "8 at once": `pja -th 8`; the others, 8 processes of
one file each. PJA and packJPG verify what they write; `cjxl` does not.

| | packJPG 5.0g | JPEG XL | PJA 0.5.1 |
|---|---|---|---|
| compress, 1 thread | 73.7 s | **28.7 s** | 76.8 s |
| decompress, 1 thread | 38.6 s | **11.2 s** | 38.0 s |
| compress, 8 at once | 11.3 s | **4.1 s** | 10.0 s |
| decompress, 8 at once | 5.3 s | **1.5 s** | 5.1 s |

PJA is the smallest on every set and the only one that takes every file:
5.5% smaller than packJPG on photos, at the same speed, and 9.9% smaller
than JPEG XL, which is 2.5 to 3.5 times faster but takes no arithmetic,
12-bit or lossless JPEG nor MPO.

## Against archivers

One archive per set, 8 threads, on 30/10/2026; every file extracted and
compared, and every one came back. Times are to write the archive / to
extract it.

- **7-Zip + PJA**: 7-Zip 25.01 with PJA 0.5.1's plugin, `7z a -mmt=8
  -m0=PJA -m1=LZMA2` ([[Library and 7-Zip|Library-and-7-Zip]]).
- **zpaq-std + PJA**: [zpaq-std](https://github.com/YadeWira/zpaq-std)
  2.0.0 with the PJA 0.5.1 plugin it ships, `zpaq-std a set.zpaq FILES
  -sa -t8`; its z codecs put the PJA streams of a block's files through an
  LZ77 that reaches back into the files before.
- **Aqueous**: [Aqueous](https://github.com/lifthrasiir/aqueous) (`aqr`,
  commit `30f9a4e`), `aqr -c -T 8 -l high`.
- For reference, 7-Zip (`7z a -mmt=8`, LZMA2) and zpaq-std (`-t8`, its
  default method) without PJA.

| set | 7-Zip + PJA | zpaq-std + PJA | Aqueous | 7-Zip | zpaq-std |
|---|---|---|---|---|---|
| photos (151) | **72.57%**, 10.4 / 5.2 s | 75.25%, 23.8 / 8.3 s | 80.46%, 2.2 / 0.7 s | 97.04%, 7.4 / 1.1 s | 97.84%, 0.7 / 0.4 s |
| corpus (78) | **66.86%**, 8.6 / 3.9 s | 70.79%, 11.8 / 6.1 s | 71.98%, 1.5 / 0.3 s | 82.24%, 2.8 / 0.4 s | 85.28%, 0.4 / 0.3 s |
| MPO (6) | **73.39%**, 5.0 / 2.5 s | 74.53%, 19.3 / 6.0 s | 78.95%, 1.1 / 0.4 s | 99.57%, 3.8 / 0.9 s | 100.07%, 0.3 / 0.2 s |
| arithmetic-coded (244) | **17.25%**, 1.8 / 0.8 s | 18.72%, 5.6 / 1.0 s | 85.73%, 0.2 / 0.0 s | 74.49%, 0.5 / 0.1 s | 75.43%, 0.1 / 0.1 s |
| generated (640) | **16.40%**, 3.0 / 1.5 s | 17.41%, 9.3 / 2.2 s | 33.99%, 0.6 / 0.3 s | 62.85%, 1.2 / 0.4 s | 67.22%, 0.4 / 0.3 s |
| 12-bit (10) | **58.28%**, 0.2 / 0.2 s | 113.85%¹, 0.3 / 0.0 s | 92.62%, 0.0 / 0.0 s | 90.38%, 0.0 / 0.0 s | 99.88%, 0.0 / 0.0 s |
| lossless JPEG (36) | 27.37%, 0.2 / 0.2 s | **25.98%**, 0.4 / 0.2 s | 96.62%, 0.0 / 0.0 s | 95.64%, 0.0 / 0.0 s | 98.69%, 0.0 / 0.0 s |

¹ zpaq-std 2.0.0 puts the 57 KB decoder of the pjax codec into a block of
83 KB of small files; it has been told.

7-Zip + PJA is smaller than Aqueous on every set, and the smallest of all
on every set but the lossless one; zpaq-std + PJA is smaller than Aqueous
on all but the 12-bit one. On the arithmetic-coded and generated sets,
whose files are variants of a few images, both keep each image about
once: 16 to 19% of the input, where Aqueous writes 34 to 86%. zpaq-std +
PJA is 1 to 4 points behind 7-Zip + PJA, 1.4 to 4 times slower to write
and 1.3 to 2.4 times to extract: its plugin writes the stream PJA's ZPAQL
decoder reads (version 5, about 1.6 times slower than the command's), so
that any zpaq can extract the archive without the plugin. Aqueous is 4 to
10 times faster than either.

## How it was measured

- **The sets.** Photos: 151 camera JPEGs. Corpus: the 78 JPEGs of a
  public corpus of sample files, of every kind and encoder. MPO: 6 MPO
  files (stereo pairs). 244 arithmetic-coded JPEGs; 640 JPEGs made from 12
  small images by several encoders and settings (sizes, subsampling,
  quality, progressive, restarts); 10 12-bit JPEGs (2 from the corpus, 8
  made with libjpeg-turbo); 36 synthetic lossless JPEGs.
- **Every file back.** Each tool's output was decompressed and compared
  byte for byte with the original: every file came back with every tool (a file a compressor did not take counts at its own size).
- **The commands.** packJPG: `packJPG a -np -o -ver -th1` (the `-ver`
  check), `packJPG x`. JPEG XL: `cjxl --lossless_jpeg=1 --num_threads=1`,
  `djxl --num_threads=1` back to the JPEG. PJA: `pja a -th N` (it verifies
  by default), `pja x -th N`. Archivers: as listed above, `x` (or `aqr -d
  -T 8 -o DIR`) to extract, and every file compared.
- **Not compared:** JPEG-LS, which none of the others takes (PJA: 84.4% on
  16 JPEG-LS photos), and other formats.

The scripts are `vs3.py` (compressors) and `arch5.sh` (archivers) in the
author's lab; the codec's own measurements,
and everything tried along the way, are in
[doc/CODEC.md](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md).
