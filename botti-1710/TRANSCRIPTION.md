<a name="the-botti-letters-the-transcription-of-the-cipher-rows"></a>

# Reading the Botti transcriptions

Each [page file](transcription/) gives my transcription of a DECODE image.
Use the page and row labels to compare the cipher with the [plaintext readings](README.md#letter-index).

[Files](#the-files) · [Page counts](#page-counts) · [Notation](#the-marks) · [Uncertain readings](#doubts) · [Credit](#credit)

## The files

The 191 files contain 2,568 labelled rows from 51 records.
The file name follows the pattern `<record>_<page>_digits.txt`.
For example, [R8660 T003](transcription/R8660_T003_digits.txt) is the third image in DECODE's R8660.
The number gives image order, independent of the manuscript foliation.

The first four lines start with `#` and describe the source and notation.
The rows start with `C01`, `C02` and so on. Compare them with lines `001`, `002` and so on in the [record](records/r8660.md#page-t003).

### Page counts

The [inventory](README.md#the-numbers) counts 189 cipher pages. The transcription files and the individual record pages give a separate count.

| What the record pages show | Files |
| --- | ---: |
| Plaintext rows, including fragments | 147 |
| Fewer than 100 digits | 37 |
| Almost no cipher digits ([R8667 T004](transcription/R8667_T004_digits.txt)) | 1 |
| Unread ([R8618 T002](transcription/R8618_T002_digits.txt)) | 1 |
| Clipped margin ([R8662 T003](transcription/R8662_T003_digits.txt)) | 1 |
| Other notes and unresolved traces | 4 |
| **Total files** | **191** |

Four files document traces or gaps without a continuous cipher sequence.
They cover [R8663 T012](transcription/R8663_T012_digits.txt), [R8693 T003](transcription/R8693_T003_digits.txt),
[R8703 T004](transcription/R8703_T004_digits.txt) and [R8707 T003](transcription/R8707_T003_digits.txt).
The inventory does not identify which files make up its 40 short pages.

## The marks

| Mark | Meaning |
| --- | --- |
| Digit, `.` | Cipher digit or a dot after a code |
| Space | Space in the manuscript |
| `a`, `u` | Letter-like sign among the codes |
| `ω`, `g`, `β` and similar labels | Sign on a page without dots. Its value applies only to that page. See the [sign table](key-page-signs.tsv). |
| `[a\|b?]`, `⟦a\|b?⟧` | Alternative readings of one sign, most likely first |
| `[d?]`, `[?]` | Uncertain sign |
| `⟨...⟩` | Description of a sign |
| `[not copied]` | Omitted words in clear |
| Other `[...]` or `⟦...⟧` | Note on an unread passage, damage or a mark |

## Doubts

Some instances of `10` may represent the sign for *u*. I have not checked this against the images.

On six pages the line numbers in the reading do not always match the transcription labels.
Compare the neighbouring rows on these pages.

| Record | Cipher | Reading |
| --- | --- | --- |
| R8668 | [T003](transcription/R8668_T003_digits.txt) | [Page T003](records/r8668.md#page-t003) |
| R8671 | [T007](transcription/R8671_T007_digits.txt) | [Page T007](records/r8671.md#page-t007) |
| R8680 | [T006](transcription/R8680_T006_digits.txt) | [Page T006](records/r8680.md#page-t006) |
| R8683 | [T002](transcription/R8683_T002_digits.txt) | [Page T002](records/r8683.md#page-t002) |
| R8691 | [T002](transcription/R8691_T002_digits.txt) | [Page T002](records/r8691.md#page-t002) |
| R8707 | [T001](transcription/R8707_T001_digits.txt) | [Page T001](records/r8707.md#page-t001) |

## Credit

British Library, Add MS 20443, papers of Cardinal F. A. Gualterio.
[DECODE](https://de-crypt.org/decrypt-web/RecordsView/) (DECRYPT) supplied the images of R8468 to R8470, R8617, R8618 and the letters from R8659 to R8718.
See [R8659](https://de-crypt.org/decrypt-web/RecordsView/8659) for an example. The images do not appear here.

Mihály Héder and Beáta Megyesi, ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt 2022.

[Botti letters](README.md) · [Back to top](#reading-the-botti-transcriptions)
