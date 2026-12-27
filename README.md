# ColorMixBerth

[配布ZIPをダウンロード](./ColorMixBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline, reversible compatibility copy for a narrow subset of SVG
presentation attributes using the CSS Color 5 color-mix() function.
It replaces an exactly representable mixture of two opaque sRGB hex
colors with a literal six-digit RGB color and the mathematically
equivalent per-paint opacity. No approximate quantization.

日本語（配布ZIP内: README.ja.md） · Verification（配布ZIP内: docs/verification.md） · [MIT](LICENSE)

## Why

In Qt 5.15.15, a normal authored SVG with a 40×16 rectangle using
color-mix(in srgb, #002040 50%, #80a0c0 50%) rendered that rectangle
black. A separately authored SVG with literal #406080 rendered the
expected RGB (64,96,128). Exactly 640 pixels differed in the 48×24
canvas. This comparison is not an engine-wide benchmark;
the original was not re-input. Modern CSS engines may already render
this syntax correctly. The function is documented in a W3C Working
Draft, not a claim that every older SVG renderer must implement it.

Existing color libraries can interpolate colors and general CSS
processors can transform CSS. This tool deliberately accepts a small
static SVG profile, certifies an integral hex result and exact opacity
rather than rounding, preserves the other XML bytes and gives an exact
inverse receipt. Unlike SvgHexAlphaBerth or SvgOpacityPctBerth, it
calculates a weighted mixture, percentage normalization and the
remaining alpha; it is not merely an alternative syntax for an
already-known color/opacity.

## Quick start

Python 3.10+ standard library only; no network or installed browser.

~~~sh
python color_mix_berth.py inspect examples/generated/020-source.svg
python color_mix_berth.py convert examples/generated/020-source.svg converted
python color_mix_berth.py restore converted/candidate.svg converted/receipt.json restored.svg
cmp restored.svg examples/generated/020-source.svg
~~~

- inspect: PASS for a supported drawing with a mix, ALREADY_LITERAL
  for a supported static literal drawing, HOLD outside the profile.
- convert: creates a previously nonexistent directory containing
  candidate.svg and receipt.json; no changes to the source.
- restore: exact source bytes in a previously nonexistent file.
  A changed candidate or inconsistent receipt is HOLD.
- HOLD exits 2 with a reason; no partial data conversion is emitted on
  a validation failure. Disk-write failures may leave a new incomplete
  output directory; require success status and both complete files.
  Existing output paths are never overwritten.

## Strict input profile

- ASCII standalone SVG, optional exact XML declaration, explicit
  integer width and height 1–512, optional identity viewBox and
  version 1.1/2.0. One to 512 direct self-closing rect, circle,
  ellipse or line elements, explicit geometry and fill. A painted
  stroke needs explicit positive stroke-width. Straight rectangles
  only (no rounded corners). Optional ID, literal numeric fill- and
  stroke-opacity, object opacity, cap and join. No grouping,
  transform, unusual viewport, rounded rect, text, image, path,
  font, references, gradients, filters, clipping, link, animation,
  stylesheet, class, style, CSS variables, script, XML entities,
  comments, foreign namespaces or external context. In particular,
  there is no inherited or CSS-overridden paint/opacity in scope.
- Paint value: none, a six-digit opaque hex literal, or lowercase
  color-mix(in srgb, #RRGGBB p%, #RRGGBB q%) with exactly two opaque
  hex endpoints. Either percentage may be omitted, only trailing
  literal percentages, no expressions; each explicit percentage
  0–100. Numeric literals have at most six integral and twelve
  fractional digits (including the leading-dot form).
- Effective mixture must have total weights positive; all three
  resulting gamma-encoded sRGB channel codes must be exactly integers
  in 0–255. Opposite endpoints such as #000000 and #010101 at 50/50
  are HOLD, not rounded to another code. The output alpha folded into
  each paint must have a finite decimal of at most twelve places.
  Input literal opacity 0–1; no percentage opacity, clamping,
  already translucent hex endpoints, other color spaces, nested
  mixes, currentColor, named/system colors or dynamic CSS.
- All out-of-scope constructs reject the complete conversion. A
  well-formed SVG outside the profile need not be incorrect.
  Input/candidate ≤500,000 bytes; each attribute value ≤256 bytes;
  receipt ≤1,500,000 bytes. This is not a general SVG sanitization
  tool or a guarantee of arbitrary-document compatibility.

## Exact equivalence

Let a,b denote the two percentages after filling omitted values.
Both omitted → 50,50. Exactly one omitted → 100 minus the explicit
one. Let T=a+b>0. The normalized coefficient of each color is a/T
and b/T. For an opaque hex endpoint with channel values A and B
on the 8-bit sRGB scale, the mixed channel is

    M = (a*A + b*B) / T

This is interpolation in the explicitly selected gamma-encoded
sRGB space, not linear-light interpolation. All calculations use
exact rational arithmetic. Each M must be an integer to be emitted
as a six-digit hex code. No gamut mapping or approximation.

If T≥100 the mixture is fully opaque; if 0<T<100 the alpha is T/100.
The effective fill or stroke opacity is that alpha multiplied by the
original opacity of the same paint (default 1). E.g. equal weights
20% and 20% give the midpoint with alpha 0.4; existing fill-opacity
0.5 becomes 0.2. A total of 160% is normalized, not clipped
individually. A total of zero is deliberately outside this profile.

The color and effective alpha of every individual paint operation
are therefore identical as rational values. Geometry, object opacity,
fill-then-stroke ordering, and inter-object order remain unchanged.
Fill and stroke are handled separately, including when their areas
overlap. This is a mathematical statement about the static source
paint under the CSS/SVG model, not a claim that two different older
renderers have identical anti-aliasing or opacity quantization.
The existing object opacity is never collapsed into per-paint opacity.

Only the two relevant kinds of attribute values are replaced: the
mixed color and, where necessary, its matching fill-opacity or
stroke-opacity. If absent, an opacity attribute is inserted
immediately after its paint. All other original bytes, including
geometry, attribute quoting, spacing and order, are unchanged.
A sparse inverse receipt stores candidate offsets, old and new bytes
and both SHA-256 digests. Restoration also re-runs the exact supported
conversion on the reconstructed source to verify the receipt. These
hashes check consistency, not a digital signature or provenance.

## Verification

The independent author chooses the target integer code m first.
For a ratio k:l, it creates endpoints A=m-l*d, B=m+k*d using
bounded integer d. This establishes the target without reusing the
converter's mixing expression. Independently generated literal SVGs,
XML attribute/geometry comparison, original byte restoration,
untouched-span checks, and native rendering compare the result.

- 1,600 drawings, 7,154 shapes, 8,618 mixtures, 3,971 fill,
  4,647 stroke, 3,149 shapes with both mixed.
- 3,060 sums below 100, 1,049 above 100, 2,552 explicit sums 100,
  1,957 omitted-weight cases. 8,609 distinct-endpoint mixtures.
  All 256 individual channel codes were encountered.
- 5,693 existing per-paint opacity values, 1,771 multiplied,
  1,041 inserted, 689 effective zero opacity cases.
- 11,430 patches; 1,055,343 untouched source bytes,
  1,438,364 source bytes restored exactly. 44 static HOLD and
  13 inverse HOLD cases; none submitted to actual renderers.
- Qt 5.15.15: 64 normal candidate/reference pairs, 612,444
  RGBA pixels identical, 217,804 nontransparent pixels.
  All 16 separately selected opaque ideal center colors matched.
- Inkscape 1.4: 64 pairs, 612,444 RGBA pixels identical,
  218,048 nontransparent pixels; all 16 ideal center colors matched.
  Headless GTK warnings appeared without a failed image export.
  Different nontransparent counts across the two engines are
  reported honestly; equality is within each engine, not across
  the engines. Only ordinary literal candidate/independent
  reference was rendered; no re-input of the preflight original.

The provided package includes 64 groups of independently authored
source, literal candidate, literal reference and receipt. Reproduce
all examples, all stored native summaries, CLI smoke/no-overwrite
and exact restoration:

~~~sh
sh tests/verify_release.sh replay
~~~

Python standard library for the converter and independent author.
Optional actual-application tests use installed Qt5/PyQt5 and
Inkscape with Pillow for reading its rendered PNG. No paid services,
external imagery, music or fonts. A modern browser's actual source
color-mix rendering, other color spaces, external CSS, non-opaque
endpoints, other SVG shapes/engines and device/color profiles have
not been tested.

## Primary sources and existing tools

- [W3C CSS Color Level 5 Working Draft, 18 December 2026, section 3](https://www.w3.org/TR/2026/WD-css-color-5-20261218/#color-mix)
  defines mixing, percentage normalization and the alpha multiplier.
  The implemented subset deliberately excludes zero total weights and
  other/newer syntax in that draft.
- [W3C CSS Color 4, color interpolation](https://www.w3.org/TR/css-color-4/#interpolation)
  describes interpolation spaces and alpha treatment. Both endpoints
  here are opaque, so the interpolation reduces to weighted components.
- [W3C SVG painting, fill and stroke](https://www.w3.org/TR/SVG2/painting.html)
  defines distinct per-paint opacity properties and painting geometry.
- [Color.js](https://github.com/color-js/color.js) already offers broad
  color conversion and interpolation. It is a capable general color
  library, whereas this tool targets an exact, byte-preserving,
  reversible SVG compatibility copy in the narrow profile above.
  No third-party source code is reused.

