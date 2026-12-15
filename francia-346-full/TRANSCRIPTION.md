# Francia 346: the transcription of the cipher rows

The files in `transcription/` are my own transcriptions of the DECODE images. They cover the early leaf R75 (ff. 081r and 081v) and 25 other digit records between R5626 and R5659. They also cover 16 mixed-sign records from Madrid, Vienna and Brussels (R5667 and R5672 to R5686).

Use the row labels to compare the transcriptions with the decodes in `r5626.md` to `r5659.md`, `r5667.md` and `r5672.md` to `r5686.md`. See also the key-free read and `check.md`. The earlier decode in [r75.md](r75.md) covers only f. 081r.

## Credit

- **DECODE**, the DECRYPT project's database of historical ciphers, provides the images for [R75](https://de-crypt.org/decrypt-web/RecordsView/75), [R5626](https://de-crypt.org/decrypt-web/RecordsView/5626), R5634 to R5640, R5642, R5643, R5645 to R5659, R5667 and R5672 to R5686. To open another record, append its number to `https://de-crypt.org/decrypt-web/RecordsView/`.
- **The archive:** Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
- **The database:** Héder and Megyesi (2022), "The DECODE Database of Historical Ciphers and Keys: Version 2", HistoCrypt, https://doi.org/10.3384/ecp188397.
- No DECODE image is published.

## The files

The 61 files hold 1,026 cipher rows from 42 records. Each file covers one cipher page.

- The 43 digit files (`<record>_f<folio>_digits.txt`) hold 660 rows from 26 records.
  - The 22 published-key records between R5626 and R5659 account for 539 rows in 35 files.
  - R5634, R5638 and R5639 account for 86 rows in 6 files.
  - R75 contributes 35 rows in 2 files. [Folio 081r](transcription/R75_f081r_digits.txt) has 27 rows and [folio 081v](transcription/R75_f081v_digits.txt) has 8.
- The 18 mixed-sign files (`<record>_f<folio>_signs.txt`) hold 366 rows from the 16 Madrid, Vienna and Brussels records of 1633 to 1634.
  - Madrid (10 files): `R5667_f402r_signs.txt` (19 rows, 1,309 sign slots), `R5673_f422r_signs.txt` (16 rows, 1,121 sign slots), `R5675_f427r_signs.txt` (31 rows, 2,223 sign slots), `R5675_f427v_signs.txt` (10 rows, 623 sign slots), `R5676_f431r_signs.txt` (30 rows, 2,239 sign slots), `R5678_f436r_signs.txt` (25 rows, 1,744 sign slots), `R5679_f441r_signs.txt` (30 rows, 1,923 sign slots), `R5679_f441v_signs.txt` (12 rows, 756 sign slots), `R5685_f454r_signs.txt` (28 rows, 1,782 sign slots) and `R5686_f456r_signs.txt` (19 rows, 1,138 sign slots).
  - Vienna (7 files): `R5674_f425r_signs.txt` (28 rows, 1,814 sign slots), `R5677_f433r_signs.txt` (22 rows, 1,413 sign slots), `R5680_f443r_signs.txt` (18 rows, 1,277 sign slots), `R5681_f445r_signs.txt` (15 rows, 1,073 sign slots, plus 7 inline clear-text breaks), `R5682_f448r_signs.txt` (18 rows, 1,347 sign slots), `R5683_f450r_signs.txt` (12 rows, 840 sign slots) and `R5684_f452r_signs.txt` (17 rows, 1,187 sign slots).
  - Brussels (1 file): `R5672_f420r_signs.txt` (16 rows, 1,035 sign slots; keeps visual `d` for the Brussels scribe's looped-ascender form of digit `8`).

## How to read a file

- Four header lines start with `#`. Each subsequent line contains a row label, a space and one cipher row.
- For example, `C01` in `R5626_f154r_digits.txt` corresponds to "R5626, f. 154r, C01" in `r5626.md`.
- The nine records of 13 November, the pages of `rereads.md` and the other early leaves (R74 and R76 to R84) have no file here.
- Clear text is not copied. `[gap: cleartext dropped]` stands in its place.

## The marks

| Mark | Meaning |
| --- | --- |
| a digit | one cipher digit |
| a digit with `?` in brackets, for example `[7?]` | one doubtful digit |
| `[a\|b?]`, for example `[7\|3?]` | one sign with two or more readings; the decode takes the left one |
| `[?]` | one sign that I do not read |
| `[overwritten glyph]`, `[X-shaped sign]`, `[V-shaped sign]` | one sign that I do not read as a digit |
| `[unresolved cipher run]`, `[illegible]`, `[overwritten cipher signs: illegible]`, `[glyph count disputed]` | a stretch not read, of unknown length |
| `[gap: cleartext dropped]` | clear text stood here; the file does not copy it |
| a note that ends in `not a baseline digit`, `[rule to the right]`, `[sublinear strokes: attachment indistinct]` | a mark on the page that is not a digit; it takes no place |
| `⟦ ... ⟧` around a row | a row that I mark as tentative |
| a lowercase letter (in `_signs.txt` files) | one lowercase cursive letter sign (`a`, `c`, `d`, `e`, `f`, `g`, `h`, `l`, `m`, `n`, `p`, `q`, `r`, `t`, `u`, `w`, `x`, `y`, `z`); in Brussels `R5672_f420r_signs.txt`, `d` marks the scribe's looped-ascender form of digit `8` |
| `D` (in `R5674_f425r_signs.txt`) | one rare tall D-shaped sign on the page (C13) |
| `Z` (in `_signs.txt` files) | the numeral 7 with a small open ring above its top bar |
| `#` (in `_signs.txt` files) | one scribal strike-out or crossed-out character slot on the page; omitted from the decoded rows |

## Doubts

- The files mark 41 rows as tentative. These are all 20 rows of R5642 f. 246r and all 21 rows of R5657 f. 342r.
- The earlier transcription marked 46 rows. On R5648 f. 279v, rows C01, C07, C11, C16 and C17 no longer carry the mark.
- On R5642 f. 246r, R5656 f. 337r and R5657 ff. 342r–v, 8 is rare and 6 is common. So I may read some 8s as 6 there. `rereads.md` decodes a later transcription of these pages; its rows are not here.
