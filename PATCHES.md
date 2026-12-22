# Changes from upstream

This is the Asciiverse packaging of [TinTin++](https://github.com/scandum/tintin)
by Igor van den Hoven and contributors, built from upstream's commit
`f640973` (2026-12-13), which reports itself as 2.02.62b,
merged on 2026-12-21. Upstream is the `upstream` remote; the
`asciiverse` branch carries the changes below. Upstream rewrote its history
after 2.02.61, so the 2.02.62 merge used upstream's 2.02.61 commit (`010881e`,
the same tree as our `3f0e6bd`) as its base.

## Code

None. TinTin++ is built exactly as released.

## License

TinTin++ is LGPL-2.1-or-later since 2.02.62 (its LICENSE file and every
source header); the archives and packages ship LICENSE.

## Packaging (new files, no upstream code touched)

- `asciiverse/build-static.sh`: a fully static Linux build in Alpine. GnuTLS
  has no static package there, so 3.8.13 is built from its release tarball
  (sha256 pinned, checked against Alpine's own APKBUILD) with only what #ssl
  needs.
- `asciiverse/build-macos.sh`: the same for macOS, linking nothing outside
  the system; the script fails if tt++ links any other library.
- `asciiverse/nfpm.yaml`: .deb, .rpm, .apk and Arch packages, named
  `tintin-asciiverse` so they never collide with a distribution's own
  tintin++ (they conflict with it and install the same tt++ command).
- `.github/workflows/release.yml`: builds all of it on a tag. Upstream's
  own CI workflow (`.github/workflows/build.yml`) is left out.

## Encryption

`#ssl <name> <host> <port>` connects over TLS. TinTin++ pins certificates
instead of checking them against certificate authorities: the first
connection saves the server's certificate in ~/.tintin/ssl/, and later
connections warn if it changes or expires (like SSH).

## macOS on Intel

- Built since v2.02.62b-av.3 on `macos-15-intel`, natively, by the same
  `asciiverse/build-macos.sh`: Homebrew's static libraries there are the
  Intel ones the arm64 runner lacked.

## Not built

- Windows: upstream ships WinTin++, which bundles Cygwin and Mintty.

## Ours

- **How to play it, at the top of README.** A short note on installing and
  starting it with av, or from a release archive; the original text follows
  unchanged.
