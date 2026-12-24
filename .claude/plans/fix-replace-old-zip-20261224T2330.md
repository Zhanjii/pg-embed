# fix-replace-old-zip — unpack with a maintained zip crate

Base and PR target: `fix/fsync-on` (InSync's pinned line). Follow-on: an InSync PR that moves the pin.

## Problem

The fork unpacks PostgreSQL with `zip` 0.5.13 (2021), directly and through `archiver-rs` 0.5.1, which
pins `zip` 0.5 and has no newer release that helps. That line gets no fixes, and it pulls `time` 0.1
and `bzip2` 0.4 into InSync for formats the PostgreSQL package never uses.

## Design

1. Drop `archiver-rs`. It only wrapped `zip`, `xz2` and `tar` in a few lines each, so
   `unzip_txz`, `decompress_xz` and `decompress_tar` call those crates directly.
2. `zip = "9.9"` with only `deflate-flate2`, the one method the Maven package uses. That feature names
   no decompressor, so `flate2` is a direct dependency for its default one (`miniz_oxide`), the same
   code as before.
3. `xz2` and `tar` become normal dependencies at the versions `archiver-rs` already brought in.
4. The txz is written under its file name only, inside the cache dir. Before, the name in the zip was
   joined as it stood, so `../x.txz` would have been written outside it. The package comes over
   HTTPS from Maven, so this is hardening, not a known problem.
5. Error types stay the same: a file that can't be opened or isn't a zip is `ReadFileError`, a failed
   extraction is `UnpackFailure`, a zip without a txz is `InvalidPgPackage`.

Unchanged: the staging dir, the move into place, the cache layout, `unpack_postgres`'s signature.
InSync's installers bundle PostgreSQL and never run this code; dev and headless installs do.

## Checklist

- [x] Tests first: a txz name with `../` stays inside the cache dir; a file that isn't a zip is
      `ReadFileError`; a zip without a txz is `InvalidPgPackage`
- [x] `Cargo.toml` and `src/pg_unpack.rs`
- [x] CHANGELOG entry
- [x] `bash .claude/validate.sh`
- [x] Real archive: unpack the Maven package in a scratch dir and run its `initdb --version`. Never
      run `tests/`: they purge the real pg-embed cache
      Done 2026-12-24 with 15.1.0 for darwin-arm64v8 and windows-amd64: every file, link and
      permission matches what `unzip` and `tar` give, and `initdb` reports 15.1
- [ ] Challenge loop, PR, rebase merge, then the InSync pin
