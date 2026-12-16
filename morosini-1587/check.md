<a name="morosini-1587-to-1589-the-check-against-the-published-key"></a>

# Morosini, 1587 to 1589. Comparison with the published key

The first reading recovered 80,553 of 110,821 single-letter codes in 35 dispatches.
The largest source of error was the division of the digits into cipher elements.

[Correction](#correction-12-november-2026) · [Scoring](#what-i-compared) · [All records](#results-for-all-35-records) · [Lines](#letter-agreement-by-line) · [Passages](#shorter-passages) · [Codes](#comparison-by-code) · [Boundaries](#where-the-boundaries-differ) · [Artificial letters](#artificial-test-letters) · [Limits](#limits) · [Sources](#sources)

## Correction, 12 November 2026

The first reading used the second-best of 20 initial random starts to set the boundaries.
The rule specified the best start. The reason for the discrepancy is unknown.
I fixed the reading under the stated rule at 16:58 on 12 November 2026 (UTC−3) and scored both readings the same way.

| Measure | First reading | Under the stated rule |
| --- | --- | --- |
| Elements with matching boundaries | 74.4% (91,903 of 123,582) | 74.0% (91,481 of 123,582) |
| Precision on matched single-letter codes | 95.1% (80,553 of 84,667) | 95.2% (80,251 of 84,284) |
| Single-letter codes recovered | 72.7% (80,553 of 110,821) | 72.4% (80,251 of 110,821) |
| Correct code types with at least 3 matched letter tokens | 31 of 34 | 31 of 34 |

The readings differ on 25 of 135 shared code types.
The 12 tests with up to 10,000 tokens followed the rule. The six larger tests remain unchecked for this discrepancy.
All files and the figures below describe the first reading.

<a name="1-what-was-compared"></a>

## What I compared

I completed the [key](key.tsv) and [line-by-line decryption](decryption.txt) by 01:27 on 12 November 2026 (UTC−3).
The comparison ran once, from 01:30 to 01:53. It left the key and plaintext unchanged.
I also read 18 shorter passages independently.

I applied A. Meister's key and George Lasry's partial reconstruction to the DECODE transcriptions.
That reference has 123,582 tokens, including 110,821 single-letter codes.

| Term | How to count it |
| --- | --- |
| Match | Same record, starting position and length as a reference element |
| Correct letter | A matched letter with the reference value. Count *j* and *y* as *i*, *k* as *c*, and *v* and *w* as *u*. |
| Precision | Correct letters divided by matched single-letter codes with a displayed value |
| Recovery | Correct letters divided by all single-letter codes in the reference |

<a name="2-the-numbers-for-all-35-records"></a>

## Results for all 35 records

| Measure | Value |
| --- | --- |
| Elements with matching boundaries | 74.4% (91,903 of 123,582) |
| Matched letter codes that show a value | 100% (84,667 of 84,667) |
| Precision | 95.1% (80,553 of 84,667) |
| Recovery | 72.7% (80,553 of 110,821) |
| Correct tokens across all classes | 65.2% (80,553 of 123,582) |

The same 80,553 letters give 95.1% precision and 72.7% recovery.
The difference comes from the 26,154 reference letters whose boundaries the solver missed.

| Reference class | Tokens | Matched | Correct |
| --- | ---: | ---: | ---: |
| letter (single-letter codes) | 110,821 | 84,667 | 80,553 |
| syllable | 4,610 | 2,776 | 0 |
| word | 5,324 | 3,508 | 0 |
| null | 2,625 | 949 | 0 |
| unresolved | 202 | 3 | 0 |

The solver assigns at most one letter per code, so it cannot recover syllables or words.
It prints a letter for all 949 matched reference nulls.
It treats 680 matched letters, 718 syllables and 1,097 words as nulls.

| Measure | Lowest | Highest |
| --- | --- | --- |
| Precision | R35, 91.4% (1,146 of 1,254) | R31, 96.8% (2,592 of 2,679) and R43, 96.8% (2,881 of 2,977) |
| Recovery | R35, 60.4% (1,146 of 1,896) | R44, 77.0% (1,608 of 2,088) |

[Back to top](#morosini-1587-to-1589-comparison-with-the-published-key)

<a name="3-a-second-view-that-needs-no-cut"></a>

## Letter agreement by line

I joined the letters in each line and aligned them with the corresponding reference line by edit distance.
This comparison gives credit for matching letters even when the code boundaries differ.

| Measure | Value |
| --- | --- |
| Equal letters among aligned pairs | 83.2% (98,964 of 118,881) |
| Reference restricted to letter codes | 87.6% (95,169 of 108,621) |
| Control using the reference line 7 places later | 31.0% (36,533 of 117,814) |
| Control using shuffled reference letters from the same line (3 seeds) | 33.5% (118,636 of 353,868) |

<a name="4-the-windows"></a>

## Shorter passages

Each size uses the solver's initial token count. The three passages at each size start in different records.
Bold precision figures mark the three cases below 75%.

| Window | Records | Precision | Recovery |
| --- | --- | --- | --- |
| 1,000 (1) | R17 | **48.5%** (263 of 542) | 32.5% (263 of 810) |
| 1,000 (2) | R36 | 85.7% (523 of 610) | 64.8% (523 of 807) |
| 1,000 (3) | R58 | 80.8% (449 of 556) | 51.8% (449 of 866) |
| 2,000 (1) | R17 | 87.9% (1,007 of 1,145) | 61.4% (1,007 of 1,639) |
| 2,000 (2) | R36 | 92.1% (1,116 of 1,212) | 68.8% (1,116 of 1,621) |
| 2,000 (3) | R58 | 96.6% (1,281 of 1,326) | 75.0% (1,281 of 1,707) |
| 5,000 (1) | R17 to R18 | 93.1% (2,723 of 2,924) | 66.7% (2,723 of 4,083) |
| 5,000 (2) | R36 to R37 | 95.6% (3,004 of 3,142) | 72.9% (3,004 of 4,122) |
| 5,000 (3) | R57 to R58 | 98.8% (3,302 of 3,341) | 77.2% (3,302 of 4,276) |
| 10,000 (1) | R17 to R19 | 94.2% (5,532 of 5,870) | 67.1% (5,532 of 8,241) |
| 10,000 (2) | R35 to R38 | **71.2%** (4,099 of 5,756) | 49.7% (4,099 of 8,248) |
| 10,000 (3) | R55 to R58 | 98.4% (6,386 of 6,492) | 75.2% (6,386 of 8,487) |
| 20,000 (1) | R17 to R20 | 95.9% (11,865 of 12,372) | 71.2% (11,865 of 16,654) |
| 20,000 (2) | R33 to R38 | 92.7% (11,384 of 12,275) | 68.4% (11,384 of 16,650) |
| 20,000 (3) | R48 to R57 | 94.3% (12,018 of 12,750) | 71.4% (12,018 of 16,830) |
| 50,000 (1) | R17 to R32 | 95.3% (30,591 of 32,084) | 72.6% (30,591 of 42,136) |
| 50,000 (2) | R30 to R44 | **49.5%** (14,941 of 30,177) | 35.6% (14,941 of 42,010) |
| 50,000 (3) | R42 to R58 | 95.2% (30,946 of 32,515) | 73.3% (30,946 of 42,205) |
| All 35 records | R17 to R58 | 95.1% (80,553 of 84,667) | 72.7% (80,553 of 110,821) |

**Three searches settled on the wrong key.** In windows 1,000 (1), 10,000 (2) and 50,000 (2), the random starts agreed.
The display rule still gave values for 98.4% to 99.0% of all tokens and 99.8% to 100% of matched letter codes.

| Window | Tokens with a value | Correct code types |
| --- | ---: | ---: |
| 1,000 (1) | 1,008 of 1,024 | 8 of 25 |
| 10,000 (2) | 10,467 of 10,583 | 19 of 31 |
| 50,000 (2) | 51,744 of 52,262 | 13 of 34 |

In window 50,000 (2) the key swaps *o* with *a* and *l* with *n*.
The same records reach 91% to 97% precision when read with the full collection.
Window 20,000 (2) contains all the records in 10,000 (2) and reaches 92.7% precision.

Exclude those three wrong keys. The remaining pairs differ in recovery by at most 13.0, 8.1 and 0.7 percentage points at the respective sizes.
At 20,000 tokens the three scores span 3.0 points.
Across the remaining passages of at least 2,000 tokens, precision ranges from 87.9% to 98.8% and recovery from 61.4% to 77.2%.

[Back to top](#morosini-1587-to-1589-comparison-with-the-published-key)

<a name="5-my-key-against-the-published-key"></a>

## Comparison by code

For each type with at least three matched letter tokens, I compared the inferred value with the most frequent reference letter.
**31 of 34 types agree.** The [code table](key_check.tsv) accounts for all 4,114 letter errors, including one rare dotted code.

| Code | Most frequent reference letter | Inferred value | Errors |
| --- | --- | --- | ---: |
| `2` | a | i | 3,398 |
| `1` | r | null | 679 |
| `07` | p | e | 36 |
| `1'` (dotted, below the three-token threshold) | r | null | 1 |

I suspected the first error before the comparison. The letter *i* accounts for 19.9% of the displayed letters (24,643 of 123,854), against about 10% in Italian.
[R18 p1 l08](reading.md#r18-page-1) reads "delai chiesi" for *della chiesa*, "of the church".

Three other cases fall outside this letter comparison.

- **`8`**, alone or followed by any digit, is a null in the printed key.
  The solver assigns letters to these codes, including *e* for `8` (1,445 tokens).
- **`56`** is a word code. The solver treats it as a null (1,555 tokens).
- **Dotted triples** represent words and names in the printed key. The solver leaves five such codes without a value.
  It turns other dotted digits into one- or two-digit letter codes.

<a name="6-why-the-cut-fails"></a>

## Where the boundaries differ

The printed key uses one, two and three digits for letters. Undotted triples include `212` for *a* and `171` for *i*.
The solver accepts three digits only when the middle digit has a dot.

| Reference element | Tokens | Matched boundaries |
| --- | ---: | --- |
| one digit, letter | 26,435 | 63.5% (16,797) |
| two digits, letter | 73,848 | 91.9% (67,869) |
| three digits without a dot, letter | 10,520 | 0% (0) |
| two digits, syllable | 4,608 | 60.2% (2,776) |
| two digits, word | 3,346 | 66.6% (2,228) |
| three digits with a dot, word | 1,978 | 64.7% (1,280) |
| null, one or two digits | 2,625 | 36.2% (949) |

These rows cover the listed forms. The reference also has 18 other letter tokens, two other syllable tokens and 202 unresolved tokens.

- All 10,520 undotted three-digit letters split incorrectly (8.5% of all tokens).
  In 6,426 cases the solver takes a pair followed by a single digit.
  For example, `212` becomes `21` and `2`, giving *ai* instead of *a*.
- The solver joins 9,638 one-digit letters to a neighbour. It splits 3,457 two-digit codes into single digits.
- Two-digit syllable codes include *et* (and), *con* (with) and *qu*.
  Short words include *che* (that), *per* (for) and *non* (not).

The resulting reading has 135,052 tokens, 9.3% more than the reference count of 123,582.

[Back to top](#morosini-1587-to-1589-comparison-with-the-published-key)

<a name="7-the-artificial-test-letters"></a>

## Artificial test letters

Before the comparison, I made artificial letters ("twins") using the code forms inferred by the solver.
I used five twins per size from 1,000 to 50,000 tokens and three at full length.

Each twin column gives the range. Real passages follow the [order above](#shorter-passages). An asterisk marks a wrong key.

| Size | Twin precision | Twin recovery | Real precision | Real recovery | Mean real recovery |
| --- | --- | --- | --- | --- | --- |
| 1,000 | 93.8% to 99.7% | 81.1% to 90.2% | 48.5%\*, 85.7%, 80.8% | 32.5%\*, 64.8%, 51.8% | 49.7% |
| 2,000 | 97.2% to 99.9% | 86.3% to 95.9% | 87.9%, 92.1%, 96.6% | 61.4%, 68.8%, 75.0% | 68.4% |
| 5,000 | 99.3% to 100% | 91.5% to 95.8% | 93.1%, 95.6%, 98.8% | 66.7%, 72.9%, 77.2% | 72.3% |
| 10,000 | 99.4% to 99.9% | 94.0% to 96.6% | 94.2%, 71.2%\*, 98.4% | 67.1%, 49.7%\*, 75.2% | 64.0% |
| 20,000 | 99.7% to 100% | 94.5% to 96.6% | 95.9%, 92.7%, 94.3% | 71.2%, 68.4%, 71.4% | 70.3% |
| 50,000 | 99.6% to 100% | 94.5% to 96.0% | 95.3%, 49.5%\*, 95.2% | 72.6%, 35.6%\*, 73.3% | 60.5% |
| All 35 records | 99.6% to 99.9% | 95.4% to 95.8% | 95.1% | 72.7% | 72.7% |

Mean recovery by size ranges from 49.7% to 72.7% for the real letters. Twin recovery ranges from 81.1% to 96.6%.
The three wrong keys lower the real means at 1,000, 10,000 and 50,000 tokens. No twin produced a wrong key.

The artificial tests overstate performance on the real letters. Two details matter when comparing the scores.

- They share the solver's code forms. Their boundaries match in 86.2% to 97.2% of cases, against 63.5% to 76.5% for the real passages.
- The denominators differ. The twin tests include nulls and word codes in recovery. The real tests count only single-letter codes.

<a name="8-limits"></a>

## Limits

The reference itself has an estimated 1% to 3% letter error rate.
Where the digits allow several divisions, the reference chooses one.

Of the 41 tokens that cannot match, 23 lack a corresponding position and 18 contain `?` or `%`.
R17 contains 371 instances of `%` absent from the reference figures. It appears in the first window at every size.

A 1,000-token window contains only 807 to 866 letter codes.
The counts give the scale of each percentage. This comparison does not test the [names and translations](reading.md) individually.

## Sources

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 18/3 ([R17](https://de-crypt.org/decrypt-web/RecordsView/17)) and Francia 22 (R18 to R22, R27 to R49, R51, R52 and R55 to R58).
DECODE (DECRYPT) records follow the pattern `https://de-crypt.org/decrypt-web/RecordsView/<number>`.

A. Meister, *Die Geheimschrift im Dienste der päpstlichen Kurie* (Paderborn, 1906), pp. 393 to 394, no. 40.
George Lasry's partial reconstruction accompanies [R18](https://de-crypt.org/decrypt-web/RecordsView/18) (October 2020).

[Morosini](README.md) · [Back to top](#morosini-1587-to-1589-comparison-with-the-published-key)
