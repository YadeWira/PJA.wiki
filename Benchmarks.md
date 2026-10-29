# Benchmarks

PJA 0.0.8 against two other lossless JPEG recompressors that run from the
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

| set | files | size | packJPG | Aqueous | PJA 0.0.8 |
|---|---|---|---|---|---|
| photos (Huffman JPEG) | 151 | 78.4 MB | 76.62% | 80.46% | **74.96%** |
| corpus of JPEGs of every kind | 78 | 33.0 MB | 77.23% (takes 65) | **72.01%** | 72.08% |
| MPO (stereo pairs) | 6 | 41.0 MB | 86.54% | 78.95% | **74.13%** |
| arithmetic-coded JPEG | 244 | 6.7 MB | 78.52% | 85.73% | **76.50%** |
| generated JPEGs | 640 | 18.3 MB | 77.48% | **33.96%**¹ | 75.61% |
| 12-bit JPEG | 10 | 83 KB | does not take them | 92.55% | **88.34%** |
| lossless JPEG | 36 | 390 KB | does not take them | 96.54% | **96.04%** |

¹ Aqueous is an archiver: it codes a set as one archive and its files
against each other, and these 640 are variants of 12 images. packJPG and
PJA code each file on its own. Each Aqueous archive also carries its
decoders, about 42 KB.

## Speed

On the 151 photos, every tool verifying what it writes (two Xeon
E5-2697A v4, 64 threads, with other work running), wall time:

| | packJPG 5.0g | Aqueous | PJA `--fast` | PJA (full model) |
|---|---|---|---|---|
| compressed | 60,084,653 | 63,098,952 | 59,776,460 | **58,788,017** |
| compress, 1 thread | 69.6 s | **12.5 s** | 77.4 s | 118.6 s |
| decompress, 1 thread | 34.7 s | **4.4 s** | 31.2 s | 57.3 s |
| compress, 8 threads | — | **2.3 s** | 9.9 s | 17.0 s |
| decompress, 8 threads | — | **0.7 s** | 4.6 s | 8.1 s |

PJA is the smallest on photos, MPOs, arithmetic-coded, 12-bit and lossless
JPEG; Aqueous is many times faster, at 5-7% larger on photos (and takes
far more than JPEG); packJPG uses one thread.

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
