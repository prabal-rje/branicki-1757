<a name="francia-346-the-later-letters-the-check-of-the-frozen-read"></a>

# Francia 346. Testing the first key on 22 later records

A key inferred from 13 letters recovered 6,930 of 7,576 single-letter tokens in the later records.
It got 98.8% of the displayed single letters right. Across all graded outputs, the figure is 61.2%.

[Comparison](#what-i-compared) · [Letters](#letter-scores) · [Tokens](#all-displayed-tokens) · [Boundaries](#boundaries) · [By record](#by-record) · [Limits](#limits) · [Separate leaves](#separate-decipherment-leaves) · [Additional records](#tests-on-the-additional-records-of-13-november) · [Interlinear text](#comparison-with-interlinear-plaintext) · [Credits](#credits)

<a name="1-what-was-compared"></a>

## What I compared

I fixed the [ciphertext-only key](../francia-346-leaves/key.tsv) at 01:27 on 12 November 2026 (UTC−3).
Eight of the 22 records contributed earlier transcriptions to that fit.
They were R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648.
The other 14 were held out.

I applied the key unchanged to the [22 records](README.md#the-numbers).
The model treats a lone `6` as a word space and a lone `2` as a null.
It displays letters for 69 of the 80 possible pairs and gaps for the other 11.

I fixed the [539 rows](key-and-key-free-read/READ-digit.md) at 17:00.
At about 17:05 I opened Lasry's key for this comparison.
The [declaration](key-and-key-free-read/DECLARE.md) lists what I knew from the earlier work.
A repeat of the first reading reproduced all 539 rows exactly.

The reference applies Lasry's key to the same unverified machine transcription of the DECODE images.
I reconstructed boundaries with the settings of the [earlier comparison](../francia-346-leaves/check.md).
Both checks use CypherSolver's readings of 22 and 23 October 2026 for two pairs.
Code `88` gives *del* in place of *quel*. Code `33` gives *gli*.

<a name="2-the-letters"></a>

## Letter scores

**Precision** divides correct letters by displayed single-letter tokens.
**Recovery** uses all reference single-letter tokens.
I grouped the records by code counts before opening the published key.

| Records | Reference letters | Displayed | Precision | Recovery | Single letters in graded output |
| --- | ---: | --- | --- | --- | --- |
| All 22 | 7,576 | 92.6% (7,017) | 98.8% (6,930 of 7,017) | 91.5% | 62.0% (7,017 of 11,324) |
| The 12 that fit | 4,874 | 94.1% (4,585) | 98.8% (4,532 of 4,585) | 93.0% | 63.7% (4,585 of 7,194) |
| The 6 that differ | 2,017 | 92.1% (1,858) | 98.7% (1,833 of 1,858) | 90.9% | 58.4% (1,858 of 3,179) |
| The 4 too small to judge | 685 | 83.8% (574) | 98.4% (565 of 574) | 82.5% | 60.4% (574 of 951) |
| 8 used in fitting | 3,309 | 94.3% (3,122) | 99.0% (3,091 of 3,122) | 93.4% | 65.5% (3,122 of 4,767) |
| 14 held out | 4,267 | 91.3% (3,895) | 98.6% (3,839 of 3,895) | 90.0% | 59.4% (3,895 of 6,557) |

- All 87 errors come from `07`. The inferred key gives *l* where the published key gives *h*, as in the earlier test.
- The six records with unusual counts and the twelve with similar counts have nearly identical letter precision.
  The letter assignments do not explain the difference in counts.
- Many doubtful digits reduce the number of displayed letters in the four short tests.

<a name="3-all-shown-tokens"></a>

## All displayed tokens

The inferred key prints a letter for 11,743 pairs. Of these, 419 touch a doubtful digit or an unmapped position.
The reference classifies the remaining 11,324 as follows.

| Reference class | Displayed tokens |
| --- | ---: |
| correct letter | 6,930 |
| incorrect letter (all code 07) | 87 |
| a syllable, shown as its first letter | 250 |
| a syllable, shown as another letter | 1,237 |
| a null | 707 |
| no reference code at these boundaries | 2,113 |

Of all graded tokens, 6,930 of 11,324 (61.2%) show the correct letter.
The corresponding share was 65.7% in the first test on 13 records.

<a name="4-the-cut"></a>

## Boundaries

The starting position and length match on 11,373 of 14,448 reference tokens (78.7%).
The first model allows no three-digit codes. After a triple it can misread every pair up to the next space.

The reference for this comparison has 1,054 triples, 332 with a CypherSolver value and 722 without one.
It masks doubtful digits and short suspect passages as the first reading did.
The [full reading](README.md#the-numbers) takes the first alternative for a doubtful digit and keeps the short passages, giving 1,154 triples.

[Back to top](#francia-346-testing-the-first-key-on-22-later-records)

<a name="5-by-record"></a>

## By record

| Record | Reference letters | Precision | Single letters in graded output |
| --- | ---: | --- | --- |
| [R5626](r5626.md) | 450 | 99.8% (402 of 403) | 63.4% (403 of 636) |
| [R5635](r5635.md) | 308 | 98.6% (290 of 294) | 68.9% (294 of 427) |
| [R5636](r5636.md) | 823 | 99.4% (787 of 792) | 68.9% (792 of 1,150) |
| [R5637](r5637.md) | 618 | 99.1% (582 of 587) | 68.1% (587 of 862) |
| [R5640](r5640.md) | 477 | 98.9% (457 of 462) | 67.1% (462 of 689) |
| [R5642](r5642.md) | 331 | 97.8% (265 of 271) | 44.0% (271 of 616) |
| [R5643](r5643.md) | 20 | 100.0% (16 of 16) | 50.0% (16 of 32) |
| [R5645](r5645.md) | 142 | 98.6% (137 of 139) | 65.0% (139 of 214) |
| [R5646](r5646.md) | 539 | 98.0% (487 of 497) | 55.4% (497 of 897) |
| [R5647](r5647.md) | 28 | 95.5% (21 of 22) | 44.9% (22 of 49) |
| [R5648](r5648.md) | 585 | 98.2% (536 of 546) | 59.2% (546 of 922) |
| [R5649](r5649.md) | 279 | 97.3% (255 of 262) | 63.7% (262 of 411) |
| [R5650](r5650.md) | 516 | 99.0% (480 of 485) | 61.7% (485 of 786) |
| [R5651](r5651.md) | 704 | 99.4% (662 of 666) | 61.3% (666 of 1,087) |
| [R5652](r5652.md) | 411 | 99.2% (375 of 378) | 60.3% (378 of 627) |
| [R5653](r5653.md) | 121 | 99.1% (115 of 116) | 68.6% (116 of 169) |
| [R5654](r5654.md) | 150 | 97.9% (139 of 142) | 63.4% (142 of 224) |
| [R5655](r5655.md) | 389 | 98.4% (359 of 365) | 63.5% (365 of 575) |
| [R5656](r5656.md) | 223 | 97.9% (188 of 192) | 62.3% (192 of 308) |
| [R5657](r5657.md) | 370 | 98.7% (297 of 301) | 57.4% (301 of 524) |
| [R5658](r5658.md) | 75 | 98.5% (66 of 67) | 68.4% (67 of 98) |
| [R5659](r5659.md) | 17 | 100.0% (14 of 14) | 66.7% (14 of 21) |

R5642 has the smallest share of letter codes (44.0%).
Folio 246r has many sixes and few eights. Some apparent sixes may be eights.

<a name="6-limits"></a>

## Limits

- A digit error in the shared transcription affects both readings.
- On four earlier records the reconstructed and published boundaries gave scores within 0.5 percentage points.
- The check excludes 927 reference tokens containing doubtful digits.
- The scoring treats *u* and *v* as one letter, and *i* and *j* as one.

The comparison ran once and changed neither the key nor the rows of the first reading.

<a name="7-a-check-against-the-decipherment-leaves"></a>

## Separate decipherment leaves

Three records contain Italian decipherments on separate leaves.
For this test I used the decryption with the published key.
I joined the letters in each text, aligned the two strings by edit distance and divided the matching letters by the shorter length.
For the control I used a different record's decipherment, cut to the same length.

| Record | Leaf | Letters on leaf, in decryption | Agreement | Control |
| --- | --- | --- | ---: | ---: |
| [R5626](r5626.md) | f. 155r | 870, 848 | 58.0% | 31.7% |
| [R5637](r5637.md) | f. 212v | 1,221, 1,023 | 71.1% | 33.6% |
| [R5646](r5646.md) | f. 269r | 1,891, 1,088 | 78.7% | 48.9% |

The cursive leaves also have unverified machine transcriptions.
Five other prose leaves may be decipherments (R5642, R5645, R5648, R5649 and R5651).
Large differences in length or high control scores leave these cases unresolved.

[Back to top](#francia-346-testing-the-first-key-on-22-later-records)

<a name="8-the-frozen-read-on-the-records-added-on-13-november"></a>

## Tests on the additional records of 13 November

I applied the same key, boundaries and rules to 22 records marked "Inline Plaintext: Yes".
By then I knew the published key. I kept the 12 November model unchanged.

| Record | Displayed single letters | Precision | Letter share | Pages meeting the criteria |
| --- | ---: | --- | ---: | --- |
| [R5627](r5627.md) | 534 | 99.8% (533) | 67.0% | 2 of 2 |
| [R5628](r5628.md) | 895 | 99.3% (889) | 68.6% | 2 of 2 |
| [R5629](r5629.md) | 485 | 98.1% (476) | 63.2% | 2 of 2 |
| [R5630](r5630.md) | 240 | 98.8% (237) | 68.2% | 1 of 1 |
| [R5631](r5631.md) | 479 | 99.4% (476) | 66.7% | 1 of 1 |
| [R5632](r5632.md) | 378 | 97.9% (370) | 70.7% | 0 of 1 |
| [R5633](r5633.md) | 857 | 99.6% (854) | 69.6% | 1 of 2 |
| [R5641](r5641.md) | 16 | 100.0% (16) | 41.0% | 0 of 1 |
| [R5644](r5644.md) | 60 | 96.7% (58) | 61.9% | 1 of 1 |

The eight records with enough text for a comparison have similar precision to the first 22.

### When two keys agree on the wrong cipher

The [other thirteen](README.md#thirteen-records-in-another-cipher) are R5634, R5638, R5639, R5660 to R5666 and R5669 to R5671.
The two keys agree on 99.2% to 100% of apparent single-letter codes.
They assign the same letter to most pairs even in a different cipher.
The letter share falls to 32% to 44%, against 62% to 71% for the readable group.

The page test fails on 23 of 24 pages in the group from R5660 to R5671.
R5666 f. 398v has too few runs (17) to judge.
Five of six pages in R5634, R5638 and R5639 pass.

For these thirteen records, [both comparisons](README.md#evidence-for-the-cipher-groups) include 117 cipher rows labelled as text as well as the rows labelled as cipher.

<a name="9-against-the-decipherment-of-the-time"></a>

## Comparison with interlinear plaintext

I compared each reading with the clerk's text above the cipher rows.
Both sides use machine transcriptions. The measure and control follow the [separate-leaf test](#separate-decipherment-leaves).
Percentages in parentheses are controls.

| Record | Clerk's letters | Published key (control) | First reading (control) |
| --- | ---: | --- | --- |
| [R5627](r5627.md) | 1,090 | 81.8% (34.1%) | 69.7% (40.5%) |
| [R5628](r5628.md) | 1,573 | 74.8% (31.3%) | 65.1% (33.3%) |
| [R5629](r5629.md) | 1,092 | 77.1% (36.3%) | 65.7% (39.1%) |
| [R5630](r5630.md) | 505 | 82.4% (30.3%) | 72.4% (40.6%) |
| [R5631](r5631.md) | 823 | 73.8% (32.7%) | 67.1% (31.0%) |
| [R5632](r5632.md) | 688 | 73.2% (32.8%) | 67.5% (36.3%) |
| [R5633](r5633.md) | 1,628 | 77.5% (33.3%) | 74.2% (38.0%) |
| [R5644](r5644.md) | 157 | 63.7% (37.0%) | 57.1% (42.9%) |

On these eight records the published key agrees with the clerk on 64% to 82% of letters, against 30% to 37% for the control.

Eleven of the thirteen records in other ciphers have enough text for this test.
Both readings score about as well against other records' decipherments as against their own.

| Reading | Same record | Control | Difference in percentage points |
| --- | ---: | ---: | ---: |
| Published key | 29.7% to 68.7% | 28.3% to 67.0% | −2.3 to +1.7 |
| First reading | | | −3.4 to +1.6 |

R5663 gives the highest scores (68.7% and 67.0%). Its decryption has only 115 letters.
R5641 and R5662 have too little clerk's text (46 and 21 letters).
R5666 has only five such letters beside its cipher rows.

## Credits

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
[DECODE](https://de-crypt.org/decrypt-web/RecordsList) (DECRYPT), R5626 to R5659 and the additional records above.
[CypherSolver](https://github.com/dbourdeau/cyphersolver) supplied the revised values.

George Lasry published his reconstruction on DECODE. His key note is dated 24 October 2020.
See G. Lasry, B. Megyesi and N. Kopal, ["Deciphering papal ciphers from the 16th to the 18th Century"](https://doi.org/10.1080/01611194.2020.1755915),
*Cryptologia* 45(6), 2021 (online 2020).

[Francia 346](README.md) · [Back to top](#francia-346-testing-the-first-key-on-22-later-records)
