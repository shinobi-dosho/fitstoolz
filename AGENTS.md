# fitstoolz -- agent notes

`fitstoolz` is a FITS reader and command-line toolkit built on named axes.
Read first:

- [`CONTRIBUTING.md`](CONTRIBUTING.md): setup, tests, lint, lockfile and
  pre-commit hook, docs build, PR process, commit trailers.
- [`docs/design.rst`](docs/design.rst): axis ordering, the two unit systems,
  `CRPIX`, laziness, beam tables, app structure, opening and writing files.
  Read it before adding an app or touching `FitsData`.
- [`SECURITY.md`](SECURITY.md): the `open_fits`, `applist` and output-path
  boundaries.

Read the [organisation-wide agent conventions](https://github.com/shinobi-dosho/.github/blob/main/AGENTS.md)
before starting work. It covers worktree isolation, cross-repository references,
context management, verification and attribution. Explicit repository-specific
rules here take precedence.

## Core rule: axes have names, and the names are the API

Callers say `"FREQ"` or `"RA"`; only `FitsData` converts to FITS or numpy
positions. Don't add an API that takes a bare axis integer; positional access
goes through `FitsData.coord_index(name)`. The invariants that keep this true,
each explained in `docs/design.rst`:

- Numpy order in memory. The FITS keyword for index `idx` is
  `NAXIS{self.ndim - idx}`; write new conversions the same way.
- `CRPIX` is a coordinate, not an index: possibly fractional, possibly outside
  the array. Never index a coordinate grid by it.
- Never mix header units (`CDELT`, `CUNIT`, `pixel_size`) with world units
  (`coords`, `world_axis_units`).
- Coordinates come from the WCS, never `crval + cdelt * arange(n)`.
- Data stays lazy: `reader.lazy_data` is the only dask constructor over an HDU,
  and `da.compute` runs once, late.
- Write a beam extension only when `beam_table_extname` is set.

## Boundaries

- The native CLI and `runit` must import without shinobi. Only requesting a
  module's named step or `step` alias imports it.
- `LazyClickGroup` imports only from the hardcoded `applist` in
  `apps/main.py`. Never build an import path from user input.
- Open FITS files with `fitstoolz.utils.open_fits`, never
  `astropy.io.fits.open`.
- There is no default output destination: `apps.outfits_name` returns a path
  only for `--outfile` or `--replace`.

## Deliberately left out

Don't add: an axis-order configuration option; a second schema format (the
typed function's pydantic `Field`s are the only one); eager `.compute()` in
`FitsData`; a parallel FITS reader (`header` is the one app that touches
`astropy.io.fits` structures directly).

## Finding code and tests

Use `src/fitstoolz/apps/main.py` to find CLI implementations. Fixtures live in
`tests/_helpers.py` (`InitTest`); `tests/test_ninja.py` skips without the Ninja extra.
The Sphinx CLI reference is generated from the Click group.
