# oxideav-ttf

[![CI](https://github.com/OxideAV/oxideav-ttf/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-ttf/actions/workflows/ci.yml) [![crates.io](https://img.shields.io/crates/v/oxideav-ttf.svg)](https://crates.io/crates/oxideav-ttf) [![docs.rs](https://docs.rs/oxideav-ttf/badge.svg)](https://docs.rs/oxideav-ttf) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pure-Rust TrueType font parser for the [oxideav](https://github.com/OxideAV)
framework. Implements the sfnt container, the core OpenType tables, and a
GSUB / GPOS shaping engine (`Font::shape`, `Font::shape_glyphs`) covering
every lookup type: substitution, ligatures with component tracking, kerning,
cursive and mark attachment, at the font's current variation instance.

[Engineering notes](ENGINEERING.md) cover font tables, a full API walkthrough, shaping performance, robustness and fixtures.

## Read font metadata

```toml
[dependencies]
oxideav-ttf = "0.1.10"
```

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let bytes = std::fs::read("DejaVuSansMono.ttf")?;
    let font = oxideav_ttf::Font::from_bytes(&bytes)?;
    println!("{:?}, {} glyphs", font.family_name(), font.glyph_count());
    Ok(())
}
```

## Shaping coverage

Every GSUB lookup type (1 single, 2 multiple, 3 alternate, 4 ligature,
5 contextual, 6 chained contexts, 7 extension, 8 reverse chaining) and
every GPOS lookup type (1 single, 2 pair, 3 cursive, 4 mark-to-base,
5 mark-to-ligature, 6 mark-to-mark, 7 contextual, 8 chained contexts,
9 extension) is applied, in all sub-table formats, with all lookup
flags. Every base cmap subtable format (0, 2, 4, 6, 8, 10, 12, 13) plus
the format-14 UVS sidecar is decoded.

`tests/shape_conformance.rs` states the behaviour scenario by scenario
on tables built from the specification's layouts (mark stacks, ligature
components, cursive chains in both directions, both pair ValueRecords,
variation deltas, each lookup flag, nested lookups and sequence-index
semantics, feature masks, the queries). As a cross-check, the same
synthetic fonts and the [test fonts](ENGINEERING.md#test-fixtures) were shaped by a
black-box OpenType shaper and the drawn glyph positions compared:

| Fonts | Runs | Glyphs compared | Agreeing |
|---|---|---|---|
| 71 synthetic fonts of the conformance suite | 372 | 1450 | 1442 |
| Latin: Inter (6 instances), DejaVu Sans, Source Sans 3, Arial (2 styles), Microsoft Sans Serif, STIX Two Text (2 styles) | 13 | 1951 | 1951 |
| Arabic / Urdu, right to left: Noto Sans Arabic, DejaVu Sans, SF Arabic (2 families, 5 instances), Arial, Times New Roman, Tahoma, Courier New, Microsoft Sans Serif, Arial Unicode | 22 | 1588 | 1578 |
| Cursive Arabic / Urdu: Noto Nastaliq Urdu, DecoType Nastaleeq | 6 | 425 | 425 |

The differences: in the synthetic set, two scenarios where a base is
moved by a lookup that runs *after* the mark attachment (here the mark
follows its base; the other shaper leaves the cross-stream part
behind); in the Arabic set, one-unit differences of variation deltas
on rounding ties, where the specification names no rounding rule.
Compared but not counted above: Times New Roman (Latin), where both
kern from the `kern` table and draw every glyph at the same place but
split the value differently between the two glyphs' fields; and three
fonts differing in one to five glyphs through a policy the
specification leaves open (which glyphs count as zero-width marks;
one mark-to-mark attachment the other shaper does not make). Not
comparable: runs the other shaper routes through non-OpenType layout
tables, and its Unicode normalisation of combining sequences.

## Not yet supported

- Script-specific text analysis: bidi, joining-form selection, Indic /
  USE syllable reordering, Unicode normalisation of combining sequences.
  `Font::shape_glyphs` applies whatever the caller decides, through glyph
  order and feature masks.
- Advances of a variable font that has `gvar` but no `HVAR` (they live in
  the `gvar` phantom points): such a font is shaped with its default
  `hmtx` advances.
- AAT layout tables (`morx`, `kerx`, …); only the legacy `kern` table is
  used as a kerning fallback.
- Device tables (ppem-specific pixel adjustments) in GPOS values and
  anchors: shaping is in design units, where they contribute nothing.
- TrueType bytecode *execution* (modern anti-aliasing at ≥ 16 px does not
  need it). The hinting tables themselves are surfaced raw for tooling and
  a downstream interpreter: `cvt ` through `Font::cvt_value` /
  `Font::cvt_count` (with `cvar` instance deltas), and the `fpgm`
  font-program / `prep` control-value-program bytecode through
  `Font::fpgm_program()` / `Font::prep_program()` (with
  `Font::has_hinting_program()` gating). The bytes are never executed.
- The `STAT` format-2 overlapping-range tie-break (§7.3.7.3) is left to
  caller policy; the full document-order record array is exposed
  unchanged.
- A `DeltaSetIndexMap` with an unrecognised *future* format byte
  (both defined formats — 0 with 16-bit `mapCount`, 1 with 32-bit
  `mapCount` — decode per the staged OFF common-formats chapter, as
  do `LONG_WORDS` ItemVariationData rows and NULL
  `itemVariationDataOffsets` entries): COLR v1 / avar v2 degrade to
  no-variation behind `Font::colr_var_index_map_unsupported()` /
  `Font::avar_axis_index_map_unsupported()` rather than rejecting
  the font.

## License

MIT — see [`LICENSE`](LICENSE).
