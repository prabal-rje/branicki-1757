<a name="decode-record-5463-what-supports-the-read-and-what-does-not"></a>

# R5463. Two competing keys for a Sforza letter

The first reading displays 1,070 letters on one page of Italian ciphertext.
Two solutions scored nearly alike. They differ at 256 signs, including 125 with displayed letters.

[Results](#results) · [Signs](#signs-and-transcription) · [Keys](#recovering-the-key) · [Display rule](#which-letters-appear) · [Simulations](#five-simulated-letters) · [Shuffle](#shuffling-signs-while-preserving-pairs) · [Words](#vocabulary-test) · [Blind readings](#blind-readings) · [Limits](#limits) · [Credits](#credits)

[First reading](reading.md) · [Plaintext rows](decryption.txt) · [Second reading](second-read/reading.md) · [Comparison](second-read/check.md)

<a name="1-in-short"></a>

## Results

The clearest difference between the manuscript and a shuffle lies in the words.
Vocabulary words of at least four letters cover 36.4% of the signs in the reading and 8.6% in the shuffle.

| Measure | Value |
| --- | --- |
| Signs analysed | 1,372, in 39 lines on one page<br>50 sign classes |
| Coverage | 78.0% (1,070 of 1,372) |
| Displayed letters that made sense to two blind readers | about 70% to 75%, and about 65% |
| Reader estimates as a share of all signs | 51% to 59% |
| Signs in words of 4+ letters | 36.4% |
| Initial starts reaching the leading group | 16 of 50<br>a competing group holds 17 of 50 |
| Accuracy of letters displayed in simulations | 86% to 90% in four tests. 49% in one test with a wrong key |
| Shuffled signs | 54.9% of its signs show a letter<br>8.6% inside vocabulary words |

<a name="2-the-signs"></a>

## Signs and transcription

The [CypherSolver](https://github.com/dbourdeau/cyphersolver) sign reader produced the machine transcription from DECODE images.
I worked from Daniel Bourdeau's `targets/sforza1597/ctts/r5463_best/tokens.txt`.
That external file supplies the sign sequence for a position-by-position comparison.

A sign is one written symbol. A class groups signs under one label (`s00` to `s49`).
Several classes can stand for the same letter.

I used all 39 lines and 1,372 signs. No line was identified as an archive stamp.
CypherSolver estimates about 10% errors for this family of machine transcriptions, including merged, split and missing signs.

<a name="3-how-we-found-the-key"></a>

## Recovering the key

I fixed the settings and random seeds before fitting the key and used the [R5464 method](../r5464/check.md#recovering-the-key) unchanged.

The language model uses 1.32 million letters from five printed volumes of Milanese diplomatic dispatches of the 1460s and 1470s (Mandrot and Gingins-La Sarra).
Each of 100 starts ran for 600,000 simulated annealing moves.

1. The first 50 starts used five keys based on sign counts and 45 random keys.
2. The next 50 began with the best of those keys. Each assigned random letters to 15% of the sign classes.

No start used CypherSolver's key or a key sheet.

I grouped keys that agree with the best key in their group at 90% or more of sign positions.
The leading group contains the highest-scoring key. The competing group attracted more starts.

| Starts | Number | Key groups | Leading group | Competing group |
| --- | ---: | ---: | ---: | ---: |
| Fresh | 50 | 11 | 16 | 17 |
| From the best fresh key | 50 | 3 | 17 | 32 |
| All | 100 | 12 | 33 | 49 |

- **Leading group.** Four distinct keys. Of the 100 searches, 22 gave exactly the top key. Its score was −5,733.0.
- **Competing group.** Its best key scored −5,738.2, just 5.2 points lower. The two best keys agree on 35 of 50 classes and 81.3% of signs.
- **Agreement.** The 20 best results all gave the top key. All 50 classes therefore met the test for a firm value.

In [key.tsv](key.tsv), `sign` identifies the class, `letter` gives the main key's value and `tokens` counts its occurrences.
`firm` records whether the 20 best keys agree.
`decoded_as` gives the most frequent result for the class and `share` the proportion of occurrences with that result.
`null` means no letter.

[Back to top](#r5463-two-competing-keys-for-a-sforza-letter)

<a name="4-the-decode-and-the-display-rule"></a>

## Which letters appear

For each of the four keys in the leading group I fitted a table of sign probabilities given each letter.
I used expectation maximisation (EM), allowing for nulls and missed letters.

The best-fitting table started from a key that differs from the top key on four classes (4.7% of signs).
An order-4 letter model picked the most probable letter for each sign in context.
The fitted table changed the main letter of nine classes.
The `decoded_as` column records a different measure, the most frequent result in context.
It differs from `letter` in 13 classes, including 6 where the most frequent result is `null`. The key alone cannot reproduce [decryption.txt](decryption.txt).

Three conditions determine which letters appear.

1. The 20 best keys agree on the sign class.
2. All four solutions in the leading group agree after decoding. They agree at 92.9% of signs.
3. The probability of the letter reaches 0.7.

I chose the table structure and the 0.7 threshold on two simulations the size of R5425 to R5430 before examining any manuscript result.
A middle dot (`·`) marks a withheld letter or one of 79 nulls.

<a name="5-artificial-letters-of-this-size"></a>

## Five simulated letters

Each test used a printed Milanese dispatch from a volume held out of the language model.
I enciphered the text and simulated a reader that omits, adds, splits and merges signs.
At the lower noise level it omitted about 3% and added about 3%. Doubling the noise raised each rate to about 6%.

A 1446 key in the same box supplied the structure. Common letters had two to five signs each.
The key also included signs for words, names, doubled letters and nulls.

Each simulation produced one sequence of 1,372 signs in 50 classes.
The simulated reader mixed slightly more distinct signs within classes than planned at the lower noise level.
The actual noise in the historical transcription is unknown.

A displayed letter counted as correct only if the original sign represented that single letter. Words, nulls and damaged signs counted as errors.

| Test | Noise | Initial starts in the leading group | Coverage | Accuracy of displayed letters | Signs in words of 4+ letters |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | lower | 50 of 50 | 83.6% | 86.5% | 37.1% |
| 2 | lower | 48 of 50 | 81.3% | 90.0% | 42.1% |
| 3 | lower | 11 of 50 | 78.1% | 85.6% | 33.5% |
| 4 | twice | 22 of 50 | 70.0% | 88.2% | 25.7% |
| 5 | twice | 1 of 50 | 66.2% | 48.9% (a wrong key) | 16.7% |
| Record 5463 | unknown | 16 of 50 | 78.0% | not measured | 36.4% |

The test required at least three of the five simulations to reach 85% accuracy among displayed letters. Four did.

In test 5, a wrong key still covered 66.2% of signs. Only one initial start reached that solution.
The other four tests had 11 to 50 such starts. R5463 had 16.
One failure gives too little evidence to set a reliable cutoff.

In tests 3 and 4, another group scored within two points of the leader.
In test 3 it contained the more accurate key. Both tests still passed.

<a name="6-the-pair-keeping-shuffle-of-this-record"></a>

## Shuffling signs while preserving pairs

I shuffled R5463 while keeping the count of every adjacent sign pair.
After the same search, one of the 50 initial starts reached the leading group.
The model still gave letters for 54.9% of signs. The vocabulary test below helps distinguish that output from the reading.

[Back to top](#r5463-two-competing-keys-for-a-sforza-letter)

<a name="7-words"></a>

## Vocabulary test

I used a unigram model to split each line into words. A gap ends a word.
The last two columns give the share of all 1,372 signs in vocabulary words of at least four or five letters.

| Decode | Coverage | In words of 4+ | In words of 5+ |
| --- | ---: | ---: | ---: |
| Record 5463 | 78.0% | 36.4% | 25.0% |
| Words shuffled (mean of 20) | 78.0% | 34.7% | 23.2% |
| Letters shuffled (mean of 20) | 78.0% | 4.8% | 0.7% |
| Shuffled signs with original pair counts | 54.9% | 8.6% | 3.9% |
| Simulated letters that read | 70.0% to 83.6% | 25.7% to 42.1% | 18.7% to 29.2% |
| The simulated letter with a wrong key | 66.2% | 16.7% | 10.6% |

Shuffling words barely changes the result. The test detects vocabulary but ignores sentence order.
It favours this reading because the language model and vocabulary use the same dispatches.
In the simulations, line breaks every 35 signs cut through some words, so the figures are approximate comparisons.

<a name="8-two-blind-readers"></a>

## Blind readings

On 12 November 2026, two large language models each read three texts once, in random order.
They saw no spaces, names identifying the source, dates, archive details, keys or notes.

- The plaintext reading omitted 79 nulls.
- Control W shuffled the words across the text and restored the original line lengths.
- Control L shuffled the letters within each word and left the gaps in place.

Each reader estimated the share of displayed letters that made sense in context.

| Text | Reader 1 | Reader 2 | Rank by both |
| --- | ---: | ---: | --- |
| This reading | about 70% to 75% | about 65% | first |
| Control W | about 36% | about 30% in phrases | second |
| Control L | about 6% | about 5% | third |

The first row corresponds to 51% to 59% of all signs.
For the controls, Reader 1 included gaps in the denominator. I converted those estimates to shares of displayed letters.
For the manuscript, Reader 1 reported 70% to 75% of the displayed letters directly.

Reader 2 recognised words covering 60% of control W, but phrases covering only 30%.
Both readers singled out the same passages in lines 5, 14, 20, 27 to 28 and 36 to 37.

- Reader 1 wrote, "It reads as damaged prose, probably correspondence."
- Reader 2 wrote, "It does read as sentences, with damaged patches."

<a name="9-what-does-not-support-the-read"></a>

## Limits

The display rule compares only keys in the leading group.
The competing key changes 15 classes, affecting 125 of the 1,070 displayed letters.

Neither a key sheet nor a clear text verifies this reading. Individual words still need comparison with the manuscript.
The model favours words it saw in training. Repetition and connected passages give stronger evidence.
The [reading](reading.md) marks supplied letters and doubts. The blind scores estimate readability.

<a name="10-credits"></a>

## Credits

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
[DECODE R5463](https://de-crypt.org/decrypt-web/RecordsView/5463) (DECRYPT). Daniel Bourdeau supplied the sign transcription through CypherSolver.

Bourdeau first identified "desideroso", "sperare" and "perche".
This reading gives "desidero·o" on line 7, "spero" on line 14 and "perche" on lines 5 and 20.

[Sforza letters](../README.md) · [Back to top](#r5463-two-competing-keys-for-a-sforza-letter)
