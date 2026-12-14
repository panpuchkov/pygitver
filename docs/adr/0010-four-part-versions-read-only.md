# Four-part versions are read, never bumped

- Status: Accepted
- Date: 2026-12-14

## Context and Problem Statement

Some release trains number their versions `w.x.y.z`, e.g. a tag
`piq-5.39.3.0`. ADR-0002's regex accepts exactly three numeric components,
so such a tag is invisible: `--curr-ver` with `PYGITVER_VERSION_PREFIX=piq-`
prints the sentinel `v0.0.0`, and a caller that then runs
`git log v0.0.0` fails on a tag that doesn't exist.

The tag is valid and the release exists; pygitver should report it.
ADR-0003, however, defines bumps for major, minor and patch only, and the
trains that use a fourth number compute their next version themselves.

## Decision Drivers

- `--curr-ver` must report the newest four-part tag of a prefix.
- pygitver must not invent a meaning for the fourth number.
- Three-part behaviour stays exactly as it is.

## Considered Options

- Read four-part versions; refuse to bump them (this ADR).
- Read and bump them: major, minor and patch move the first three numbers,
  the fourth resets to 0.
- Leave pygitver at three parts; callers find four-part tags themselves.

## Decision Outcome

Chosen: **read four-part versions; refuse to bump them.**

- ADR-0002's version regex becomes
  `^[a-z\-_]*\d+\.\d+\.\d+(?:\.\d+)?(?:-[a-zA-Z\d.]+)?$`: three or four
  numeric components. `--curr-ver`, the prefix filter of ADR-0008 and the
  default `changelog` start see four-part tags. Ordering is still git's
  `--sort=-v:refname`.
- `--next-ver` on a four-part current version:
  - with no commits to bump (ADR-0009's empty range), prints the current
    version, exit 0; as for three parts, a pre-release suffix is dropped
    (`piq-5.39.3.0-rc1` prints `piq-5.39.3.0`);
  - with a bump due, prints `ERROR: ...` naming the version to stderr and
    exits 1, ADR-0004's code for invalid input.
- `changelog` ending at `HEAD` takes its header version from bumping the
  current version by the commits in `START..HEAD`, so it fails when that
  range would bump; with an older `--start`, that includes a HEAD on the
  current tag. `changelog --end <tag>` works.
- `changelogs --changelogs-version` with a four-part version fails the same
  way when a service's changelog asks for a bump.

### Consequences

- Good: a four-part release is found by its prefix, as any other.
- Good: no new bump semantics; ADR-0003 is unchanged.
- Bad: a repo whose newest matching tag has four parts cannot auto-tag with
  `--next-ver`. Such a train already numbers its own releases.
- Bad: four-part tags that pygitver used to skip now count. Where one sits
  in a namespace that is bumped, `--curr-ver` changes and `--next-ver`
  fails, a breaking change for that repo. pygitver is still `0.y`, where
  SemVer allows breaking changes in a minor release, so it ships as a minor
  version.

## Pros and Cons of the Options

### Read four-part versions; refuse to bump them

- Good: the smallest change that makes a four-part release visible.
- Bad: `--next-ver` and `changelog` up to `HEAD` cannot serve a four-part
  train.

### Read and bump them

- Bad: guesses what the fourth number means; a train whose hotfix moves the
  fourth number would get different versions from pygitver than from its
  own scheme.

### Leave pygitver at three parts

- Bad: every caller writes its own "newest tag of a prefix", a second
  definition of the current version.
