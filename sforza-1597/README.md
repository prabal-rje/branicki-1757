<a name="sforza-chancery-letters-in-cipher-milan-partial-reads"></a>

# Nine Sforza chancery letters in cipher

One correspondent asks for a letter in a very light cipher. Others write of a league, the lordship of Milan and a plea for pardon.
All nine readings are partial.

[Readings and tests](#readings-and-comparisons) · [Limits](#open-questions) · [Files](#the-files) · [Dates](#dates) · [Credits](#credits) · [Sources](#source-and-terms)

These letters belong to the Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
The number 1597 identifies the box. The passages give parts of some dates, but no year.

<a name="what-is-read"></a>

## Readings and comparisons

| Records | Italian and English | Evidence |
| --- | --- | --- |
| R5425 to R5430 | [Proposals for a league](r5425-r5430/reading.md), Milan, his Majesty, his Holiness, the Swiss and Bern | [Six-record check](r5425-r5430/check.md) |
| R5463 | [Writing in cipher](r5463/reading.md), practice and experience, Zohane Antonio da Pavia. [Second reading](r5463/second-read/reading.md) | [First check and competing key](r5463/check.md) · [Second check](r5463/second-read/check.md) |
| R5464 | [A defensive league](r5464/reading.md), the Pope, troops and secrecy | [First check](r5464/check.md) |
| R5465 | A letter from Naples names Antonio da Trezo. The first reading gives only fragments. | [First check](r5465/check.md) |
| R5464 and R5465 | [Second reading under a shared key](r5464-r5465/reading.md) | [Joint check](r5464-r5465/check.md) |

The first three individual readings use Daniel Bourdeau's transcriptions. The other three use my own.
I recovered the keys from ciphertext without consulting key sheets or decipherments of these letters.

### Coverage and accuracy

A **sign** is one written symbol in the transcription. **Coverage** is the share of signs with a displayed letter.
For example, the joint reading supplies 8,186 letters for 8,691 signs (94.2%). No independent key confirms those predictions.

| Reading | Manuscript signs | Coverage | Starts in the leading group | Accuracy on simulated letters |
| --- | ---: | ---: | --- | --- |
| R5463, first | 1,372 | 78.0% | 16 of 50 fresh starts, 17 for a competing solution | 86% to 90% on four of five, one wrong key |
| R5463, second | 1,137 | 97.6% | 94 of 100 | 87% mean over five |
| R5464, first | 3,249 | 86.4% | 36 of 50 fresh starts | 90% to 95% on four of five, one wrong key |
| R5465, first | 5,828 | 68.0% | 31 of 50 fresh starts | No simulation |
| R5464 and R5465, second | 8,691 | 94.2% (93.4% and 94.7%) | 66 of 100 | 94% mean over five |
| R5425 to R5430 | 14,888 | 87.1% | 52 of 100 | 95% mean over five |

For the simulations, I enciphered Italian prose with a known key and passed it through a simulated sign reader.
The final column measures the share of displayed letters that matched the original text.

On 7 November 2026 I used the structure of key sheet no. 14 from Bourdeau's transcription to design these tests.
It supplied counts of signs per letter, nulls, doubled letters and word signs, without assigning letter values to the manuscripts.
This predates the decision to work from ciphertext alone. The simulations use one writer and one key structure.
A different structure in the manuscripts could lower accuracy.

### Independent checks

Where two transcriptions of the same page both yield a letter, they agree on 93% to 97% of those positions.
This covers R5463, R5464 and page 1 of R5465.
Aligning different pages gives 49% to 69%. The two second-reading checks give the counts.

For a blind test, two language models each saw the output and two shuffled copies, without names, dates or sources.
Under criteria set in advance, both found Italian sentences in each second reading and in R5425 to R5430.
The first reading of R5465 yielded isolated passages.

| Text | Estimated share of displayed letters that made sense in context |
| --- | --- |
| First readings | R5463, 65% to 75%. R5464, 65% to 70%. R5465, about 55%. |
| Second readings | R5463, about 87% and 72%. R5464, about 75%. R5465, about 70%. |
| R5425 to R5430 | 40% to 69% |
| Simulations with 94% to 95% of displayed letters correct | 55% to 70% |

[Back to top](#nine-sforza-chancery-letters-in-cipher)

<a name="what-stays-open"></a>

## Open questions

- **Evidence.** No key sheet or clear text verifies these readings. The machine transcriptions and individual words still need comparison with the manuscript. The two transcriptions of R5465 page 2 do not align.
- **Shared keys.** The tests are consistent with one key for R5425 to R5430. Two page pairs gave too little evidence. For R5464 and R5465, one test favours a common key and the other is inconclusive. The first readings use separate keys.
- **Competing solutions.** Another key for the first R5463 reading scores nearly as well. Even shuffled signs yield letters at 30% to 58% of positions.
- **The language model.** On my transcriptions, the key alone reproduces 92.0% to 97.2% of the displayed letters. The model supplies context for the rest and is separate from these files.
- **Names.** The model learned from printed Milanese dispatches of the 1460s and 1470s. Familiar names such as Bern offer little independent evidence. "Antonio da Trezo" and "Zohane Antonio da Pavia" are absent from the training text.
- **Other records.** The same method gave no reading for R5437, R5443 to R5445, R5447 and R5467 in this box.

## The files

Each folder contains a line-by-line `decryption.txt`, `key.tsv` and `check.md`.
All except the [first R5465 reading](r5465/) also have a bilingual `reading.md`.
The [transcription guide](TRANSCRIPTION.md) explains the [rows](transcription/) I used in the later readings.

The later folders also include a fitted table. Check the column names before comparing them.

| Table | `weight` | Other column |
| --- | --- | --- |
| [R5425 to R5430](r5425-r5430/channel.tsv) | Share of a label's occurrences | `emission` gives the probability of the sign given the letter |
| [R5463](r5463/second-read/channel.tsv) and [R5464 with R5465](r5464-r5465/channel.tsv) | Probability of the sign given the letter | `share_of_label` gives the share of the label's occurrences in the reading |

Each `check.md` defines its columns and credits the sources for the TSVs, which have no credit headers.

## Dates

The readings date to 12 November 2026. The second readings and the pages for R5425 to R5430 appeared here on 13 November 2026.

The [sealed file](sforza-1597-a-sealed-2026-11-12.tar.gpg) preserves an earlier reading of R5425 to R5430 from 12 November 2026.
It uses symmetric AES-256 encryption in GnuPG. When the passphrase is published to establish the date, the command is `gpg --decrypt sforza-1597-a-sealed-2026-11-12.tar.gpg`.

[Back to top](#nine-sforza-chancery-letters-in-cipher)

## Credits

Daniel Bourdeau first read part of R5464 on 7 November 2026.
By his count, 27% of letters fell in words of at least four letters. He identified the main letter values.
The first key here agrees with his on 87% of the signs. He also identified "desideroso", "sperare" and "perche" in R5463.

[CypherSolver](https://github.com/dbourdeau/cyphersolver), target `sforza1597`, supplies his sign transcriptions from DECODE images.
The first readings refer to these external files. Pull request 494 reproduced their coverage by applying the three keys to the catalogue's own tokens.

| Record | External file |
| --- | --- |
| R5463 | `targets/sforza1597/ctts/r5463_best/tokens.txt` |
| R5464 | `targets/sforza1597/ctts/r5464_best/tokens.txt` |
| R5465 | `targets/sforza1597/ctts/r5465_best/tokens.txt` |
| R5425 to R5430, comparison only | `targets/sforza1597/ctts/a_best/tokens.txt` |

## Source and terms

Thanks to DECODE, the database of historical ciphers of the DECRYPT project, and the Archivio di Stato di Milano.
The DECODE records are 5425 to 5430, 5463, 5464 and 5465, with additional tests on 5437, 5443, 5444, 5445, 5447 and 5467.
The archive holds the originals in Carteggio Sforzesco, cartella 1597. DECODE images are for research only. This repository contains no images.

[All collections](../README.md) · [Back to top](#nine-sforza-chancery-letters-in-cipher)
