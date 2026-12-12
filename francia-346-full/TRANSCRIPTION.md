# Francia 346: the transcription of the cipher rows

The files in `transcription/` are my own transcription of the DECODE images. They hold the cipher rows of each cipher page of the 22 records R5626 to R5659, the three records R5634, R5638 and R5639, and the 16 Madrid, Vienna and Brussels records R5667 and R5672 to R5686, one line for each row.

The decode lines of the record pages `r5626.md` to `r5659.md`, `r5634.md`, `r5638.md`, `r5639.md`, `r5667.md`, `r5672.md` to `r5686.md`, the key-free read and `check.md` use these rows.

## Credit

- **DECODE**, the database of historical ciphers of the DECRYPT project: records R5626, R5634 to R5640, R5642, R5643, R5645 to R5659, R5667 and R5672 to R5686. Record pages: https://de-crypt.org/decrypt-web/RecordsView/ followed by the record number, for example https://de-crypt.org/decrypt-web/RecordsView/5626.
- **The archive:** Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
- **The database:** Héder and Megyesi (2022), "The DECODE Database of Historical Ciphers and Keys: Version 2", HistoCrypt, https://doi.org/10.3384/ecp188397.
- No DECODE image is published.

## The files

- 59 files, one for each cipher page: 41 digit files (`<record>_f<folio>_digits.txt`) and 18 mixed-sign files (`<record>_f<folio>_signs.txt`). They hold 991 rows of 41 records (35 files / 539 rows for the 22 published-key records, 6 files / 86 rows for R5634, R5638 and R5639, and 18 files / 366 rows for the 16 Madrid, Vienna and Brussels 1633 to 1634 records R5667 and R5672 to R5686).
- The 18 mixed-sign files are:
  - Madrid (10 files): `R5667_f402r_signs.txt` (19 rows, 1,309 sign slots), `R5673_f422r_signs.txt` (16 rows, 1,121 sign slots), `R5675_f427r_signs.txt` (31 rows, 2,223 sign slots), `R5675_f427v_signs.txt` (10 rows, 623 sign slots), `R5676_f431r_signs.txt` (30 rows, 2,239 sign slots), `R5678_f436r_signs.txt` (25 rows, 1,744 sign slots), `R5679_f441r_signs.txt` (30 rows, 1,923 sign slots), `R5679_f441v_signs.txt` (12 rows, 756 sign slots), `R5685_f454r_signs.txt` (28 rows, 1,782 sign slots) and `R5686_f456r_signs.txt` (19 rows, 1,138 sign slots).
  - Vienna (7 files): `R5674_f425r_signs.txt` (28 rows, 1,814 sign slots), `R5677_f433r_signs.txt` (22 rows, 1,413 sign slots), `R5680_f443r_signs.txt` (18 rows, 1,277 sign slots), `R5681_f445r_signs.txt` (15 rows, 1,073 sign slots, plus 7 inline clear-text breaks), `R5682_f448r_signs.txt` (18 rows, 1,347 sign slots), `R5683_f450r_signs.txt` (12 rows, 840 sign slots) and `R5684_f452r_signs.txt` (17 rows, 1,187 sign slots).
  - Brussels (1 file): `R5672_f420r_signs.txt` (16 rows, 1,035 sign slots; keeps visual `d` for the Brussels scribe's looped-ascender form of digit `8`).
- Four header lines start with `#`. Then each row is one line: its label, a space and the row.
- The label is the row of the decode line: `C01` in `R5626_f154r_digits.txt` is the line "R5626, f. 154r, C01" of `r5626.md`.
- The nine records of 13 November, the pages of `rereads.md` and the leaves R74 to R84 have no file here.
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

- 46 rows are tentative: every row of R5642 f. 246r and of R5657 f. 342r, and 5 rows of R5648 f. 279v.
- On R5642 f. 246r, R5656 f. 337r and R5657 ff. 342r–v, 8 is rare and 6 is common. So I may read some 8s as 6 there. `rereads.md` decodes a later transcription of these pages; its rows are not here.
