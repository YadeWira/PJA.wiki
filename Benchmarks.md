# Benchmarks

PJA 0.4.0 (the same model as 0.1.0) against two other lossless JPEG recompressors that run from the
command line:

- [packJPG](https://github.com/YadeWira/packJPG) 5.0g, the reworked
  packJPG PJA started as a successor of. One file at a time, one thread.
- [Aqueous](https://github.com/lifthrasiir/aqueous) (`aqr`, commit
  `3d37dae` of 29/10/2026, built with `cargo build -r -p aqr`), an
  archiver that recompresses about twenty formats, JPEG among them. Its
  default level (`mid`); `-l high` came out the same within 0.2%.

## Size

Each set's whole output against its input; a file a tool does not take
counts at its own size:

| set | files | size | packJPG | Aqueous | PJA 0.4.0 |
|---|---|---|---|---|---|
| photos (Huffman JPEG) | 151 | 78.4 MB | 76.62% | 80.46% | **72.61%** |
| corpus of JPEGs of every kind | 78 | 33.0 MB | 77.23% (takes 65) | 72.01% | **70.39%** |
| MPO (stereo pairs) | 6 | 41.0 MB | 86.54% | 78.95% | **73.38%** |
| arithmetic-coded JPEG | 244 | 6.7 MB | 78.52% | 85.73% | **74.59%** |
| generated JPEGs | 640 | 18.3 MB | 77.48% | **33.96%**¹ | 73.73% |
| 12-bit JPEG | 10 | 83 KB | does not take them | 92.55% | **88.14%** |
| lossless JPEG | 36 | 390 KB | does not take them | 96.54% | **96.04%** |

¹ Aqueous is an archiver: it codes a set as one archive and its files
against each other, and these 640 are variants of 12 images. packJPG and
PJA code each file on its own. Each Aqueous archive also carries its
decoders, about 42 KB.

## Speed

On the 151 photos, every tool verifying what it writes (two Xeon
E5-2697A v4, 64 threads, with other work running), wall time:

| | packJPG 5.0g | Aqueous | PJA 0.0.8 | PJA 0.1.0 |
|---|---|---|---|---|
| compressed | 60,084,653 | 63,098,952 | 58,788,017 | **56,939,009** |
| compress, 1 thread | 69.6 s | **12.5 s** | 118.6 s | 73.7 s |
| decompress, 1 thread | 34.7 s | **4.4 s** | 57.3 s | 36.2 s |
| compress, 8 threads | — | **2.3 s** | 17.0 s | 10.2 s |
| decompress, 8 threads | — | **0.7 s** | 8.1 s | 5.3 s |

PJA is the smallest on every set but the generated one; Aqueous is many
times faster, at 11% larger than PJA on photos (and takes far more than
JPEG); packJPG uses one thread. 0.1.0 is 3.1% smaller than 0.0.8 on the
photos and about 1.6 times as fast.

## Archiver against archiver

Aqueous is an archiver; PJA reaches one through the
[zpaq-std](https://github.com/YadeWira/zpaq-std) plugin (`-sa`). Each
writing one archive per set, 8 threads: Aqueous (commit `4117140`,
`aqr -c -T 8 -l high`, 29/10/2026), and on 30/10/2026 zpaq-std 1.9.4 with
PJA 0.4.0's plugin (`zpaq-std a set.zpaq FILES -sa -threads 8`) and the
same with zpaq-std's next version, not released yet (its `exp/sa5`
branch), the first to use the plugin's z codecs: the PJA streams of a
block's files go through an LZ77 that reaches back into the files
before, so what one file shares with another (the same image saved
progressive and baseline, with and without restarts) is stored once.
Every file came back byte for byte from zpaq-std; every Aqueous archive
passed `aqr -t`. Times are to write the archive / to get it back:

| set | Aqueous | zpaq-std 1.9.4 + PJA 0.4.0 | zpaq-std with the z codecs (not released yet) | `pja` alone, 0.4.0 |
|---|---|---|---|---|
| photos (151) | 80.46%, 2.3 / 0.7 s | 75.50%, 32.5 / 16.0 s | **75.34%**, 35.4 / 15.0 s | 72.61% |
| corpus (78) | 71.91%, 1.6 / 0.3 s | 71.29%, 29.6 / 11.0 s | **70.66%**, 31.5 / 11.3 s | 70.39% |
| MPO (6) | **78.94%**, 1.2 / 0.4 s | 80.68%, 22.8 / 7.4 s | 80.62%, 24.1 / 7.2 s | 73.38% |
| arithmetic-coded (244) | 85.71%, 0.2 / 0.01 s | 71.26%, 7.7 / 3.0 s | **18.59%**, 14.0 / 5.5 s | 74.59% |
| generated (640) | 33.96%, 0.6 / 0.2 s | 72.31%, 18.3 / 6.9 s | **17.69%**, 29.0 / 13.1 s | 73.73% |

With the z codecs zpaq-std + PJA is the smallest archive on every set but
the MPO, and on the arithmetic-coded and generated sets, whose files are
variants of a few images, it stores each image about once. Aqueous is 10
to 50 times faster. Inside zpaq-std, PJA decodes through its ZPAQL
program, which is what makes it slower; `pja` alone (each file on its
own, nothing shared) is still the smallest on photos and MPO. The z
codecs' numbers will be measured again with zpaq-std's release
([how they work](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md#the-z-codecs-lz77-across-a-blocks-files-for-zpaq-std-30102026)).

## How it was measured

- **The sets.** Photos: 151 camera JPEGs. Corpus: the 78 JPEGs of a
  public corpus of sample files, of every kind and encoder. MPO: 6 MPO
  files (stereo pairs). 244 arithmetic-coded JPEGs; 640 JPEGs made from 12
  small images by several encoders and settings (sizes, subsampling,
  quality, progressive, restarts); 10 12-bit JPEGs (2 from the corpus, 8
  made with libjpeg-turbo); 36 synthetic lossless JPEGs.
- **Every file back.** Each tool's output was decompressed and compared
  byte for byte with the original: every file came back with every tool.
- **The commands.** packJPG: `packJPG a -np -o -ver -th1` (the `-ver`
  check). PJA: `pja a -th N` (it verifies by default), `pja x -th N`.
  Aqueous: `aqr -c -T N -o set.aqr FILES` (it verifies by default) and
  `aqr -d -T N`; one archive per set.
- **Not compared:** JPEG-LS, which neither of the others takes (PJA:
  84.4% on 16 JPEG-LS photos), and other formats, which only Aqueous takes.

The script is `vs2.py` in the author's lab; the codec's own measurements,
and everything tried along the way, are in
[doc/CODEC.md](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md).
