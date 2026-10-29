# Using pja

```
pja a [options] FILE...     compress:  photo.jpg -> photo.pja, scan.jls -> scan.pja
pja x [options] FILE...     extract:   photo.pja -> photo.jpg (the original's extension)
pja list FILE...            what each .pja holds: original size, stored size, hash
```

## Examples

```sh
pja a photo.jpg                     # photo.pja next to it
pja a *.jpg --output-dir=packed     # many files into a folder
pja a --fast big/*.jpg              # the fast model: ~1.75x as fast, ~1.7% larger
pja x packed/*.pja -o restored/     # back, into another folder
pja list packed/*.pja               # sizes and hashes, without extracting
pja a -th 2 photos/*.jpg            # at most two threads
```

On Windows `pja` expands `*` and `?` itself (neither `cmd` nor PowerShell
does it for a program): `pja a photos\*.jpg` works there too.

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output (only with something that verified) |
| `-th N`, `--threads=N` | threads; by default the processors, up to 8 |
| `--fast` | `a`: the fast model for JPEGs; `x` needs no switch |
| `--no-verify` | `a`: skip decompressing the stream before writing (about twice as fast) |
| `--max-output=SIZE` | `x`: refuse an original declared above SIZE (`256M` by default; `0` = no limit) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `-q`, `--quiet` | only errors |
| `--` | everything after it is a file, even if it starts with a dash |

Values go with `=` or a space: `-th 4` or `--threads=4`, never `-th4`.

## What to expect

- **An existing output is never replaced without `-f`.**
- **With several inputs, `-o` must be a directory**, so files cannot
  overwrite each other.
- **The original's extension comes back as it was** (`photo.JPEG` stays
  `photo.JPEG`, `scan.jls` stays `scan.jls`).
- **A `.pja` is never more than 52 bytes larger than its original**: a
  file PJA cannot shrink is stored as it is, and `a` says so.
- **Files PJA cannot model as JPEG** still go through, as bytes, and `a`
  says why (`as bytes: ...`); see [[What PJA handles|What-PJA-handles]].

Exit status: 0 when every file went through, 1 when any failed (each with
its own line on stderr), 2 for a usage error.

The full manual, with the reasons behind each choice, is
[doc/CLI.md](https://github.com/YadeWira/PJA/blob/main/doc/CLI.md).
