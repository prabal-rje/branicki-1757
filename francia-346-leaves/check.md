<a name="francia-346-the-check-against-the-published-key"></a>

# Francia 346. Comparison with George Lasry's key

The first reading recovered 6,953 of 7,474 single-letter codes in 13 records.
The printed output also includes 3,579 graded tokens that represent something other than a single letter.

[Reference](#reference-text) · [Cipher](#structure-of-the-cipher) · [Codes](#comparison-by-code) · [Letters](#letters-and-other-outputs) · [Boundaries](#boundaries) · [Alignment](#letter-agreement-by-record) · [Passages](#names-and-passages) · [Appendix](#six-additional-records) · [Tests](#artificial-test-letters) · [Limits](#limits) · [Sources](#sources)

<a name="1-what-was-compared"></a>

## Reference text

I fixed the [key](key.tsv), [decryption](decryption.txt) and [readings](reading.md) at 01:27 on 12 November 2026 (UTC−3).
The comparison ran once, from 01:40 to 02:00. It left the key and plaintext unchanged.

I applied Lasry's published key to the same digits.
Lasry's readings supply the boundaries for R74, R77 and R78. For R75 I used the third [CypherSolver](https://github.com/dbourdeau/cyphersolver) reading.
I reconstructed the boundaries for R76 and the later leaves from the key.

Two reference values come from CypherSolver's comparison with contemporary decipherments on 22 and 23 October 2026.
Neither change affects the verdict.

| Code | Published value | Value used in the check | Inferred value |
| --- | --- | --- | --- |
| `88` | quel | del | i |
| `33` | absent | gli | l |

<a name="2-the-cipher-as-my-read-found-it-and-as-the-key-has-it"></a>

## Structure of the cipher

| Part | Inferred from the digits | The published key |
| --- | --- | --- |
| Word space | a lone 6 | 6 (no code holds a 6) |
| Nulls | a lone 2 | every pair 2x |
| Pairs | 80 pair codes, one letter each | 61 pair codes for letters and syllables such as che (that), per (for) and di (of) |
| Long codes | none | a prefix digit and a pair for words and names |

The reference contains the following classes.

| Class | Tokens |
| --- | ---: |
| letter | 7,474 |
| word space | 1,936 |
| syllable | 1,793 |
| null | 1,648 |
| three-digit code, unknown value | 445 |
| three-digit code, a word | 243 |
| three-digit code, a name | 92 |
| a doubtful digit (not graded) | 1,041 |
| unused pair in the published readings | 10 |

<a name="3-my-key-against-the-published-key"></a>

## Comparison by code

The [comparison table](key_check.tsv) gives all 80 inferred pairs, including both values for `88` and `33`.

| Reference class | Types | Displayed | What the solver prints |
| --- | ---: | ---: | --- |
| Letter | 40 | 40 | 39 correct. It gives *l* for `07`, which represents *h*. |
| Syllable | 22 | 19 | One letter per pair. In 205 cases this is the first letter of the syllable. |
| Null | 8 | 4 | A letter for a pair beginning with `2` |
| False pair | 10 | 6 | A letter for a pair absent from the key |
| **Total** | **80** | **69** | **39 correct** |

Eight false pairs join a word space to the next digit (`60`, `61`, `63`, `64`, `65`, `67`, `68`, `69`).
The key also lacks `05` and `99`.

The display rule hides 11 codes. They include the nulls `20`, `24`, `27` and `28`,
the syllables `54`, `73` and `94`, and the false pairs `64`, `68`, `69` and `99`.

| Rule | Codes shown | Correct | Share |
| --- | ---: | ---: | --- |
| At least 90% of random starts agree | 69 | 39 | 56.5% |
| The 2 best starts agree | 78 | 39 | 50.0% |
| The 5 best starts agree | 74 | 39 | 52.7% |

Before the check I questioned `14` because it produced unexpected *h* inside Italian words.
The key gives *mi*. I also suspected *l*, *d* and *i* in short words.
Four *l* codes (`21`, `23`, `25` and `29`) are nulls. Two others (`33` and `77`) are syllables.
The *d* code `89` represents *qu*.

[Back to top](#francia-346-comparison-with-george-lasrys-key)

<a name="4-the-letters"></a>

## Letters and other outputs

Precision counts correct letters among displayed reference letters. Recovery counts them among all reference letters.

| Records | Reference letters | Displayed | Precision | Recovery |
| --- | ---: | --- | --- | --- |
| All 13 | 7,474 | 93.8% (7,012) | 99.2% (6,953 of 7,012) | 93.0% (6,953 of 7,474) |
| R74 to R78 | 4,214 | 93.7% (3,947) | 99.2% (3,917 of 3,947) | 93.0% (3,917 of 4,214) |
| The 8 later records | 3,260 | 94.0% (3,065) | 99.1% (3,036 of 3,065) | 93.1% (3,036 of 3,260) |

All 59 errors on single letters come from `07`.

The solver displays 11,101 tokens. Of these, 510 touch a doubtful digit or a position absent from the reference.
Of the remaining 10,591, a total of 6,953 (65.7%) represent the correct letter.

| Reference class | Displayed tokens |
| --- | ---: |
| correct letter | 6,953 |
| incorrect letter | 59 |
| a syllable, shown as its first letter | 205 |
| a syllable, shown as another letter | 1,217 |
| a null | 600 |
| a pair that the key does not use | 1 |
| no code with these boundaries | 1,556 |

| Score | Lowest | Highest |
| --- | --- | --- |
| Precision | R5647, 95.7% (22 of 23) | R5643, 100% (16 of 16) |
| Recovery | R5647, 73.3% (22 of 30) | R77, 97.5% (664 of 681) |

R5643 and R5647 are the smallest records, with 20 and 30 single-letter tokens respectively.

<a name="5-the-cut"></a>

## Boundaries

A match requires the same starting position and length.
The boundaries agree for 82.3% of all tokens (11,225 of 13,641).
The rate is 83.1% for R74 to R78 (6,448 of 7,755) and 81.2% for the eight later records (4,777 of 5,886).

| Class | Matching boundaries |
| --- | ---: |
| Letters | 93.8% (7,012 of 7,474) |
| Syllables | 93.6% (1,679 of 1,793) |
| Word spaces | 75.2% (1,456 of 1,936) |
| Nulls | 65.2% (1,074 of 1,648) |
| Three-digit codes | 0% (0 of 780) |

Most of the 480 missing spaces occur where the solver joins `6` to another digit.
After a three-digit code, the pairs fall out of step until the next word space.

<a name="6-a-second-view-that-needs-no-cut"></a>

## Letter agreement by record

I joined the letters of each record and aligned them to the reference by edit distance.
The first two percentages measure agreement among aligned pairs.
The shuffled-word control measures equal letters as a share of all reference letters.

| Records | Equal letters | Different record | Same words shuffled |
| --- | --- | --- | --- |
| All 13 | 74.9% (7,966 of 10,641) | 35.9% | 30.0% |
| R74 to R78 | 75.3% (4,564 of 6,062) | 37.2% | 29.8% |
| The 8 later records | 74.3% (3,402 of 4,579) | 34.2% | 30.4% |

Every record scores above its control. The margin is smallest for R5643, with 41 reference letters after expansion.

### Four independent plaintexts

Four records have a decipherment or clear text independent of the key.
For each reading, the table gives equal letters as a share of aligned pairs.

| Record | Witness | From ciphertext | With Lasry's key |
| --- | --- | --- | --- |
| [R75](../francia-346-full/r75.md) | the decipherment on f. 82r | 76.8% | 95.3% |
| [R76](../francia-346-full/r76.md) | an interlinear decipherment (the plaintext lines of DECODE's transcription) | 66.6% | 87.7% |
| [R5626](../francia-346-full/r5626.md) | a contemporary decipherment | 59.0% | 68.2% |
| [R5637](../francia-346-full/r5637.md) | a contemporary decipherment | 63.5% | 80.6% |

[Back to top](#francia-346-comparison-with-george-lasrys-key)

<a name="7-the-names-phrases-and-stretches"></a>

## Names and passages

The [individual readings](reading.md) compare 21 names and phrases and 22 passages with the reference.

- The key confirms 19 items and supports two in part. It contradicts none.
- In 20 passages, the reference supports every restored content word. One word differs in each of the other two.
- This judgement on individual rows excludes short words such as *di*, *il* and *e*.
  In [R5640](reading.md#r5640-the-disputed-negative), the reference has *no* before a matching word. This reverses the sense.

<a name="8-the-appendix"></a>

## Six additional records

The appendix covers records with somewhat different code frequencies. I fitted a second key to all 19 records.

| Records | Displayed | Precision | Recovery |
| --- | --- | --- | --- |
| R5642, R5645, R5646, R5649, R5650, R5651 | 91.3% of 1,877 reference letters | 97.4% (1,669 of 1,714) | 88.9% |

This key gets 38 of 76 displayed code types right.
It assigns *l* to two letter codes that have other values, `07` (*h*) and `79` (*b*).

<a name="9-my-estimate-before-the-check"></a>

## Artificial test letters

| Measure | Twins | Real |
| --- | --- | --- |
| Correct displayed tokens | 99.3% to 99.8% | 65.7% of graded shown tokens (6,953 of 10,591) |
| Correct displayed code types | 93.8% to 95.0% | 56.5% (39 of 69) |
| Precision on displayed letters | Letters only | 99.2% (6,953 of 7,012) |

Before the comparison I described the artificial tests as optimistic estimates.
They predicted the score on single letters closely.
They omitted syllables, nulls and words, so they missed the errors on about a third of the graded tokens.

<a name="10-limits"></a>

## Limits

- The later records lack a complete independent reference. A mistaken digit can affect both readings.
- On four records with published boundaries, the figures for published and reconstructed boundaries differ by at most 0.5 percentage points.
- The comparison excludes 1,041 reference tokens with doubtful digits.
- In R74 to R78, I could not place 233 of the 5,226 tokens in the published readings on my digits. I excluded these from the score.

## Sources

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
The main reading covers R74 to R78, R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648.
The appendix adds R5642, R5645, R5646, R5649, R5650 and R5651.

DECODE (DECRYPT) uses `https://de-crypt.org/decrypt-web/RecordsView/<number>`, for example [R74](https://de-crypt.org/decrypt-web/RecordsView/74).

George Lasry published his reconstruction on DECODE. His key note is dated 24 October 2020.
See G. Lasry, B. Megyesi and N. Kopal, ["Deciphering papal ciphers from the 16th to the 18th Century"](https://doi.org/10.1080/01611194.2020.1755915),
*Cryptologia* 45(6), 2021 (online 2020).

[Selected leaves](README.md) · [Back to top](#francia-346-comparison-with-george-lasrys-key)
