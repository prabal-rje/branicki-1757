<a name="decode-record-5465-what-supports-the-read-and-what-does-not"></a>

# R5465. Fragments in the first reading

The first reading of these two Italian pages displays 3,961 letters for 5,828 signs.
Both blind readers found Italian in short passages. The reading remains fragmentary.

[Results](#results) · [Signs](#signs-and-transcription) · [Key](#recovering-the-key) · [Display rule](#which-letters-appear) · [Simulations](#what-the-simulations-can-tell-us) · [Shuffle](#shuffling-signs-while-preserving-pairs) · [Blind readings](#blind-readings) · [Limits](#limits) · [Credits](#credits)

The [plaintext rows](decryption.txt) give the first result. Only the [second reading with R5464](../r5464-r5465/reading.md) has a separate reading page.

<a name="1-in-short"></a>

## Results

| Measure | Value |
| --- | --- |
| Signs analysed | 5,828, in 89 lines on two pages<br>80 sign classes |
| Coverage | 68.0% (3,961 of 5,828) |
| Displayed letters that made sense to two blind readers | about 55% and about 55% |
| Reader estimates as a share of all signs | 37% |
| Initial starts reaching the leading group | 31 of 50 |
| Simulated letters of this size | none |

<a name="2-the-signs"></a>

## Signs and transcription

The [CypherSolver](https://github.com/dbourdeau/cyphersolver) sign reader produced the machine transcription from DECODE images.
I worked from Daniel Bourdeau's `targets/sforza1597/ctts/r5465_best/tokens.txt`.
That external file supplies the sign sequence for a position-by-position comparison.

A sign is one written symbol. A class groups signs under one label (`s00` to `s79`).
Several classes can stand for the same letter.

I used all 89 lines. Line *n* of page 2 corresponds to line 45 + *n* of `tokens.txt`.
The six signs on the last line could represent a stamp, a number or clear writing.

The sign reader can merge, split or miss signs. The error rate for R5465 is unknown.

<a name="3-how-we-found-the-key"></a>

## Recovering the key

I used the [R5464 method](../r5464/check.md#recovering-the-key).
The language model used 1.32 million letters from five volumes of Milanese diplomatic dispatches of the 1460s and 1470s.

The first 50 starts used five keys based on sign counts and 45 random keys.
The next 50 changed 15% of the classes in the best initial key. None used a key sheet or CypherSolver's key.

The leading group contains five distinct keys that agree with the best key at 90% or more of signs.
It attracted 31 of the first 50 starts and 80 of all 100.
Of the 31, 25 gave the best key exactly.

The 20 best results agreed on all 80 classes.
The [key table](key.tsv) lists the highest-scoring key and the most frequent result for each class (`decoded_as`).

<a name="4-the-decode-and-the-display-rule"></a>

## Which letters appear

The best-fitting probability table started from a key that differs from the top key in four classes (3.0% of signs).
The fitted table changed the main letter of 17 classes.
The `decoded_as` column records a different measure, the most frequent result in context.
It differs from `letter` in 19 classes, including 7 where the most frequent result is `null`. The key alone cannot reproduce [decryption.txt](decryption.txt).

The [display rule](../r5464/check.md#which-letters-appear) requires a firm class, agreement across all five readings and a letter probability of at least 0.7.
A middle dot (`·`) marks a withheld letter or one of 207 nulls.

[Back to top](#r5465-fragments-in-the-first-reading)

<a name="5-no-artificial-letters-of-this-size"></a>

## What the simulations can tell us

No simulation matched the 5,828 signs and 80 classes of R5465.
The tests for R5425 to R5430 and R5464 cannot supply an accuracy figure for this record.
In one of the five tests for R5464, a wrong key passed the display rule at many positions.

<a name="6-the-pair-keeping-shuffle"></a>

## Shuffling signs while preserving pairs

This control used [R5425 to R5430](../r5425-r5430/check.md), not this record.
Shuffling the signs preserved the count of every adjacent pair.
None of 50 initial starts reached the leading solution, yet the display rule still assigned letters to 28% of signs.
Coverage alone gives little evidence of readable prose.

<a name="7-two-blind-readers"></a>

## Blind readings

Two large language models took the [R5464 blind test](../r5464/check.md#blind-readings).
The text omitted the 207 nulls. The percentages estimate how many of the displayed letters made sense.

| Text | Reader 1 | Reader 2 | Rank by both |
| --- | ---: | ---: | --- |
| This reading | about 55% | about 55% | first |
| Control W (words shuffled) | about 30% | 15% to 20%, in phrases | second |
| Control L (letters shuffled inside words) | about 1% | about 3% | third |

Both readers recognised Italian. Their estimates correspond to about 37% of all 5,828 signs.
They put the reading roughly 25 to 35 percentage points above control W. For R5464 the difference was about 55 points.

Reader 1 wrote, "Sentence structure survives in substantial patches", but "I cannot confidently extract a long, fully intact sentence."

<a name="8-what-does-not-support-the-read"></a>

## Limits

No key sheet or clear text checks the reading. The individual words still need comparison with the manuscript.
The blind readers' estimates describe isolated passages. No simulation or sign shuffle tested this record directly.

<a name="9-credits"></a>

## Credits

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
[DECODE R5465](https://de-crypt.org/decrypt-web/RecordsView/5465) (DECRYPT). Daniel Bourdeau supplied the sign transcription through CypherSolver.

CypherSolver also tested this record. On 12 November 2026 it reported indications of Latin and Italian and a few fragments, without a continuous reading.

[Sforza letters](../README.md) · [Back to top](#r5465-fragments-in-the-first-reading)
