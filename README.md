# Çubuk

**From afar a barcode, up close a word.**

![Çubuk Regular](documentation/cubuk-regular.png)

Çubuk (Turkish for "bar") has no horizontal strokes. Every letter is built only from vertical bars, like a barcode: long runs of pixels become thick bars, short runs medium bars, single pixels thin bars. Set a word small and it reads as a barcode; set it large and it reads as a word. The letters share the 16-pixel skeleton of [Modul](https://github.com/serkankosemek-maker/modul).

![From afar, up close](documentation/cubuk-barcode.png)

## Specs

- One style: Çubuk Regular (`Cubuk-Regular.ttf`; the family name inside the font is the ASCII "Cubuk")
- Cap height 10 px, x-height 7 px, ascenders 11 px, descender 3 px; 1 pixel = 128 units of a 2048-unit em; default line height 1.25 em
- A display face: headlines, posters, packaging, labels
- Latin: Turkish and all Western, Central and Eastern European alphabets (GF Latin Core), 361 characters plus 14 combining marks
- OpenType: `kern`, `tnum` (tabular figures), `zero` (slashed zero), `ccmp`, `mark`, `mkmk`

![Characters](documentation/cubuk-chars.png)

## Building

The letters are defined pixel by pixel in Python (`sources/glifler.py`, `sources/genis.py`) and shared with Modul. `sources/cubuk.py` turns every column of pixels into vertical bars. Every build gives byte-identical fonts.

```
cd sources
pip install -r requirements.txt
python cubuk.py ../fonts   # writes fonts/ttf and fonts/woff2
```

### UFO sources

`sources/ufo/` holds editable UFO sources for the font, for font editors and for the Google Fonts toolchain. They are generated from the Python sources by `sources/ufo.py`, which runs the build and exports every font with its exact OpenType feature code (`features.fea`), so the two never drift apart. Built with fontmake or gftools, the UFOs give the same glyphs, metrics, features and shaping as the Python build.

```
cd sources
python ufo.py ../fonts          # rebuilds the fonts and regenerates the UFO sources
gftools builder config.yaml     # builds the fonts from the UFO sources (Google Fonts toolchain)
```

## License

Copyright 2026 The Cubuk Project Authors. This Font Software is licensed under the SIL Open Font License, Version 1.1 (see `OFL.txt`). The license is also available with a FAQ at https://openfontlicense.org

## Author

Serkan KÖSEMEK, Istanbul. More: [barkodyap.com/font](https://barkodyap.com/font)

---

**Türkçe:** Çubuk'ta yatay çizgi yoktur; her harf yalnızca dikey çubuklardan kurulur. Uzaktan barkod, yakından yazı. Ücretsizdir; SIL Open Font License 1.1 ile kişisel ve ticari işlerde kullanılabilir, değiştirilebilir ve dağıtılabilir.
