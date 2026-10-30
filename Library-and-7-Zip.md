# Library and 7-Zip

Since 0.2.0 every release has a `pja-<version>-lib-<platform>` archive:
`libpja` (`pja.dll`, `pja.so` or `pja.dylib`), its header `pja.h` and
`LIBRARY.md`. The one file is two things.

## A codec for 7-Zip and 7-Zip-zstd

Put the library in the `Codecs` folder next to 7-Zip (create it if it is
not there):

- Windows: next to `7z.exe`, for [7-Zip](https://7-zip.org) or
  [7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd), 64-bit library for
  64-bit 7-Zip, 32-bit for 32-bit;
- Linux and macOS: next to `7z` and `7z.so`, 7-Zip 23 or later (not p7zip).

`7z i` then lists ` 1  ED     37F01 PJA`, and

```sh
7z a -m0=PJA -m1=LZMA2 photos.7z photos/     # 7-Zip
7z a -m0=PJA -m1=zstd  photos.7z photos/     # 7-Zip-zstd
7z x photos.7z
```

PJA works as a filter: it finds the JPEG and JPEG-LS files in the solid
block, recompresses them, and hands every other byte to LZMA2 or zstd,
which then match what PJA alone cannot: EXIF blocks, other files, and one
image saved several times (progressive or not, with or without restarts),
which PJA turns into the same coefficient stream. **Extracting needs the plugin too.**

| set | 7-Zip + PJA + LZMA2 | Aqueous | `pja` alone |
|---|---|---|---|
| 151 photos | **72.60%** | 80.46% | 72.61% |
| 78 JPEGs of every kind | **66.90%** | 71.91% | 70.39% |
| 6 MPO | **73.40%** | 78.94% | 73.38% |
| 244 arithmetic-coded | **17.37%** | 85.71% | 74.59% |
| 640 generated (12 images, many encodings) | **16.52%** | 33.96% | 73.73% |

Speeds and the rest of the numbers: [doc/LIBRARY.md](https://github.com/YadeWira/PJA/blob/main/doc/LIBRARY.md).
The method ID is provisional (`03 7F 01`, 7-Zip's experimental one)
until 7-Zip assigns PJA its own; archives written with it will keep
opening.

## A C library

`pja.h`, for any program:

```c
void *out; size_t n;
if (pja_compress(jpeg, size, &out, &n, 4) == PJA_OK) {   /* a .pja */
  /* ... */
  pja_free(out);
}
```

- `pja_compress` / `pja_decompress`: one file in memory to a `.pja` (the
  command's format, size and hash inside) and back.
- `pja_filter_encode` / `pja_filter_decode`: the filter 7-Zip uses, over
  read and write callbacks, for an archiver that writes many files as one
  stream.

Every function can be called from several threads; errors are return
codes. `pas/lib/test_lib.c` is the test and an example.
