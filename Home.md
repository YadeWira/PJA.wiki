# PJA

PJA recompresses **JPEG** and **JPEG-LS** files without loss: a photo
shrinks by about a quarter, and `pja x` gives back the original **byte
for byte**. It is written in FreePascal with some x86-64 assembly, with no
C and no libraries, and runs on Linux, macOS and Windows (XP and later).

```sh
pja a photo.jpg          # -> photo.pja, about 25% smaller
pja x photo.pja          # -> photo.jpg, the same file byte for byte
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.pja` carries.

## Pages

- [[Installing]]: the release binaries for each platform, and checking them
- [[Using pja|Using-pja]]: commands, switches, examples
- [[What PJA handles|What-PJA-handles]]: which JPEGs and JPEG-LS files, and what goes as bytes
- [[Compared with packJPG|Compared-with-packJPG]]: size and speed
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: PJA inside zpaq archives
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]] and [[FreePascal pitfalls|FreePascal-pitfalls]]: for contributors
- [[How it works|How-it-works]]: a short tour, with links to the full notes
- [[Releases]]: what each version changed
- [[FAQ]]

The repository's own documents go deeper: [CLI.md](https://github.com/YadeWira/PJA/blob/main/doc/CLI.md) (the
command), [CODEC.md](https://github.com/YadeWira/PJA/blob/main/doc/CODEC.md) (the codec, everything measured and
tried), [FORMAT.md](https://github.com/YadeWira/PJA/blob/main/doc/FORMAT.md) (the `.pja` file) and
[POLICY.md](https://github.com/YadeWira/PJA/blob/main/doc/POLICY.md).
