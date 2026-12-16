<a name="morosini-r31-1587-transcription-of-the-cipher-rows"></a>

# Morosini R31, 1587. Guide to the cipher rows

I transcribed both sides of three leaves directly from the six scans, without consulting earlier transcriptions or keys.
The [combined file](transcription/R31_digits.txt) contains 120 rows and 7,386 positions.

[The files](#the-files) · [The marks](#the-marks) · [Bleed-through and doubts](#bleed-through-and-doubts) · [Credit](#credit)

## The files

| Page | Folio and transcription | Rows | Encoded signs | Illegible | Doubtful readings |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [325r](transcription/R31_f325r_digits.txt) | 22 | 1,336 | 0 | 11 |
| 2 | [325v](transcription/R31_f325v_digits.txt) | 10 | 559 | 2 | 5 |
| 3 | [327r](transcription/R31_f327r_digits.txt) | 22 | 1,438 | 2 | 1 |
| 4 | [327v](transcription/R31_f327v_digits.txt) | 22 | 1,389 | 0 | 0 |
| 5 | [329r](transcription/R31_f329r_digits.txt) | 22 | 1,335 | 1 | 6 |
| 6 | [329v](transcription/R31_f329v_digits.txt) | 22 | 1,323 | 1 | 5 |
| | **[All six pages](transcription/R31_digits.txt)** | **120** | **7,380** | **6** | **28** |

Doubtful readings count among the encoded signs. Folio 325v has nine full rows and a short closing row.
Each line holds one cipher row without a number. `#` starts comments and separates pages in the combined file.

The files omit the heading "Del s. Car.l Morosini. 23. d'Ottobre. da Bles" on f. 327r.
They also omit folio numbers, Vatican stamps, the gutter and the horizontal flourish after f. 325v, row 10.

## The marks

| Mark | Meaning | Count |
| --- | --- | ---: |
| `0` to `9` | Plain digit | 7,296 |
| `d^.` | Dot above the digit | 80 |
| `d_` | Bar across the lower stem, always `9_` | 4 |
| `[d?]` | Doubtful digit, such as `[2?]` or `[9_?]` | 28 |
| `[?]` or initial `(?)` | Illegible sign | 6 |

The dotted digits are `6^.` (31), `1^.` (23), `2^.` (12), `9^.` (6), `3^.` (3), `4^.` (2), `7^.` (2) and `5^.` (1).

The barred nines appear on f. 325v row 1, f. 327r row 6, f. 327v row 12 and f. 329v row 18.
The last is doubtful, `[9_?]`.

The parser `load_morosini_r31()` skips lines beginning with `[`.
For that reason, f. 329v row 3 begins with `(?)`.

## Bleed-through and doubts

The iron-gall ink shows through from the other side. Its strokes lean backwards (`\`), while the writing on the page leans forwards (`/`).
I checked every dot, bar and dense overlap against a mirror image of the other side.

That comparison ruled out stray dots and two apparent `7_` signs on f. 327r caused by fours on f. 327v.
It also distinguished cursive eights from twos crossed by ink from the back.

| Folio | Where the readings are uncertain |
| --- | --- |
| 325r | Rows 2, 5, 6, 8 and 9, opposite the upper part of f. 325v. Rows 10 to 22 are clear. |
| 325v | Rows 3, 4 and 6. The blot on row 6 shows through on f. 325r. |
| 327r | An open arch at the end of row 1 gives `[2?]`. A blot hides two signs on row 8 opposite f. 327v row 8. |
| 327v | No doubts remain at 4× and 5× magnification. |
| 329r | Rows 3, 8, 14, 16, 18 and 19. The blot on row 18 overlaps f. 329v row 18. |
| 329v | A smear opposite f. 329r row 3 obscures the first sign of row 3. Row 18 has `[9?][9_?][1?]` and row 20 has `[0?][2?]`. |

## Credit

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 22, ff. 325r to 325v, 327r to 327v and 329r to 329v (stamps 172, 173 and 174).
[DECODE R31](https://de-crypt.org/decrypt-web/RecordsView/31), DECRYPT. The images do not appear here.

Mihály Héder and Beáta Megyesi, ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt 2022.

[Morosini](README.md) · [Back to top](#morosini-r31-1587-guide-to-the-cipher-rows)
