# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI, the two full suites included; developed here |
| Linux | AArch64 | built and tested in CI; streams byte-identical to x86-64 |
| Linux and Android (Termux) | AArch64, static (musl) | since 0.9.14; built and tested in CI, `.pja` byte-identical to the dynamic build's; checked on Android 11 |
| Linux and Android (Termux) | ARMv7 (32-bit, hard float), static (musl) | since 0.9.15; built on x86-64 and tested under qemu-arm in CI, `.pja` byte-identical to x86-64's; checked on Android 11 |
| Linux | x86 (32-bit) | built and tested in CI; streams byte-identical to x86-64 |
| macOS | arm64 (Apple silicon) | theoretical support: not tested at each version, see below |
| Windows (7 and later) | x86-64 | built and tested in CI; also validated in Windows 10 and Windows 7 VMs |
| Windows (XP and later) | x86 | built and tested in CI; also validated in Windows 10, Windows 7 and Windows XP SP3 VMs |

On every platform but macOS CI builds the command and the zpaq-std plugin, takes
every sample of the repository through `pja a` and `pja x`, and compares
the SHA-256 of the codec's streams across the five (`.github/test.sh`): a
`.pja` made on one decodes on any other. The x86-64 builds use PJA's
assembly routines, the others their Pascal versions, which the suite holds
to the same streams.

Every [release](https://github.com/YadeWira/PJA/releases/latest) carries, for each of the five, the command
(`pja-VERSION-PLATFORM`), the zpaq-std plugin (`pja-VERSION-zpaqstd-plugin-PLATFORM`)
and libpja with the 7-Zip codec (`pja-VERSION-lib-PLATFORM`),
built and checked by CI on that platform (`.github/workflows/release.yml`),
with `SHA256SUMS`, and static builds for arm64 and armv7
(`pja-VERSION-linux-arm64-static`, `pja-VERSION-linux-armv7-static`;
`scripts/static-musl.sh`, `scripts/static-armv7.sh`). The Linux
builds need glibc 2.34 or later, except the static ones.

## macOS

Support for macOS is theoretical. GitHub's macOS machines are often not
available, so since 2026-12-25 neither CI nor a release waits for them: a
version may come without a macOS build, and is not tested there. When a
machine is available, a run by hand (`.github/workflows/macos.yml`) builds
and tests PJA, compares its streams with Linux's and can add the macOS
binaries to a release already published. Up to 0.9.22 every version was
built and tested on macOS too.

The macOS binaries are not signed: after unpacking,
`xattr -d com.apple.quarantine pja` lets Gatekeeper run it.

