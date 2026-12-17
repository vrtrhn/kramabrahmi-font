# Krama Brahmi

Krama Brahmi is an open-source historical Brahmi typeface covering all 116 assigned code points of the Unicode Brahmi block (`U+11000` to `U+1107F`) plus the complete GF Latin Core companion glyph set and Indian Rupee Sign (`320` code points, `611` glyphs in total) in Light (`300`), Regular (`400`), and Bold (`700`) monoline weights.

Each Brahmi letter form is reconstructed geometrically from dated stone inscriptions and early manuscripts across Mauryan Prakrit edicts, early Tamil-Brahmi caves, and dated post-Mauryan records, with full vertical conjunct stacking, contextual vowel attachment, minimized word-final virama (`U+11046` and `U+1107E`, plus `ss02` for visible 226 CE `virāma` on `U+11046`), Old Tamil `puḷḷi` (`U+11070`), and `25` multiplicative `U+1107F` number-joiner ligatures.

## Repository layout

- `sources/`: UFO v3 sources (`KramaBrahmi-Light.ufo`, `KramaBrahmi-Regular.ufo`, `KramaBrahmi-Bold.ufo`) with OpenType `features.fea` and `config.yaml` (`gftools-builder`).
- `fonts/ttf/`: Prebuilt TrueType binaries (`KramaBrahmi-Light.ttf`, `KramaBrahmi-Regular.ttf`, `KramaBrahmi-Bold.ttf`).
- `article/`: `ARTICLE.en_us.html` and `specimen.svg` for Google Fonts.
- `documentation/`: `kramabrahmi-specimen-3weights.png` showing Light, Regular, and Bold in Brahmi and GF Latin Core.
- `OFL.txt`, `AUTHORS.txt`, `CONTRIBUTORS.txt`, `FONTLOG.txt`, `METADATA.pb`: Licensing, authorship, and family metadata.

## Building from UFO sources

```sh
pip install gftools
gftools builder sources/config.yaml
```

## Licence

Licensed under the SIL Open Font License, Version 1.1 (`OFL.txt`), Copyright 2026 The Krama Brahmi Project Authors (https://github.com/vrtrhn/kramabrahmi-font).
