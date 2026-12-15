# Morosini R31 (1587): transcription of the cipher rows

The files in `transcription/` hold my own clean-room transcription of the six DECODE images of record R31. I read every cipher row directly from the archival scans without opening any earlier transcription or key file.

## Credit

- DECODE, the database of historical ciphers of the DECRYPT project: record R31 (https://de-crypt.org/decrypt-web/RecordsView/31).
- The archive: Archivio Apostolico Vaticano, Segreteria di Stato, Francia 22, ff. 325r-325v, 327r-327v, and 329r-329v (stamped 172, 173, and 174).
- The database: Héder and Megyesi (2022), "The DECODE Database of Historical Ciphers and Keys: Version 2", HistoCrypt, https://doi.org/10.3384/ecp188397.
- No DECODE image is copied or published in this repository.

## The files

- Six per-page files hold one cipher row per line:
  - `R31_f325r_digits.txt` (Page 1, f. 325r): 22 rows, 1,336 encoded glyphs.
  - `R31_f325v_digits.txt` (Page 2, f. 325v): 10 rows (9 full rows plus 1 short closing row), 559 encoded glyphs and 2 illegible slots.
  - `R31_f327r_digits.txt` (Page 3, f. 327r): 22 rows, 1,438 encoded glyphs and 2 illegible slots.
  - `R31_f327v_digits.txt` (Page 4, f. 327v): 22 rows, 1,389 encoded glyphs.
  - `R31_f329r_digits.txt` (Page 5, f. 329r): 22 rows, 1,335 encoded glyphs and 1 illegible slot.
  - `R31_f329v_digits.txt` (Page 6, f. 329v): 22 rows, 1,323 encoded glyphs and 1 illegible slot.
- One combined file, `R31_digits.txt`, joins all six pages in folio order with `#` divider lines. It holds 120 cipher rows (7,380 encoded glyphs plus 6 illegible slots, 7,386 glyph positions in all).
- Comment lines start with `#`. Cipher lines carry no numeric row prefixes so the Morosini parser (`load_morosini_r31`) can read each file directly.
- Clear text and page marks are left out: the heading on f. 327r ("Del s. Car.l Morosini. 23. d'Ottobre. da Bles"), folio numbers, Vatican stamps, adjacent-page gutter edges, and the horizontal closing flourish after f. 325v row 10.

## The marks

- `0` to `9`: one plain cipher digit (7,296 in all).
- `d^.` (for example `6^.` or `1^.`): one digit with a foreground dot above it (80 in all: `6^.` 31, `1^.` 23, `2^.` 12, `9^.` 6, `3^.` 3, `4^.` 2, `7^.` 2, `5^.` 1).
- `d_` (for example `9_`): one digit with a deliberate horizontal bar across its lower stem (4 in all, every one a `9_`: f. 325v row 1, f. 327r row 6, f. 327v row 12, and f. 329v row 18 `[9_?]`).
- `[d?]` (for example `[2?]` or `[9_?]`): one doubtful digit read through ink damage or heavy bleed-through (28 in all).
- `[?]` or row-initial `(?)`: one completely illegible glyph under an ink blot or smear (6 in all). Row 3 of f. 329v starts with `(?)` instead of `[?]` because `load_morosini_r31()` skips lines that begin with `[`.

## Bleed-through and doubts

- The six pages come from three double-sided leaves (ff. 325r/v, 327r/v, and 329r/v). Iron-gall ink bleeds through from the opposite side as backward-slanted (`\`) strokes, while foreground writing slants forward (`/`).
- I verified every superscript dot, every horizontal bar, and every dense collision against the horizontally flipped opposite side of the same leaf. That cross-check filtered out verso bleed-through dots, removed two false `7_` bars on f. 327r caused by `4`s on f. 327v, and separated true cursive `8`s from `2`s crossed by verso ink.
- Most doubts sit in a few ink blots and heavy bleed-through collisions:
  - f. 325r: 11 `[d?]` on rows 2, 5, 6, 8, and 9 (all in the upper zone opposite f. 325v; rows 10 to 22 have no doubts).
  - f. 325v: 5 `[d?]` and 2 `[?]` on rows 3, 4, and 6 (including the ink blot on row 6 that bleeds through to f. 325r row 6).
  - f. 327r: 1 `[2?]` at the end of row 1 (open-bottom arch) and 2 `[?]` in the row 8 ink blot (opposite f. 327v row 8).
  - f. 327v: no doubtful glyphs remain after 4x and 5x verification.
  - f. 329r: 6 `[d?]` and 1 `[?]` on rows 3, 8, 14, 16, 18, and 19 (including the row 18 ink blot opposite f. 329v row 18).
  - f. 329v: 1 `(?)` at the start of row 3 (smear opposite f. 329r row 3), 3 `[d?]` in the row 18 ink blot (`[9?][9_?][1?]`), and 2 `[d?]` in the row 20 bleed-through collision (`[0?][2?]`).
