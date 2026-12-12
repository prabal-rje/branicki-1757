# Francia 346: the transcription of the cipher rows

The files in `transcription/` are my own transcription of the DECODE images. They hold the cipher rows of each cipher page of the 22 records R5626 to R5659, the three records R5634, R5638 and R5639, and the three Madrid records R5673, R5676 (page 2) and R5678 (page 1), one line for each row.

The decode lines of the record pages `r5626.md` to `r5659.md`, `r5634.md`, `r5638.md`, `r5639.md`, `r5673.md`, `r5676.md`, `r5678.md`, the key-free read and `check.md` use these rows.

## Credit

- **DECODE**, the database of historical ciphers of the DECRYPT project: records R5626, R5634 to R5640, R5642, R5643, R5645 to R5659, R5673, R5676 and R5678. Record pages: https://de-crypt.org/decrypt-web/RecordsView/ followed by the record number, for example https://de-crypt.org/decrypt-web/RecordsView/5626.
- **The archive:** Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
- **The database:** Héder and Megyesi (2022), "The DECODE Database of Historical Ciphers and Keys: Version 2", HistoCrypt, https://doi.org/10.3384/ecp188397.
- No DECODE image is published.

## The files

- 44 files, one for each cipher page: 41 digit files (`<record>_f<folio>_digits.txt`) and 3 mixed-sign files (`<record>_f<folio>_signs.txt`). They hold 696 rows of 28 records (35 files / 539 rows for the 22 published-key records, 6 files / 86 rows for R5634, R5638 and R5639, and 3 files / 71 rows for the Madrid 1633 records R5673, R5676 page 2 and R5678 page 1).
- The three Madrid 1633 files are `R5673_f422r_signs.txt` (16 rows, 1,121 sign slots), `R5676_f431r_signs.txt` (30 rows, 2,239 sign slots) and `R5678_f436r_signs.txt` (25 rows, 1,744 sign slots).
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
| a lowercase letter (in `_signs.txt` files) | one lowercase cursive letter sign (`a`, `c`, `d`, `e`, `f`, `g`, `h`, `l`, `m`, `n`, `p`, `q`, `r`, `t`, `u`, `w`, `x`, `y`, `z`) |
| `Z` (in `_signs.txt` files) | the numeral 7 with a small open ring above its top bar |
| `#` (in `_signs.txt` files) | one scribal strike-out or crossed-out character slot on the page; omitted from the decoded rows |

## Doubts

- 46 rows are tentative: every row of R5642 f. 246r and of R5657 f. 342r, and 5 rows of R5648 f. 279v.
- On R5642 f. 246r, R5656 f. 337r and R5657 ff. 342r–v, 8 is rare and 6 is common. So I may read some 8s as 6 there. `rereads.md` decodes a later transcription of these pages; its rows are not here.
