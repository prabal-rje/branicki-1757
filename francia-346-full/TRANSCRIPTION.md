<a name="francia-346-the-transcription-of-the-cipher-rows"></a>

# Francia 346. A guide to the cipher rows

My [transcriptions](transcription/) cover 1,026 rows from 42 records. Each of the 61 files represents one manuscript page.
Use the folio and row to find the corresponding plaintext.

[Files](#the-files) · [Row labels](#how-to-read-a-file) · [Notation](#the-marks) · [Mixed-sign pages](#mixed-sign-pages) · [Uncertain rows](#uncertain-rows) · [Credit](#credit)

## The files

| Group | Records | Pages | Rows |
| --- | ---: | ---: | ---: |
| [Barberini-Ceva letters](README.md#the-numbers), R5626 to R5659 with the published key | 22 | 35 | 539 |
| [Other digit cipher](README.md#three-letters-about-a-priory), R5634, R5638, R5639 | 3 | 6 | 86 |
| [Early letter R75](r75.md) | 1 | 2 | 35 |
| [Madrid, Vienna and Brussels](#mixed-sign-pages) | 16 | 18 | 366 |
| **Total** | **42** | **61** | **1,026** |

The 43 digit files follow `<record>_f<folio>_digits.txt` and contain 660 rows from 26 records.
The early letter contributes 27 rows on [folio 081r](transcription/R75_f081r_digits.txt) and eight on [folio 081v](transcription/R75_f081v_digits.txt).
The [R75 reading](r75.md) covers only the recto.

The 18 files with digits and cursive signs follow `<record>_f<folio>_signs.txt`.
The [nine records added on 13 November 2026](README.md#nine-records-with-a-decipherment-of-the-time), [second readings](rereads.md) and other early leaves (R74 and R76 to R84) have no separate files here.

## How to read a file

Four header lines begin with `#`. Each subsequent line contains a row label, a space and the cipher row.
For example, `C01` in [R5626_f154r_digits.txt](transcription/R5626_f154r_digits.txt) corresponds to "R5626, f. 154r, C01" in [r5626.md](r5626.md).

The record pages give the decryption. See also the [reading without the published key](key-and-key-free-read/READ-digit.md) and the [comparison](check.md).

## The marks

| Mark | Meaning |
| --- | --- |
| Digit | One cipher digit |
| `[7?]` | Doubtful digit |
| `[a\|b?]`, for example `[7\|3?]` | Two or more readings for one sign. The decryption takes the leftmost reading. |
| `[?]` | One unread sign |
| `[overwritten glyph]`, `[X-shaped sign]`, `[V-shaped sign]` | One sign without a digit reading |
| `[unresolved cipher run]`, `[illegible]`, `[overwritten cipher signs: illegible]`, `[glyph count disputed]` | Unread passage of unknown length |
| `[gap: cleartext dropped]` | Omitted clear text |
| A note ending in `not a baseline digit`, `[rule to the right]` or `[sublinear strokes: attachment indistinct]` | A page mark that occupies no digit position |
| `⟦ ... ⟧` around a row | Uncertain row |
| Lower-case letter in a signs file | One cursive sign, `a`, `c`, `d`, `e`, `f`, `g`, `h`, `l`, `m`, `n`, `p`, `q`, `r`, `t`, `u`, `w`, `x`, `y` or `z` |
| `D` | Tall D-shaped sign on [R5674 f. 425r](transcription/R5674_f425r_signs.txt), C13 |
| `Z` | Seven with a small open ring above its top bar |
| `#` inside a row | One crossed-out position, omitted from the reading |

On [R5672 f. 420r](transcription/R5672_f420r_signs.txt), the Brussels scribe's looped `8` resembles `d`.
The transcription keeps the shape. The decryption uses `8`.

[Back to top](#francia-346-a-guide-to-the-cipher-rows)

## Mixed-sign pages

The 1633 to 1634 correspondence includes ten pages from Madrid, seven from Vienna and one from Brussels.
The active count excludes crossed-out positions.
Seven clear passages interrupt the cipher on R5681 f. 445r. They occupy no sign positions here.

| Record | Place | Folio | Rows | Positions | Crossed out | Active |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| [R5667](r5667.md) | Madrid | [402r](transcription/R5667_f402r_signs.txt) | 19 | 1,309 | 2 | 1,307 |
| [R5672](r5672.md) | Brussels | [420r](transcription/R5672_f420r_signs.txt) | 16 | 1,035 | 0 | 1,035 |
| [R5673](r5673.md) | Madrid | [422r](transcription/R5673_f422r_signs.txt) | 16 | 1,121 | 2 | 1,119 |
| [R5674](r5674.md) | Vienna | [425r](transcription/R5674_f425r_signs.txt) | 28 | 1,814 | 0 | 1,814 |
| [R5675](r5675.md) | Madrid | [427r](transcription/R5675_f427r_signs.txt) | 31 | 2,223 | 2 | 2,221 |
| [R5675](r5675.md) | Madrid | [427v](transcription/R5675_f427v_signs.txt) | 10 | 623 | 3 | 620 |
| [R5676](r5676.md) | Madrid | [431r](transcription/R5676_f431r_signs.txt) | 30 | 2,239 | 6 | 2,233 |
| [R5677](r5677.md) | Vienna | [433r](transcription/R5677_f433r_signs.txt) | 22 | 1,413 | 0 | 1,413 |
| [R5678](r5678.md) | Madrid | [436r](transcription/R5678_f436r_signs.txt) | 25 | 1,744 | 11 | 1,733 |
| [R5679](r5679.md) | Madrid | [441r](transcription/R5679_f441r_signs.txt) | 30 | 1,923 | 0 | 1,923 |
| [R5679](r5679.md) | Madrid | [441v](transcription/R5679_f441v_signs.txt) | 12 | 756 | 5 | 751 |
| [R5680](r5680.md) | Vienna | [443r](transcription/R5680_f443r_signs.txt) | 18 | 1,277 | 0 | 1,277 |
| [R5681](r5681.md) | Vienna | [445r](transcription/R5681_f445r_signs.txt) | 15 | 1,073 | 0 | 1,073 |
| [R5682](r5682.md) | Vienna | [448r](transcription/R5682_f448r_signs.txt) | 18 | 1,347 | 0 | 1,347 |
| [R5683](r5683.md) | Vienna | [450r](transcription/R5683_f450r_signs.txt) | 12 | 840 | 0 | 840 |
| [R5684](r5684.md) | Vienna | [452r](transcription/R5684_f452r_signs.txt) | 17 | 1,187 | 0 | 1,187 |
| [R5685](r5685.md) | Madrid | [454r](transcription/R5685_f454r_signs.txt) | 28 | 1,782 | 4 | 1,778 |
| [R5686](r5686.md) | Madrid | [456r](transcription/R5686_f456r_signs.txt) | 19 | 1,138 | 20 | 1,118 |
| **Total** | | | **366** | **24,844** | **55** | **24,789** |

<a name="doubts"></a>

## Uncertain rows

Two pages account for all 41 rows marked as uncertain.
They are the 20 rows of [R5642 f. 246r](transcription/R5642_f246r_digits.txt) and the 21 rows of [R5657 f. 342r](transcription/R5657_f342r_digits.txt).

The earlier transcription marked 46 rows.
The five additional marks on [R5648 f. 279v](transcription/R5648_f279v_digits.txt) were on C01, C07, C11, C16 and C17.

On R5642 f. 246r, R5656 f. 337r and R5657 ff. 342r and 342v, sixes are common and eights rare.
Some sixes may be eights. The [second readings](rereads.md) use separate transcriptions of those pages.

## Credit

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
[DECODE](https://de-crypt.org/decrypt-web/RecordsView/) (DECRYPT) supplied the images for [R75](https://de-crypt.org/decrypt-web/RecordsView/75), [R5626](https://de-crypt.org/decrypt-web/RecordsView/5626), R5634 to R5640, R5642, R5643, R5645 to R5659, R5667 and R5672 to R5686.
The images do not appear here.

Mihály Héder and Beáta Megyesi, ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt 2022.

[Francia 346](README.md) · [Back to top](#francia-346-a-guide-to-the-cipher-rows)
