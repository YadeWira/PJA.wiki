# Building

All it needs is FreePascal 3.2 (and Python 3 for the tests' source
guards).

```sh
git clone https://github.com/YadeWira/PJA.git
cd PJA/pas
fpc -O3 -dPJA_FAST pjacli.pas -opja       # the command
cd .. && ./run_tests.sh                    # every test
```

`-dPJA_FAST` turns off range and overflow checks in the models and
encoders, where they cost 2.3x. The JPEG and JPEG-LS decoders keep their
checks in every build. A build without it is the checked reference; the
test suite demands that both write the same streams.

x86-64 builds use PJA's assembly routines; every other target uses the
Pascal versions, which give the same results.

## Windows

Cross-compiled from Linux:

- **64-bit:** `fpc -Twin64 -Px86_64 -O3 -dPJA_FAST pjacli.pas`, with the
  units FreePascal ships.
- **32-bit:** an `i386-win32` cross compiler built from FreePascal's
  sources.

`pas/tests/windows_pkg.sh DIR` builds a test package; `windows.ps1`, run on
Windows, checks that it writes the very same `.pja` files as Linux.

## The zpaq-std plugin

`pas/plugin/build.sh DIR` builds `pja.so` and `pja.dll` (and, with
`PPC386` and `RTL386` set, the 32-bit `pja.dll`).

## Tests

`./run_tests.sh` runs both suites:

- `pas/run_codec_tests.sh`: each codec layer, round trips, every bit flip
  and truncation of the first bytes of every sample and stream, and the
  reference, fast, no-assembly and threaded builds giving identical
  streams. `JPEG_CORPUS=dir1:dir2` adds round trips over your own files.
- `pas/run_tests.sh`: BLAKE3, every format error, more than a million
  damaged `.pja` variants, safe output writing, and the command.

Each test demands its own minimum number of cases, so one that runs none
is not green. CI runs all of it on every push, on six platforms.

[[FreePascal pitfalls|FreePascal-pitfalls]] lists the traps found along the way.
