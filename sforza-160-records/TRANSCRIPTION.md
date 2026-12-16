<a name="sforza-chancery-letters-160-more-records-the-transcription-of-the-cipher-rows"></a>

# How to read the Sforza sign labels

I transcribed 1,148 cipher rows from 48 pages in 41 of the 160 DECODE records.
Each [file](transcription/) represents one page listed in the [page index](README.md#every-page-that-reads).

[Files](#the-files) · [Notation](#the-marks) · [Uncertainties](#doubts) · [Credit](#credit)

## The files

The files follow the pattern `<record>_p<page>_signs.txt`.
Three lines starting with `#` give the source and cartella. [R5582](transcription/R5582_p1_signs.txt) has four header lines.
Each following line gives a row label (`C01`, `C02`, ...) and the signs, separated by spaces.

The rows omit words written in clear. The folder excludes the pages read with CypherSolver's keys.

## The marks

| Mark | Meaning |
| --- | --- |
| `BO`, `U01`, `CL01` | Capitals with optional digits name a sign shape on this page only. |
| Single ASCII character | On [R5422 page 1](transcription/R5422_p1_signs.txt), each character represents one of the [52 sign shapes](key-r5422-page1.tsv). |
| `\|` | On R5422, a clear phrase in Latin or Italian interrupts the cipher here. |
| `?` | I could not identify the sign. |

## Doubts

Small strokes and dots distinguish some signs. Two labels may denote one sign, or one label may cover two signs.

- [R5582 page 1](transcription/R5582_p1_signs.txt) covers only rows 1 to 16.
- [R5501 page 1](transcription/R5501_p1_signs.txt) has 1,077 sign labels and two `?` marks. The [reading](records/r5501.md) counts 1,078 signs. The difference of one remains unexplained.
- The headers for R5297 [page 1](transcription/R5297_p1_signs.txt) and [page 2](transcription/R5297_p2_signs.txt) give cartella 1591. The [record](records/r5297.md) gives 1598. The correct shelfmark remains open.

## Credit

Archivio di Stato di Milano, Carteggio Sforzesco.
[DECODE](https://de-crypt.org/decrypt-web/RecordsView/) (DECRYPT) supplied the images for the pages between R5297 and R5584.
See [R5521](https://de-crypt.org/decrypt-web/RecordsView/5521) for an example. The images do not appear here.

Héder and Megyesi (2022), ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt.

[Sforza records](README.md) · [Back to top](#how-to-read-the-sforza-sign-labels)
