.. _design:

Design notes
============

Read this before adding an app or changing :class:`~fitstoolz.reader.FitsData`.
Most of it is about axis ordering and units, which is where this package's bugs
have come from. The :doc:`quickstart` describes the same behaviour from a
caller's side; this page states the rules the code keeps to.

Axes have names, and the names are the API
------------------------------------------

FITS addresses axes by number (``NAXIS1``, ``CTYPE2``, …), numpy by position,
and the two run in opposite directions. Nothing outside ``FitsData`` should
have to know that. Callers say ``"FREQ"`` or ``"RA"``; ``FitsData`` turns that
into whichever index the layer below wants.

Do not add an API that takes a bare axis integer. Positional access goes
through ``FitsData.coord_index(name)``.

``FitsData`` stores everything in **numpy order**, slowest-varying axis first,
because that is the order the data array is in:

.. code-block:: python

    self.coord_names = self.wcs.axis_type_names[::-1]   # e.g. [STOKES, FREQ, DEC, RA]
    self.dim_info    = self.wcs.get_axis_types()[::-1]

So the FITS keyword for python-order index ``idx`` is ``NAXIS{self.ndim - idx}``.
That expression is all over ``reader.py``. It is the conversion, not an
off-by-one waiting to happen; write new ones the same way rather than inventing
a local variant.

``coord_names`` are FITS axis names; ``dims`` are xarray dimension labels.
``"RA"`` is a coordinate name and ``"celestial.ra"`` is its dimension. Anything
user-facing accepts coordinate names and translates, as ``get_xds`` does for
both ``chunks`` and ``transpose``.

Coordinates are evaluated through the WCS
-----------------------------------------

``set_celestial_dimensions`` samples each celestial axis by calling
``wcs_pix2world`` through the *other* axis's reference pixel. Do not "simplify"
this into ``crval + cdelt * arange(n)``. The sky is not separable under a
projection, and ``CDELT`` is an angle on the sky, so stepping longitude by it is
wrong by ``1/cos(dec)``. The wrong version looks more obviously correct than the
right one, which is why the method's docstring says so too.

Spectral axes go through ``wcs.spectral.array_index_to_world_values`` for the
same reason. Stokes is the one axis built arithmetically, because it genuinely
is a labelled integer sequence.

An axis astropy cannot classify (a linear or blank ``CTYPE``, so
``coordinate_type is None``) falls back to pixel indices. That is deliberate:
an unrecognised axis should still be addressable, not fatal.

Two unit systems
----------------

This is the richest source of bugs in the package, because every one of them is
invisible on a cube whose ``CUNIT`` is already SI, which is most of them.

Header units
    What ``CRVAL``, ``CDELT`` and ``CUNIT`` are written in, and what
    ``coords[...].pixel_size`` (straight off ``CDELT``) carries.

World units
    What ``coords[...]`` values and ``world_axis_units`` report. astropy
    normalises a spectral axis to SI here regardless of ``CUNIT``, so a cube in
    MHz has a header in MHz and a grid in Hz.

**Never mix a value from one system with a value from the other.** Three bugs
came from doing exactly that, and all three shipped:

* ``expand_along_axis`` stepped a world-unit grid by ``pixel_size`` (header
  units), so stacking two MHz cubes appended channels 1 Hz apart.
* ``write_to_fits`` wrote ``CUNIT`` from ``world_axis_units`` while ``CDELT``
  came from the header, describing an MHz cube as a Hz one with its MHz channel
  width. It now takes ``CTYPE``, ``CDELT``, ``CRVAL``, ``CRPIX`` and ``CUNIT``
  all off the input header, so none of them needs converting.
* ``regrid_axis`` takes ``values`` in header units, so its beam interpolation
  reads *both* grids off ``coords`` rather than comparing against ``values``.

When you need a spacing, difference the coordinate grid rather than reading
``CDELT``: it is in the same system as everything else you are holding. When
you write a header, convert explicitly and say which way you are going.
:func:`~fitstoolz.reader.to_unit` converts between two FITS unit strings and
passes through anything that is not a convertible pair, which is the ordinary
case for ``STOKES`` and for headers with no ``CUNIT``.

The reference pixel is not an index
-----------------------------------

``CRPIX`` is 1-based on disk and 0-based in memory. Every read subtracts one
(``ref_pixel``) and every write adds it back; both directions live in
``set_coord_attrs`` and ``write_to_fits``, so keep them there.

It is a coordinate, not a subscript. Two things follow, and getting either
wrong is silent:

* **It may be fractional.** An image phase-centred between pixels carries
  ``CRPIX = 32.5``. ``ref_pixel`` keeps the fraction, and is an ``int`` only
  when the reference really is a whole pixel.
* **It may be outside the array.** A cutout or a mosaic facet keeps its
  parent's reference, which is routinely off the edge: ``CRPIX3 = 40`` on a
  four-channel cube is a valid header.

So never index a coordinate grid by a reference pixel. ``write_to_fits`` reads
``CRVAL`` off the header, and ``__reference_frequency`` steps along the grid,
which extrapolates and takes a fraction.

When the data is sliced, the *pixel* moves but the reference does not:
``CRPIX`` is renumbered by the slice's start and step and ``CRVAL`` is left
alone. That is exact for a projection too, where re-referencing would move the
tangent point. The property worth testing is the one
``assert_wcs_follows_the_data`` in ``tests/test_reader.py`` checks (every
written pixel carries the world coordinates of the pixel it came from) rather
than the keywords, which a slice is *supposed* to change.

