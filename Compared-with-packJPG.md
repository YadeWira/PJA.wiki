# Compared with packJPG

Against packJPG 5.0g, measured on 23/10/2026, on the files both take (each
verifying its output). Percentages are the compressed size against the
original:

| | files | packJPG takes | PJA takes | packJPG | PJA | |
|---|---|---|---|---|---|---|
| photos (Huffman JPEG) | 151 | 151 | 151 | 76.62% | **74.96%** | -2.16% |
| corpus of JPEGs of every kind | 78 | 65 | 75 | 76.83% | **71.76%** | -6.59% |
| MPO (stereo pairs) | 6 | 6 | 6 | 86.54% | **74.13%** | -14.34% |
| arithmetic-coded JPEG | 244 | 244 | 244 | 78.52% | **76.50%** | -2.58% |
| generated JPEGs | 640 | 640 | 640 | 77.48% | **75.61%** | -2.42% |
| 12-bit JPEG | 10 | 0 | 10 | — | | |
| lossless JPEG | 36 | 0 | 36 | — | | |
| JPEG-LS photos (19/10) | 16 | — | 16 | — | 84.4% | |

Speed on the 151 photos, one thread, without verifying (packJPG's
default):

| | packJPG 5.0g | PJA `--fast` | PJA (full model) |
|---|---|---|---|
| compressed | 60,084,653 | **59,776,460** (-0.51%) | **58,788,017** (-2.16%) |
| compress | **38.3 s** | 42.5 s | 71.4 s |
| decompress | 39.6 s | **36.4 s** (-8%) | 64.6 s |

`--fast` is smaller than packJPG and decompresses faster; it compresses
about 10% slower since the predictions went to 32 bits (stream version 5,
for the ZPAQL decoder) and since it looks for JPEGs inside each JPEG. The
full model is 2% smaller still, at 1.8 times the time.

PJA also uses several processors, which packJPG does not: with 8 threads,
`--fast` compresses the 151 photos, verifying, in 10.0 s and decompresses
them in 4.7 s; the full model in 17.9 s and 8.2 s.

How each number was measured, and what was tried and dropped, is in
[doc/CODEC.md](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md).
