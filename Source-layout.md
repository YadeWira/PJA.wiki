# Source layout

| | |
|---|---|
| `pas/pjajpeg.pas` | JPEG ↔ DCT coefficients, plus what is needed to rebuild the exact bits |
| `pas/pjajls.pas` | JPEG-LS ↔ samples, the same way |
| `pas/pjaarith.pas` | the binary arithmetic coder |
| `pas/pjamodel.pas` | the context models (SSE4.1 assembly for the mixer, chosen at run time) |
| `pas/pjacodec.pas` | the compressed stream, verified when compressing; bands in threads |
| `pas/pjablake3.pas` | BLAKE3, checked against the official implementation |
| `pas/pjaformat.pas`, `pas/pjalimits.pas` | the `.pja` file: header, size, hash |
| `pas/pjapack.pas` | codec and format together, in the order that makes it safe |
| `pas/pjafs.pas` | writing the output: no links followed, no half-written files, nothing unverified under its name |
| `pas/pjacli.pas` | the `pja` command |
| `pas/plugin/` | PJA as a zpaq-std codec plugin |
| `pas/plugin/zpaql/` | the plugin's decoder in the language zpaqlc compiles to ZPAQL |
| `tools/zpaql/` | a compiler to ZPAQL, a ZPAQL interpreter and the generator of the plugin's decoder (Python, build time only) |
| `doc/` | `CODEC.md` (how the codec works, what was measured and tried), `FORMAT.md`, `POLICY.md`, `CLI.md` |