Data stays lazy
---------------

``FitsData.data`` is a dask array and reductions are dask reductions. Call
``da.compute`` **once**, as late as possible, and for everything you need at
the same time: ``stats`` computes min, max, mean and std in a single call so
the four outputs cost one pass rather than four. ``memmap=True`` is the default
on the way in. Don't materialise a cube to work out its shape or dtype; the
header already knows.

That rule binds the reader itself, and it is easy to break by accident.
:func:`~fitstoolz.reader.lazy_data` is the only place a dask array is built
over an HDU; ``FitsData.__init__`` and ``expand_along_axis_from_files`` both go
through it, so keep it to one. It maps :func:`~fitstoolz.reader.read_block`
over the array, which opens the file and reads *its own slice* through
``HDU.section`` when the block is computed. It is not ``da.asarray(hdu.data)``,
which reads the whole cube at construction whatever it is chunked to
afterwards. Nor is it ``da.from_array(hdu.data)``: handed a memmap, dask
materialises that too, ``name=False`` included. ``tests/test_reader.py`` guards
this by asserting the serialised graph stays a few kilobytes as the cube grows.

Chunking comes from :func:`~fitstoolz.utils.contiguous_chunks`, which splits
the slowest-varying axes and keeps the trailing ones whole, because FITS stores
``NAXIS1`` fastest. Callers who want a different shape, RA blocks say, rechunk
through ``get_xds``; the reader does not guess the access pattern.

Beams: what the file recorded, not what we modelled
---------------------------------------------------

``FitsData.beam_table`` mixes two things, and only one of them may be written
back. Beams read from a ``BinTableHDU`` are *data*: ``beam_table_extname``
records which extension they came from, and ``write_to_fits`` writes them back
there. Beams read from ``BMAJ``/``BMIN``/``BPA`` keywords are already carried by
the header copy, and expanding a single one of those over frequency is a model
of ours. Emitting it as a table would promote that model to something the file
claims to have measured. So write a beam extension only when
``beam_table_extname`` is set.

Rows follow the data. A spectral ``data_slice`` cuts the table, ``regrid_axis``
interpolates it onto the new grid, and a ``CHAN`` column is renumbered against
the output. A table that does not have one row per channel describes the cube
as a whole and is left alone.

That includes the case where the spectral axis stops existing.
``remove-axis --ctype FREQ`` selects one channel by integer index and drops the
axis from ``coord_names``. Condition the cut on the *table*, not on the output
axes: if it has one row per input channel, the selection applies to it.

FITS does not record which beam table belongs to which image, so
:func:`~fitstoolz.utils.get_beam_table` takes the first one *after* the image
HDU and only then falls back to one before it.

Apps
----

Every module in ``src/fitstoolz/apps/`` keeps its schema on a private typed
function with pydantic ``Field`` defaults. ``_cli.inputs_from_signature``
derives its ``inputs_model``, and ``_cli.make_command`` builds the native Click
``command`` from that model. ``app`` is the subcommand name and ``runit(opts)``
the plain, namespace-based work function. Typed output models are the outputs
recipes can wire to.

**The function signature is the single schema authority.** There are no YAML
parameter files. Defaults, descriptions and CLI abbreviations belong on its
``Field`` declarations; do not add a parallel option schema. The native command
and the optional adapter derive their input models from the same function.

The native command and ``runit`` must import without shinobi. A module's
``__getattr__`` exports its named step (``slice_`` for ``slice``) and the
uniform ``step`` alias lazily, caching one ``shinobi.pystep`` for both names.
Only requesting that adapter imports shinobi, and a missing install should
explain how to add ``fitstoolz[ninja]``.

To register a new app, add its name to ``applist`` in ``apps/main.py``. That
list is also a security boundary: ``LazyClickGroup`` resolves subcommands
through ``importlib``, and may only ever do so against that hardcoded table
(see :doc:`security`). Never build the import path from user input. The
laziness is why ``fitstoolz --help`` does not import dask, xarray and astropy,
so keep an app's module-level work to its schema and command declarations.

Opening and writing files
-------------------------

**Always** :func:`~fitstoolz.utils.open_fits`, **never**
``astropy.io.fits.open``, which fetches a string that looks like a URL. The
"filenames are paths, never URLs" guarantee in :doc:`security` is only worth
stating because there is one door; a second call site is a hole, not a
shortcut.

The apps pass ``overwrite=True``, so a destination is always clobbered. The
compensating rule is that **there is no default destination**:
``apps.outfits_name`` returns a path only for ``--outfile`` or ``--replace``,
and raises otherwise. Keep it that way; an app that invents an output filename
can silently destroy an input.

Deliberately left out
---------------------

* **An axis-order configuration option.** The order is numpy's internally and
  FITS's on disk. A third choice is a bug generator.
* **A second schema format.** Parameters are pydantic ``Field`` declarations on
  the typed function.
* **Eager** ``.compute()`` **in** ``FitsData``. Reductions belong to the caller.
* **A parallel FITS reader.** ``FitsData`` is the reader; apps use it.
  ``header`` is the one app that touches ``astropy.io.fits`` structures
  directly, because it edits header cards rather than data.
