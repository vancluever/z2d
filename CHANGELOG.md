## 0.14.0 (Unreleased)

CONFIGURABLE FLOATING-POINT

z2d now allows you to configure the floating-point type used in most
geometry-based operations as a build option, selectable between
double-precision (the current default) and single-precision. Switching to
single-precision will give significant performance improvements on a number of
targets at the cost of accuracy. For more details, see
([#213](https://github.com/vancluever/z2d/pull/213)).

PITCHED SURFACES

Standard surfaces (versus bit-packed surfaces where the underlying pixel type
is less than 1 byte in size) now have a pitch associated with them, aligned at
the 4-byte boundary. Various functions have been added to allow the estimation
of pitch size for a particular buffer type, and also to get the pitch of a
buffer after creation.

Pitch may also known as *stride* in other graphics programming libraries and
refers to the width, in bytes (instead of pixels), of a line in a graphics
buffer. In z2d, since stride actually refers to a slice of pixels provided by
`getStride` in a surface and other related functions, we have used *pitch* for
the time being. This language will be reviewed at a later date to minimize
confusion when integrating z2d.

Note that pitch only affects the 24-bit, 16-bit, and 8-bit types for the time
being, since 32-bit types will be naturally aligned at 4 bytes, regardless of a
surface's pixel width.

For more details on the change, see
[#218](https://github.com/vancluever/z2d/pull/218).

ADDITIONAL ENHANCEMENTS:

* As part of the pitched surface work, all stride functions are now limited to
  a single row; this additionally adds the benefit of them being safe against
  UB if they somehow went beyond the buffer of a surface.
  ([#218](https://github.com/vancluever/z2d/pull/218)).
* New supported pixel types: 24-bit array-based RGB24 and BGR24 (guaranteed
  memory order regardless of endianness). Note that these differ from the
  existing 32-bit surfaces where the alpha bit is just padded out.
  ([#215](https://github.com/vancluever/z2d/pull/215),
  [#216](https://github.com/vancluever/z2d/pull/216))
* SIMD can now be disabled by changing the new build-time `simd` option to
  `false`. This disables the vectorized compositor and PNG export code, and
  will similarly be used to disable future functionality that particularly uses
  vectors explicitly. Note that this does not affect auto-vectorization done by
  the compiler. ([#214](https://github.com/vancluever/z2d/pull/214))

## 0.13.2 (October 26, 2026)

This release is being made to correct some issues with our release tooling that
caused an outdated `build.zig.zon` to be written. No other changes are being
made.

## 0.13.1 (October 26, 2026)

ENHANCEMENTS:

* `Context.getFontExtents` can now be used to get font-level extents, similar
  to `Font.extents`, but it uses values from the context itself, ensuring one
  does not need to work with the font out-of-band.
  ([#212](https://github.com/vancluever/z2d/pull/212))

## 0.13.0 (October 26, 2026)

ZIG 0.17.0 REQUIRED

0.13.0 now requires Zig 0.17.0 or higher. For Zig 0.16.0, use 0.12.1 or
earlier versions within the appropriate range.

FONT COLLECTIONS:

* Font collections (.ttc files) are now supported. While the managed functions
  within `Context` remain the same, those using the unmanaged interface will
  experience a few breaking changes. See the `font` package for more details,
  but the workflow is now as follows:
  - Files are now loaded with `font.File.loadFile` or `font.File.loadBuffer`.
    This applies to both using regular .ttf or .otf files, and .ttc collection
    files.
  - Fonts can then be selected out of these files with `loadFontIndex`, with
    the index of the font that you want to select.
  - This font can then be passed to `text.show` as normal.

When using `Context`, select the font's index with `setFontIndex` before
calling `showText`, otherwise the workflow remains the same. Note that when
using collections, the default font index is zero.

See [#194](https://github.com/vancluever/z2d/pull/194) for details on the
changes.

NEW TEXT SHAPING AND FONT METRICS FUNCTIONALITY:

Additional text placement options have been added for use with `text.show` and
`Context.showText`, allowing one to orient text at not just the top left as the
origin, but also the font baseline and the full bottom left.

Additionally, text shaping (or in other words, the ability to get a pre-drawn
path and/or font metrics to assist with positioning text) is now possible,
through the use of `text.shape` (along with `Context.shapeText`) and
`Font.extents`. When fetching metrics, both functions will return metrics
corresponding to their particular domain - `text.shape` returns metrics for the
rendered text, and `Font.extents` returns metrics for vertical spacing.

Default text positioning (`.top`) has also changed as a result of this, being
corrected to properly use only the ascender in a font versus the em-square.

See [#196](https://github.com/vancluever/z2d/pull/196) and
[#197](https:////github.com/vancluever/z2d/pull/197) for additional details.

PATH SERIALIZATION:

You can now use `serialize`, `loadSerialized`, and `appendSerialized` in
`Path`, and corresponding methods to `Context`, to convert existing paths to a
textual format which can be read back in at a later time. These serializations
are designed to be terse but also human-readable and editable (and could be
considered a subset of the SVG path language). Note that the serialization and
de-serialization API, and the serialization language are currently unstable and
may change.

`countSerialized` and functions in `StaticPath` also now exist to allow loading
in serializations into static paths.

See the following pull requests for additional details:

* [#195](https://github.com/vancluever/z2d/pull/195)
* [#201](https://github.com/vancluever/z2d/pull/201)
* [#202](https://github.com/vancluever/z2d/pull/202)
* [#204](https://github.com/vancluever/z2d/pull/204)
* [#207](https://github.com/vancluever/z2d/pull/207)

ADDITIONAL ENHANCEMENTS:

* New supported pixel type: high color (16-bit) RGB565 (5 bits for red and
  blue, and 6 for green) is now supported as an allowed pixel type for all
  operations. Note that when exporting, the file will be exported as true color
  still due to PNG lacking a high-color format.
  ([#208](https://github.com/vancluever/z2d/pull/208))
* `loadPath` has been added to `Context` to allow for the loading of an
  externally-managed path into the context. This acts like `loadSerialized`,
  but paths do not need to be serialized first.
  ([#209](https://github.com/vancluever/z2d/pull/209))
* `appendPath` has been added to `Path` and `Context` to allow for the replay
  of path nodes into another path, working off the destination path's
  higher-level attributes such as transformation matrices.
  ([#198](https://github.com/vancluever/z2d/pull/198))
* `clone` can also be used to duplicate a path (with respective methods in
  `Context` as well).
  ([#195](https://github.com/vancluever/z2d/pull/195))

BUG FIXES:

* Any path that ultimately has a bounding box with a bottom or right side
  coordinate of *exactly* zero will now correctly skip drawing. This is a
  follow-on of [#173](https://github.com/vancluever/z2d/pull/173), fixed in
  0.12.0. ([#184](https://github.com/vancluever/z2d/pull/184))
* Dashed strokes where the final segment joins on both the final an initial
  points will now correctly render without artifacts.
  ([#187](https://github.com/vancluever/z2d/pull/187))
* Fixed a memory leak in the dashed plotter that can happen when a stroke
  operation runs out of memory during plotting.
  ([#188](https://github.com/vancluever/z2d/pull/188))

## 0.12.1 (July 27, 2026)

BUG FIXES:

* Path `simplify` and `offset` functions have been fixed to ensure they can
  take `const` paths.

## 0.12.0 (July 27, 2026)

PATH EFFECTS

0.12.0 introduces a *path effects* feature to the library; informally so named
to term new features that will be added to `Path` to transform existing paths
into different versions of themselves in particular ways.

We currently are shipping two said functions, one supporting the other:

* `simplify`: This function simplifies self-intersecting closed paths,
  returning either outline polygons, or possibly multiple polygons in the event
  of self-sealing paths. All result polygons should have no self-intersections.

* `offset`: This applies an offset to both closed and open paths. Positive
  values will outset a path, negative values will inset. The direction is
  determined by the inside of a polygon in the event of closed paths, and the
  initial direction/orientation of the first join in the event of open paths.
  Both scenarios assume that paths do not self-intersect.

These functions have been added to both `Path` and `Context`, with `Path`'s
version returning new paths and `Context`'s version replacing the existing
path. See the documentation for further details.

BUG FIXES:

* Any path that ultimately has a bounding box with a negative bottom or right
  side will now correctly skip drawing.
  ([#173](https://github.com/vancluever/z2d/pull/173))
* Invalid end or starting points are now skipped when processing glyph outlines
  when rendering text, instead of producing an error.
  ([#177](https://github.com/vancluever/z2d/pull/177))

## 0.11.0 (April 23, 2026)

ZIG 0.16.0 REQUIRED

0.11.0 now requires Zig 0.16.0 or higher. For Zig 0.15.x versions, use 0.10.0 or
earlier versions within the appropriate range.

ENHANCEMENTS:

* `fill` and `stroke` calls (both in `Context` and unmanaged) will now return a
  `PixelSourceNotPreMultiplied` error if used with a single-pixel source that
  has not been correctly pre-multiplied.

## 0.10.0 (December 28, 2025)

ENHANCEMENTS:

* Hairline stroke is now supported while stroking. Under this mode, strokes are
  drawn using actual line drawing algorithms versus being tessellated to whole
  polygons, and as such render at exactly one display unit wide (e.g., 1
  pixel). This option ignores several line style options; see the description
  of `Context.setHairline` or the `hairline` option in `painter.StrokeOpts`
  for more details. ([#162](https://github.com/vancluever/z2d/pull/162),
  [#163](https://github.com/vancluever/z2d/pull/163))

* Some minor changes to naming of some API options types to better match
  convention. ([#164](https://github.com/vancluever/z2d/pull/164))

## 0.9.0 (October 9, 2025)

ZIG 0.15.1 REQUIRED

0.9.0 now requires Zig 0.15.1 or higher. For Zig 0.14.x versions, use 0.8.1 or
earlier versions within the appropriate range.

ENHANCEMENTS:

* More performance enhancements:
  - Fast-pathing for source-exclusive operations
    ([#150](https://github.com/vancluever/z2d/pull/150))
  - Working edge sets ([#149](https://github.com/vancluever/z2d/pull/149),
    [#152](https://github.com/vancluever/z2d/pull/152))

Together, these two enhancements will yield massive gains on the default path: 

* Working edge sets will give a modest performance increase in cases with a
  large amount of edges that do not span the whole draw area; anti-aliasing
  will yield more gains due to scaling, of course.
* However, the new source-exclusive fast-pathing enhancements yield an
  approximate **2x-3x speedup**!

Here, "source exclusive" means two things:

1. When calling a draw operation (`Context.fill`, `Context.stroke`,
   `painter.fill`, or `painter.stroke`), you use either the default `.src_over`
   operator, or the `.src` operator, and:
2. You use a single-pixel source (i.e., you set the source with
   `Context.setSourceToPixel`), and the pixel is fully opaque, e.g., full
   alpha, if using a pixel with alpha channel; note this includes alpha-only
   pixels (`pixel.Alpha8` et al.).

In these situations, the compositor is bypassed for a large amount of the
rasterization operation (only being used sparingly for edge opacity) and opaque
pixels are painted directly to the surface.

## 0.8.1 (September 11, 2025)

BUG FIXES:

* Font horizontal metrics will now load correctly for glyph indexes beyond the
  last full (long) horizontal metric entry in the font's `hmtx` table.
  [#148](https://github.com/vancluever/z2d/pull/148)

## 0.8.0 (September 8, 2025)

ENHANCEMENTS:

* New pixel formats: `ARGB` and `XRGB`. These pixel formats are designed to be
  directly passed to windowing systems and other related constructs that expect
  their image/pixmap data oriented in a little-endian fashion; so the blue
  channel in the least-significant byte, and the alpha channel (dummied out in
  the event of XRGB) in the most-significant byte, in both integer and memory
  layout. [#145](https://github.com/vancluever/z2d/pull/145).

MISC:

* Removed unused stride-related functionality in the `pixel` package, namely
  having to do with `copyStride` and compositor-related functionality. Note
  that prior to [#145](https://github.com/vancluever/z2d/pull/145), there were
  compile errors that would have prevented use of at least some of the removed
  code, so it's unlikely that the code was being used at all.
  [#146](https://github.com/vancluever/z2d/pull/146)

## 0.7.2 (August 22, 2025)

BUG FIXES:

* The context now correctly releases fonts on `deinit`.
  [#142](https://github.com/vancluever/z2d/pull/142)
* `Context.deinitFont` is now exported.
  [#140](https://github.com/vancluever/z2d/pull/140)
* Some bugfixes were applied to text rendering that were causing overflows when
  reading glyph data; this may have manifested a failure to read glyph data, or
  incorrect rendering of outlines.
  [#140](https://github.com/vancluever/z2d/pull/140)
* Fixed an issue where fonts loaded through the use of
  `Context.setFontToBuffer` were being incorrectly classified as files, leading
  to the context incorrectly attempting to free the buffer's memory when
  switching fonts. [#140](https://github.com/vancluever/z2d/pull/140)
* Several `deinit` calls in both public and private API have been updated to be
  more strict about invalidation.
  [#143](https://github.com/vancluever/z2d/pull/143)
* Removed the unused `SetFontSource` struct from `Context`.
  [#144](https://github.com/vancluever/z2d/pull/144)
* Additional minor safety-related change to MSAA.
  [#139](https://github.com/vancluever/z2d/pull/139),

SECURITY:

* The invalid free part of [#140](https://github.com/vancluever/z2d/pull/140)
  has been marked as a security vulnerability due to its potential to cause
  crashes, double-free, or use-after-free scenarios in unsafe release modes.
  More detail in
  [GHSA-v7f4-f3hm-282w](https://github.com/vancluever/z2d/security/advisories/GHSA-v7f4-f3hm-282w).
  Upgrading to v0.7.2 is recommended, especially for those who or are, or plan
  on, using the new text rendering functionality.

## 0.7.1 (August 14, 2025)

BUG FIXES:

* Fill operations now allow for duplicate closes and degenerate `lineTo` calls
  (sub-paths with only a single `moveTo` -> `lineTo`). In the former case, it
  is a no-op, but in the single-line sub-path case, odd polygons may be
  rasterized, but the operation should succeed.
  [#138](https://github.com/vancluever/z2d/pull/137)
* Corrected a couple of issues with out-of-bounds or partially out-of-bounds
  drawing: one when using multi-sample AA that was leading out out-of-bounds
  buffer accesses, and another that was causing drawing artifacts on the right
  side of the surface. [#137](https://github.com/vancluever/z2d/pull/137)

SECURITY:

* The out-of-bounds MSAA buffer access part of
  [#137](https://github.com/vancluever/z2d/pull/137) has been marked as a
  security vulnerability due to its potential for invalid memory access or
  corruption in unsafe release modes. More detail in
  [GHSA-2vq8-cp8r-vcf3](https://github.com/vancluever/z2d/security/advisories/GHSA-2vq8-cp8r-vcf3).
  Given the short period of time v0.7.0 has been out, it's recommended to just
  upgrade to v0.7.1, skipping v0.7.0.

## 0.7.0 (August 13, 2025)

TEXT SUPPORT

0.7.0 introduces **text support** into z2d!!!

The initial support allows the loading of fonts from a file or external buffer
and rendering of text for what should be most basic Latin characters. This
includes diacritics and composite glyphs. Additionally, proper kerning is
supported (through modern `GPOS` or legacy `kern` data)!

This support will be expanded on an as-needed and future version basis,
balancing what is on the roadmap with any requests that are made. The only
current thing that is likely off the table for the time being is loading fonts
via a font enumeration/substitution tool (such as fontconfig).

Note that currently only whole TrueType/OpenType files are supported, no font
collections (this will be added later, more than likely).

To use text support, check out the new `setFontToFile`, `setFontToBuffer`,
`setFontSize`, and `showText` functions in the `Context`. Additionally, check
out the `Font` type and `text` package to work with text in the unmanaged
interface.

PATH RASTERIZER PERFORMANCE ENHANCEMENTS

A new model has been implemented for plotting polygons during rasterization of
paths during fill and stroke. This model actually plots edges, versus basing
rasterization simply off contours/polylines (although these are still used as
an intermediary step during stroke operations). This new model has allowed a
number of steps that were not previously being calculated ahead of time to be
done so, allowing us to avoid repeating a number of expensive operations such
as division.

This change has resulted in drastic speedups, anywhere from **20%-85%**,
depending on the operation!

For more details, see [#128](https://github.com/vancluever/z2d/pull/128).

MULTISAMPLE ANTI-ALIASING

0.7.0 also introduces a new default anti-aliasing method, best defined as
multi-sample anti-aliasing (MSAA) (and termed as such in the library) when
distinguishing it from the pre-existing super-sample (SSAA)/full-scene
approach, even though the principle is the same.

Under this new approach, co-ordinates are still super-sampled at 4x, however,
rather than being rendered to an intermediate buffer which is then downsampled
for the mask, coverage for a single real scanline's 4 sub-scanlines is recorded
in a sparse, single-scanline buffer which is then used to write out values as
needed to the surface.

The immediate benefit to nearly every real-world rendering case is a massive
memory savings. In fact, under our implementation, shapes with a draw area or
255 pixels or less wide will only use a maximum of *510 bytes* of memory (with
a bit extra for the managing structure, and not withstanding edge memory
required for rendering regardless of whether or not anti-aliasing is used) for
rendering going forward. In most scenarios, you will still only use 3/4 of the
space needed for a single scanline under SSAA!

Rendering times are also down, from about 1.1-2x, *on top of the previously
mentioned performance savings under our new edge model*.

No action is needed to start using MSAA as it is the new default anti-aliasing
mode. Only under a very few amount of scenarios should images render slightly
different (and even in those cases, possibly not perceptually). If for some
reason you encounter issues using MSAA, you can revert to SSAA using
`context.setAntiAliasingMode(.supersample_4x)` (but please also file an issue).

For more details, see [#133](https://github.com/vancluever/z2d/pull/133).

ENHANCEMENTS:

* The limit for co-ordinates when working with paths is now +/-8388608,
  enforced when using path methods like `moveTo`, `lineTo`, etc. For background
  and rationale, see [#136](https://github.com/vancluever/z2d/pull/136).
* Vector length is now build-configurable (defaults to 16, suitable for 256-bit
  SIMD or lower). [#127](https://github.com/vancluever/z2d/pull/127)
* The compositor now uses shuffling to transfer data into and out of vectors.
  [#126](https://github.com/vancluever/z2d/pull/126)

BUG FIXES:

* Downsampling a surface no longer can produce a zero-length buffer surface.
  [#124](https://github.com/vancluever/z2d/pull/124)

## 0.6.2 (May 21, 2025)

ENHANCEMENTS:

* Surfaces can no longer have dimensions that would ultimately result in
  an zero-size surface. [#107](https://github.com/vancluever/z2d/pull/107)

* Added additional checks in the painter during composition to make sure that
  the polygon(s) to draw will be in the bounds of the destination surface. This
  adds additional validation and safety surrounding special cases and avoids
  unnecessary work. [#106](https://github.com/vancluever/z2d/pull/106)

* Additional internal changes to the painter, surface, and compositor to ensure
  safety.
  [#108](https://github.com/vancluever/z2d/pull/108),
  [#109](https://github.com/vancluever/z2d/pull/109),
  [#110](https://github.com/vancluever/z2d/pull/110)
  [#111](https://github.com/vancluever/z2d/pull/111),
  [#114](https://github.com/vancluever/z2d/pull/114),
  [#115](https://github.com/vancluever/z2d/pull/115),
  [#117](https://github.com/vancluever/z2d/pull/117)

BUG FIXES:

* Corrected an issue with strokes when handling the special case where a
  `lineTo` was made to the initial point right before the `closePath`.
  [#119](https://github.com/vancluever/z2d/pull/119)

* Corrected an issue with dashed lines when connecting multi-corner closed
  segments with an initial segment.
  [#118](https://github.com/vancluever/z2d/pull/118)

## 0.6.1 (April 25, 2025)

BUG FIXES:

* Added a bit of tolerance to fix stroke operations where some line joins are
  at such a small slope difference that floating-point error would cause them
  to be considered parallel. [#102](https://github.com/vancluever/z2d/pull/102)
* Fixed integer casting for working with large-dimension surfaces.
  [#101](https://github.com/vancluever/z2d/pull/101)

SECURITY:

* Fixed an issue where composition of a surface that would be completely
  out-of-bounds on the x-axis (but in-bounds on the y-axis) was causing a
  stride length overflow. [#105](https://github.com/vancluever/z2d/pull/105)
    - This has been marked as a security vulnerability due to its potential for
      invalid memory access or corruption in unsafe release modes. More detail
      in [GHSA-mm4c-p35v-7hx3](https://github.com/vancluever/z2d/security/advisories/GHSA-mm4c-p35v-7hx3).
      Those using z2d after v0.5.1 and before v0.6.1 (including non-tagged
      versions between) are recommended to update to 0.6.1. If you are still on
      Zig 0.13.0, the advice is to downgrade to v0.5.1, the last unaffected
      tagged version.

## 0.6.0 (March 22, 2025)

ZIG 0.14.0 REQUIRED

Version 0.6.0 now requires Zig 0.14.0. Those requiring Zig 0.13.0 must use
version 0.5.1 or earlier (for details, see the security notes for 0.6.1).

GRADIENTS

This release marks another major feature addition for z2d - the addition of
gradients to the library. Consumers can now utilize linear, radial, and conic
gradients as patterns for filling, stroking, and lower-level composition (see
below for details on the lower-level compositor changes that make this
possible).

Consult the documentation and some of the examples in `spec/` for details on
using gradients.

COLOR

The higher-level `Color` interface and `color` package have been introduced as
a means to provide color to pixel sources (gradients, single-pixel sources,
etc). Colors can be provided in different color spaces; rectangular ones such
as RGB, or polar ones such as HSL. Gamma-corrected RGB is also included,
currently, sRGB is the one color space supplied here, but others will follow in
future releases.

DITHERING

Along with gradients, support for dithering has been added (for both opaque and
gradient sources, with more to come as more sources are added). The most
current practical use is to reduce any possible banding that comes from the use
of certain gradients.

Currently ordered dither methods are supported, using a Bayer 8x8 or 64x64 blue
noise matrix.

Dithering can be accessed via using `setDither` in a context, or wrapping the
pattern to be dithered in the special dither pattern in either direct paint or
the compositor.

MAJOR COMPOSITOR CHANGES

This release also brings some major compositor changes to accommodate the
addition of gradients and additional blend modes.

`Surface` and `Pixel` now have a general `composite` function that applies any
particular compositor operator (e.g., `.dst_in` or `.src_over`) to surfaces and
pixels. The respective individual `dstIn` and `srcOver` functions available on
surfaces and all pixel types have been removed in favor of this.

The `composite` functions are aliased to a batch function in the `compositor`
package, which allows access to a multi-step compositor that you can use to
apply multiple steps to a set of surfaces and pixels without needing to be
written back to memory first (more on how we currently use this below).

28 compositor operators are now available for use. They can be set for fill and
stroke by using `Context.setOperator`, or by using respective fields in
`painter.fill` and `painter.stroke`. Some operators are unbounded when being
used in fill and stroke, which means they will remove the unaffected
destination when drawing; these are noted in the description for each operator.
Note that when using the lower level compositor functions, all operators are
bounded. Additionally, some operators require floating-point precision and
hence will be slower; in most situations this is automatically managed, but it
can be changed with `Context.setPrecision` if need be. Note that this is only
really useful for forcing floating-point precision, versus the other way
around, due to possible overriding.

PIXEL STRIDES

`Stride` has now been added to the `pixel` package. This provides a lightweight
interface to slices of actual pixel data that can be fetched and worked with
using `getStride` and other functions in `Surface`.

For packed types, additional metadata such as the start index and the length in
pixels are provided (you can also reflect the union field to get access to the
pixel type).

Pixel data in strides can be manipulated directly to alter the data that they
reference. They are ultimately a lower-level interface than `getPixel` and
`setPixel`, so keep that in mind when using them and watch out for undefined
behavior.

PERFORMANCE IMPROVEMENTS

The compositor changes and the addition of strides have allowed a rewrite of
compositor functions to process data on a stride (line-by-line for the most
part) basis, and also to have these operations vectorized. This has led to
significant performance improvements on modern hardware - between 20-40%
depending on the case.

In addition, the multi-step compositor also removes the need for the additional
RGBA surface that we use along with the mask to create a final image when being
used with anti-aliasing. This is a significant RAM savings.

More details for everything above can be found in the compositor PR
[#75](https://github.com/vancluever/z2d/pull/75).

OTHER CHANGES

* `Context.init` no longer returns errors, and `Path` can now be initialized
  off the zero value.
* `setSource` and `getSource` now take and return `Pattern` types specifically,
  instead of pixels. This is to accommodate gradients; you can still set pixel
  data directly as a source using `setSourceToPixel`.
* `fromPixel` in its form before 0.6.0 has been replaced with the functionality
  that was previously in `copySrc`, meaning that this is now the pixel
  conversion function. If you need to unwrap a `Pixel` from now on, the
  recommended method is just via accessing the appropriate field within the
  union (e.g., `px.rgba`).
* PNG exporting now has options for setting the gamma value during the export
  process by selecting the RGB profile. When set, the correct gamma chunk will
  be added to the encoded PNG file, in addition to applying gamma correction to
  the PNG datastream when applicable. The default will continue to be no gamma
  handling, that is, no gamma chunk or correction added.
* PNG exporting has been updated to stream data in larger chunks. This has
  improved performance of the exporting process (faster export, smaller file
  sizes).

## 0.5.1 (January 19, 2025)

BUG FIXES:

* Supplying a dash array of entirely zeros for stroking will now correctly
  ignore it. [#74](https://github.com/vancluever/z2d/pull/74)

## 0.5.0 (January 19, 2025)

DASHED LINES

0.5.0 brings support for dashed lines, allowing one to supply a dash pattern (a
series of alternating on-off segment lengths) to `setDashes` in `Context` (and
subsequently the unmanaged `painter.stroke` function) for stroking.
`setDashOffset` can be used as well to specify an offset to allow for
fine-tuning of the dash pattern with a particular shape.

More details can be found in the documentation and
[#70](https://github.com/vancluever/z2d/pull/70).

OTHER IMPROVEMENTS:

* 1, 2, and 4-bit alpha pixel types are now supported. Optimizations exist for
  these pixel formats when using them with surfaces.
  [#61](https://github.com/vancluever/z2d/pull/61),
  [#62](https://github.com/vancluever/z2d/pull/62),
  [#68](https://github.com/vancluever/z2d/pull/68) (the latter PR supersedes
  the `PackedIntSliceEndian` portion of #61, which is being removed in Zig
  0.14.0)
* PNG export now supports alpha surfaces, which are just exported to greyscale.
  [#60](https://github.com/vancluever/z2d/pull/60)
* Memory model changes to the polygon plotting portion of the rasterizer.
  [#64](https://github.com/vancluever/z2d/pull/64)
  [#67](https://github.com/vancluever/z2d/pull/67) 

BUG FIXES:

* Path: relative helpers now correctly operate in user space when using
  transformations. [#69](https://github.com/vancluever/z2d/pull/69)

## 0.4.0 (November 13, 2024)

This release introduces large changes to the layout of the library to better
define the lines between _managed_ and _unmanaged_ architecture, similar to
Zig's memory-centric use of the terms.

UNMANAGED API

**All individual components of z2d now operate under an unmanaged model**. This
especially goes for `Surface` and `Path`, which used to hold allocators in the
past, but no longer do. Both `Surface` and `Path` now offer static buffer
capabilities as well, allowing one to deal with allocation through other means
if one desires. Static buffer methods are almost entirely infallible (save some
checking that needs to be done for current points in `Path`).

`StaticPath` has also been introduced as a shorthand to working with a static
buffer `Path`. This wraps a buffer of a particular length so that you don't
have to declare one separately. Additionally, all methods in `StaticPath` are
100% infallible, with ones that would normally return non-memory errors causing
safety-checked undefined behavior in the event these errors would be returned.

The new unmanaged API also introduces the new `painter` package, allowing you
to do fill or stroke operations without needing to use a `Context`.

THE NEW MANAGED CONTEXT

`Context` has now been completely overhauled to take the role as the sole
managed component in z2d. It holds a `Path` of its own along with the `Surface`
and `Pattern` that it did before 0.4.0, and more directly synchronizes settings
that are common to both path-level operations and fill/stroke, such as
transformation matrices and tolerance. Getters and setters exist for every
operation and it is now considered incorrect behavior to have to manipulate
context fields directly.

Most folks should be good using `Context` for day-to-day operations, but if you
require more control (or wish to use the static buffer API), it exists as a
reference example of how you can use the unmanaged API yourself.

EXPLICIT ERROR SETS

All API calls now have explicit error sets defined. The error sets have been
defined with a granularity suiting the nature of the package. Most of the time,
memory errors are not a member of our library-level sets and are merged at the
site of the signature - this is for both readability and usability (e.g.,
`Path.Error` can be returned on memory-infallible methods).

As part of this work, the global `errors` package has been removed and errors
are now located within their respective structs or packages.

## 0.3.1 (November 1, 2024)

BUG FIXES:

* internal: removed the configurable edge FBA in the painter, in favor of a
  small static FBA in a `StaticFallbackAllocator`.
  [#53](https://github.com/vancluever/z2d/pull/53)

## 0.3.0 (October 25, 2024)

TRANSFORMATION SUPPORT

0.3.0 adds support for transformations, both for `Path` and `Context`.

Transformations are represented by the traditional affine transformation matrix:

```
[ ax by tx ]
[ cx dy ty ]
[  0  0  1 ]
```

Where the `ax`, `by`, `cx`, and `dy` values represent rotate, scale, and skew,
and `tx` and `ty` represent translation.

We currently offer operations for `rotate`, `scale`, and `translate` via
methods on the transformation, other operations need to be composed on the
existing transformation via the `mul` and `inverse` methods. Additional methods
exist for converting co-ordinates from provided, un-transformed units (hereby
referred to as being in _user space_) into transformed ones (hereby referred to
as being in _device space_).

Transformations affect drawing in different ways depending on where they are
applied:

* When set in a `Path`, transformations affect co-ordinates being plotted.
  Co-ordinates passed in to `moveTo`, `lineTo`, etc., are expected to be passed
  in as user space and are transformed and recorded in device space. The
  transformation can be changed in the middle of setting points; this changes
  the device space for recorded points going forward, not the ones already
  recorded. This is ultimately how you will draw ellipses with the `arc`
  command, and an abridged example now exists for drawing an ellipse by saving
  the current transformation matrix (CTM) for a path, adding `translate` and
  `scale`, executing `arc`, and restoring the saved CTM.
* When set in a `Context`, transformations mainly affect scaling and warping of
  strokes according to the set `line_width` (which needs to be scaled with
  `deviceToUserDistance` prior to stroking in order to get the expected line
  width). This will be mostly obvious when working with a warping scale where
  the major axis will look thicker. Transformations currently _do not_ affect
  filling.
* Currently, synchronization of a `Context` and `Path` transformation is an
  exercise left to the consumer.

Eventually, transformations will be extended to patterns when we implement more
than the simple single-pixel pattern, likely being simple raster
transformations on the source w/appropriate filtering/interpolation.
Additionally, it's expected that a transformation set in the `Context` will
also affect line dashing when it is implemented, through transformation of the
dash pattern, and also affecting the capping as per normal stroking.

IMPROVEMENTS:

* internal: memory optimizations for the painter (mostly AA).
   - [#50](https://github.com/vancluever/z2d/pull/50)
   - Depending on the pixel source being used, this PR results in between 11%-55%
     less RAM used by AA rasterization based on the lack of extra allocations.
     Note that this is a theoretical estimate. YMMV, see the PR for more
     details and benchmarks.

BUG FIXES:

* internal: fix offset calculations for AA composition
  [#46](https://github.com/vancluever/z2d/pull/46)
* internal: ignore degenerate line_to when filling/stroking
  [#47](https://github.com/vancluever/z2d/pull/47)

## 0.2.0 (August 30, 2024)

FEATURES:

* New relative path `Path` helpers have been added: `relMoveTo`, `relLineTo`, and
  `relCurveTo`. [#35](https://github.com/vancluever/z2d/pull/35)
* Support for drawing arcs has been added to `Path`. Note that this only draws
  circles at the moment, ellipses will follow after transformation support has
  been added. [#36](https://github.com/vancluever/z2d/pull/36)
* Support for zero-length strokes. Only round cap behavior has been is
  available at the moment, square cap behavior will be added with dashed
  strokes.
  [0a040b0](https://github.com/vancluever/z2d/commit/0a040b0ba4f9dd059fdc5de5b0be4af305badf79)

BUG FIXES:

* internal: ensure incomplete polygons are not returned for filling
  [#31](https://github.com/vancluever/z2d/pull/31)
* Various stroke drawing fixes.
  ([5cf163c](https://github.com/vancluever/z2d/commit/5cf163c26e0bb8e4b341b83d65936f7a827033e2),
  [#38](https://github.com/vancluever/z2d/pull/38),
  [#39](https://github.com/vancluever/z2d/pull/39),
  [155619d](https://github.com/vancluever/z2d/commit/155619d27d392ad7a184c0deac0e0d9785d950fe),
  [77b1d51](https://github.com/vancluever/z2d/commit/77b1d51636c806041f644ff798bf6b71553675f1),
  [68fd801](https://github.com/vancluever/z2d/commit/68fd80169265b95b7e1fd455f29850e694c09d3d))

## 0.1.0 (April 23, 2024)

Initial release.
