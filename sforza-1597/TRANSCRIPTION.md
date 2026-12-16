<a name="sforza-chancery-letters-nine-records-the-transcription-of-the-cipher-rows"></a>

# Cipher signs in the nine Sforza records

I transcribed 454 rows from the DECODE images. The [12 files](transcription/) cover nine records from cartella 1597.

[Files](#the-files) · [Notation](#the-marks) · [Uncertainties](#doubts) · [Credit](#credit)

These rows support the readings of [R5425 to R5430](r5425-r5430/reading.md), [R5463](r5463/second-read/reading.md) and [R5464 with R5465](r5464-r5465/reading.md).
The earlier readings of [R5463](r5463/), [R5464](r5464/) and [R5465](r5465/) use [Daniel Bourdeau's transcriptions](README.md#credits). Those files remain with CypherSolver.

## The files

Each file contains the ciphertext of one page or face. A lone `p` in the filename indicates a single page.
The address sides of R5425 and R5426 (page 2) contain no cipher.
Page 2 of R5465 spans two faces.

| Record | Transcription | Rows | Plaintext |
| --- | --- | ---: | --- |
| R5425 | [Page 1](transcription/R5425_p1_signs.txt) | 53 | [R5425](r5425-r5430/reading.md#record-5425-r5425-p1) |
| R5426 | [Page 1](transcription/R5426_p1_signs.txt) | 46 | [R5426](r5425-r5430/reading.md#record-5426-r5426-p1) |
| R5427 | [Single page](transcription/R5427_p_signs.txt) | 25 | [R5427](r5425-r5430/reading.md#record-5427-r5427-p) |
| R5428 | [Single page](transcription/R5428_p_signs.txt) | 24 | [R5428](r5425-r5430/reading.md#record-5428-r5428-p) |
| R5429 | [Single page](transcription/R5429_p_signs.txt) | 19 | [R5429](r5425-r5430/reading.md#record-5429-r5429-p) |
| R5430 | [Single page](transcription/R5430_p_signs.txt) | 22 | [R5430](r5425-r5430/reading.md#record-5430-r5430-p) |
| R5463 | [Single page](transcription/R5463_p_signs.txt) | 37 | [Second reading](r5463/second-read/reading.md) |
| R5464 | [Page 1](transcription/R5464_p1_signs.txt) · [Page 2](transcription/R5464_p2_signs.txt) | 49 + 34 | [Joint reading](r5464-r5465/reading.md) |
| R5465 | [Page 1](transcription/R5465_p1_signs.txt) · Page 2 [left](transcription/R5465_p2-left_signs.txt) and [right](transcription/R5465_p2-right_signs.txt) | 46 + 58 + 41 | [Joint reading](r5464-r5465/reading.md) |

The filenames follow the pattern `<record>_p<page>_signs.txt`.

The first three lines start with `#`. Each subsequent line gives a row label, any flag and the signs, separated by spaces.
Labels such as `L01` and `M01a` match the rows in `decryption.txt`.
The flags are `(interlinear)`, `(margin)` and `(cancelled)`.

Of 438 main rows, one has a line through it. Another 16 rows appear between lines or in the margin.
Each of the 24,716 sign tokens gives one character in its decoded row.

## The marks

| Mark | Meaning |
| --- | --- |
| `G012` | One sign shape across the nine records |
| `G012{...}` | A feature of the sign, such as `{3}`, `{dots?}` or `{faint}` |
| `G012?`, `[G012?]` | Uncertain sign label |
| `[G012\|G020?]` | Two candidates for one sign. The reading uses the more likely one on the left. |
| `G012\|G020` | Uncertain match between pages. The reading uses the left label. |
| `[G012~G020]` | Touching ink, possibly several signs. The reading gives no character. |
| `[gap]`, `[gap:U01]` | Unreadable passage of unknown length |
| `[cleartext]` | Position of omitted clear words |
| `<del>` ... `</del>` | Signs struck through on the page |
| `_` | Wider space |
| `/` | Seam in the image of R5425 page 1 |
| `[at:J01]`, `[above:I01]` | Position of a separate row |

In a group of joined signs, `x` means an unlabelled stroke. The arrows `↑` and `↓` mark upper and lower parts at the same position.

## Doubts

The 432 uncertain tokens include 359 labels with `?` and 73 instances of joined ink.
A second inspection covered selected signs on nine pages.
It excluded page 2 of R5464 and both faces of page 2 of R5465.

## Credit

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
[DECODE](https://de-crypt.org/decrypt-web/RecordsView/) (DECRYPT) supplied the images for R5425 to R5430, R5463, R5464 and R5465.
See [R5425](https://de-crypt.org/decrypt-web/RecordsView/5425) for an example. The images do not appear here.

Héder and Megyesi (2022), ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt.

[Nine Sforza letters](README.md) · [Back to top](#cipher-signs-in-the-nine-sforza-records)
