# Four-part versions bump their first three numbers

- Status: Accepted
- Date: 2026-12-14

## Context and Problem Statement

Some release trains number their versions `w.x.y.z`, e.g. a tag
`piq-5.39.3.0`. ADR-0002's regex accepts exactly three numeric components,
so such a tag is invisible: `--curr-ver` with `PYGITVER_VERSION_PREFIX=piq-`
prints the sentinel `v0.0.0`, and a caller that then runs
`git log v0.0.0` fails on a tag that doesn't exist.

The tag is valid and the release exists; pygitver should report it and
bump from it. ADR-0003 maps commits to major, minor and patch only; it says
nothing about a fourth number.

## Decision Drivers

- `--curr-ver` must report the newest four-part tag of a prefix.
- `--next-ver` must keep working on a four-part train.
- pygitver must not invent a meaning for the fourth number.
- Three-part behaviour stays exactly as it is.

## Considered Options

- Bump the first three numbers by ADR-0003; reset the fourth to 0 when one
  of them moves (this ADR).
- Bump the first three numbers; keep the fourth as it is.
- Read four-part versions; refuse to bump them.
- Leave pygitver at three parts; callers find four-part tags themselves.

## Decision Outcome

Chosen: **bump the first three numbers; reset the fourth to 0 when one of
them moves.**

- ADR-0002's version regex becomes
  `^[a-z\-_]*\d+\.\d+\.\d+(?:\.\d+)?(?:-[a-zA-Z\d.]+)?$`: three or four
  numeric components. `--curr-ver`, the prefix filter of ADR-0008 and the
  default `changelog` start see four-part tags. Ordering is still git's
  `--sort=-v:refname`.
- ADR-0003's rules move the first three numbers exactly as for a three-part
  version, and the fourth is never incremented: `5.39.3.2` becomes
  `5.39.4.0` on a patch, `5.40.0.0` on a minor, `6.0.0.0` on a major.
- With nothing to bump (ADR-0009's empty range), the version is unchanged,
  fourth number included. As for three parts, a pre-release suffix is
  dropped (`piq-5.39.3.2-rc1` prints `piq-5.39.3.2`).
- `--next-ver`, `changelog` and `changelogs --changelogs-version` all bump
  through the same rule.

### Consequences

- Good: a four-part release is found and bumped by its prefix, as any other.
- Good: the fourth number keeps whatever meaning its train gives it;
  pygitver only clears it, as SemVer clears lower parts.
- Bad: a train that moves its fourth number for hotfixes gets `.0` there
  from pygitver, so its own scheme and `--next-ver` can disagree.
- Bad: four-part tags that pygitver used to skip now count. Where one sits
  in a namespace that is bumped, `--curr-ver` changes and `--next-ver`
  bumps from it, a breaking change for that repo. pygitver is still `0.y`,
  where SemVer allows breaking changes in a minor release, so it ships as a
  minor version.

## Pros and Cons of the Options

### Bump the first three; reset the fourth

- Good: one rule on top of ADR-0003; a new release starts its fourth
  counter fresh.

### Bump the first three; keep the fourth

- Bad: a new release inherits a counter that belonged to the old one, so
  the fourth number stops meaning anything.

### Read four-part versions; refuse to bump them

- Bad: `--next-ver` and `changelog` up to `HEAD` cannot serve a four-part
  train.

### Leave pygitver at three parts

- Bad: every caller writes its own "newest tag of a prefix", a second
  definition of the current version.
