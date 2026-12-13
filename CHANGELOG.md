# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- `ChunkedScanner` no longer throws on a record with id 0: an id-0 record
  returned first in a scan is ranked, as `Scanner` ranks it. The first call's
  after-id is still 0 by default, so existing callbacks are unchanged (#6).
- README: the Composer install now adds the GitHub repository as a `vcs`
  source with `"no-api": true` before `composer require`, because the
  package is not on Packagist yet; with `no-api` no GitHub token is needed
  (#4).

### Added

- `ChunkedScanner` takes an optional fifth argument, `startAfterId`:
  `ChunkedScanner::START_INCLUDING_ID_ZERO` (-1) makes the first call ask for
  ids above -1, so a `WHERE id > ?` callback includes id 0 and a corpus the
  `Builder` accepts ranks the same through both scanners. The default,
  `DEFAULT_START_AFTER_ID` (0), keeps the 0.1.0 behaviour (#6).

## [0.1.0] - 2026-11-14

### Added

- Packed vector file format version 1: 40-byte header with magic, version,
  flags, dim, count, build time, payload and header CRC-32, then fixed-size
  records of a 32-bit id, a 32-bit ref and float32 little-endian values.
- `Builder`: atomic rebuild from any iterable in bounded memory, with
  checked writes, file mode set before data, exclusive-create temporary
  files, fsync of the file and the directory, an advisory build lock with an
  optional wait, stale temporary cleanup, optional normalisation, and a
  skip-or-throw bad-record policy with counts by reason.
- `Builder::rebuildIfStale()` and `staleReason()`: rebuild when missing,
  corrupt, of another version, dimension or normalisation, or too old.
- `Scanner`: exact cosine top-k in bounded memory with a min-heap, minimum
  score, best-per-ref mode, payload checksum verification, a time budget,
  and a report; `info()` and `verify()`.
- `ChunkedScanner`: fallback over caller pages with keyset pagination and
  the same ranking rules.
- Typed exceptions, all implementing `PackedVectorsError`; the "fall back
  and rebuild" family implements `UnavailableException`.
- `bin/packed-vectors info` and `verify`.
- `bootstrap.php` for use without Composer, with a 64-bit guard.
- Examples, a benchmark script, and tests for every PRD acceptance case.

[Unreleased]: https://github.com/IndianOpinion/packed-vectors/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/IndianOpinion/packed-vectors/releases/tag/v0.1.0
