<a name="francia-346-the-key-table-and-the-frozen-key-free-read"></a>

# Francia 346. Sources for the key and the first reading

The [key table](key.tsv) gives the source and confidence grade of each value.
Its last column shows what the solver recovered before I consulted the published key for these 22 records.

[Files](#the-files) · [Chronology](#chronology) · [Key](#reading-the-key-table) · [Results](#coverage-and-counts) · [Terms](#terms-in-the-report) · [Limits](#limits) · [Credits](#credits)

## The files

| File | Contents |
| --- | --- |
| [key.tsv](key.tsv) | Value used in the [record pages](../), grade, source, published value and first reading |
| [DECLARE.md](DECLARE.md) | Rules specified before counting the new pages |
| [READ-digit.md](READ-digit.md) | The first reading, with measurements and all 539 rows |
| [Key inferred from 13 records](../../francia-346-leaves/key.tsv) | Ciphertext-only result used for the test |

<a name="the-order-of-events"></a>

## Chronology

The times below come from my notes of 12 November 2026 (UTC−3). There is no independent timestamp or hash record here.

| Time | Event |
| --- | --- |
| 01:27 | I fixed the key inferred from R74 to R78 and earlier transcriptions of R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648. |
| Before the test | The [first reading and comparison](../../francia-346-leaves/) were public. The [declaration](DECLARE.md#prior-knowledge) lists results I already knew. |
| 16:12 | I specified how to apply that key to the later records. |
| 17:00 | I fixed the readings of the 22 records. |
| About 17:05 | I opened the published key for these records. The [comparison](../check.md) and [later readings](../README.md) followed. |

<a name="the-key-of-the-decode-keytsv"></a>

## Reading the key table

George Lasry, Beáta Megyesi and Nils Kopal (2020) give 61 pairs, 40 for letters and 21 for syllables.
From Lasry's readings, CypherSolver reconstructed the lone `6` as a space and the ten `2x` pairs as nulls (`targets/ceva1632/cipher.py`).

Its reading of 22 and 23 October 2026 changes `88` from *quel* to *del* and adds *gli* for `33`.
The published key gives no three-digit values.

| Three-digit entries | Source |
| --- | --- |
| 14 certain and 7 probable | Values adopted by CypherSolver |
| 6 conjectures | Adopted values that conflict with these letters |
| 19 more conjectures | CypherSolver readings of 1632 decipherments, never adopted |
| 1 unresolved | CypherSolver withdrew `129` (*regno*) in favour of `171`. |

The 25 conjectures form the largest group. See the [tests for these grades](../README.md#the-grades-of-the-code-values-second-pass).
In the last column, `·` means the earlier key displayed no letter for a pair.

<a name="the-numbers"></a>

## Coverage and counts

The [first reading](../check.md) gets 98.8% of displayed single letters right (6,930 of 7,017).
All 87 errors come from `07` (*l* for *h*).
Single letters account for only 62.0% of the graded tokens (7,017 of 11,324).

With the published key, [10,081 of 10,919 tokens](../README.md#the-numbers) had a value on the first pass (92.3%).
The second pass assigned 515 three-digit occurrences a value (142 certain, 131 probable, 242 conjectural).
Another 639 remain open. Coverage rose to 10,245 of 10,919 tokens (93.8%).

<a name="words-in-the-frozen-files"></a>

## Terms in the report

| Term | Meaning |
| --- | --- |
| `one2` | The 13 records used to fit the first key |
| `all` | Those 13 plus the six appendix records in the [earlier key table](../../francia-346-leaves/key.tsv) |
| `H6` | A lone `6` separates words, a lone `2` is a null and the other digits form pairs. |
| Twin | An artificial text with a known key |
| `P5` | The fraction of runs between consecutive sixes that have odd length, counting only runs without a two |
| Earlier reading | The [first study](../../francia-346-leaves/) that inferred the key from ciphertext |

## Limits

The test used unverified machine transcriptions of DECODE images. The [cipher rows](../transcription/) are available separately.
This collection does not include the programs used to read and score the text.

A. Leman (1920) consulted the Barberini library's minutes of the cipher dispatches to Ceva.
I have not identified which letters those minutes cover.

## Credits

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
[DECODE](https://de-crypt.org/decrypt-web/RecordsList) (DECRYPT) supplied the images.
[CypherSolver](https://github.com/dbourdeau/cyphersolver) supplied additional values in `targets/ceva1632`.

George Lasry published his reconstruction on DECODE. His key note is dated 24 October 2020.
See G. Lasry, B. Megyesi and N. Kopal, ["Deciphering papal ciphers from the 16th to the 18th Century"](https://doi.org/10.1080/01611194.2020.1755915),
*Cryptologia* 45(6), 2021 (online 2020).

[Francia 346](../README.md) · [Back to top](#francia-346-sources-for-the-key-and-the-first-reading)
