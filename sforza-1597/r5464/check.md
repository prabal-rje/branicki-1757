<a name="decode-record-5464-what-supports-the-read-and-what-does-not"></a>

# R5464. Testing the first Sforza reading

Of 50 initial starts, 36 recovered exactly the same key from the ciphertext.
It agrees with Daniel Bourdeau's earlier key at 2,815 of 3,249 signs.

[Results](#results) · [Signs](#signs-and-transcription) · [Key](#recovering-the-key) · [Display rule](#which-letters-appear) · [Simulations](#five-simulated-letters) · [Shuffle](#shuffling-signs-while-preserving-pairs) · [Blind readings](#blind-readings) · [CypherSolver](#comparison-with-cyphersolver) · [Limits](#limits) · [Credits](#credits)

Read the [Italian and English passages](reading.md), inspect the [plaintext rows](decryption.txt) or compare the [second reading with R5465](../r5464-r5465/reading.md).

<a name="1-in-short"></a>

## Results

This Italian letter occupies two pages. The model supplies a letter at 86.4% of the signs.
Two blind readers found connected prose in about two thirds of those letters.

| Measure | Value |
| --- | --- |
| Signs analysed | 3,249, in 83 lines on two pages<br>60 sign classes |
| Coverage | 86.4% (2,808 of 3,249) |
| Displayed letters that made sense to two blind readers | about 65% and about 70% |
| Reader estimates as a share of all signs | 56% to 61% |
| Initial starts that end on the main key | 36 of 50 |
| Accuracy of letters displayed in simulations | 92% to 95% in three tests. 89.9% and 0.3% at twice the noise |
| Agreement with CypherSolver's key | 86.6% of the signs (2,815 of 3,249) |

<a name="2-the-signs"></a>

## Signs and transcription

The [CypherSolver](https://github.com/dbourdeau/cyphersolver) sign reader produced the machine transcription from DECODE images.
I worked from Daniel Bourdeau's `targets/sforza1597/ctts/r5464_best/tokens.txt`.
That external file supplies the sign sequence for a position-by-position comparison.

A sign is one written symbol. A class groups signs under one label (`s00` to `s59`).
Several classes can stand for the same letter.

I excluded line 50 (30 signs). A visual check identified it as the archive stamp.
CypherSolver estimates that the transcription merges, splits or misses about 10% of the signs.

<a name="3-how-we-found-the-key"></a>

## Recovering the key

The language model uses 1.32 million letters from five printed volumes of Milanese diplomatic dispatches of the 1460s and 1470s (Mandrot and Gingins-La Sarra).
Each of 100 starts ran for 600,000 simulated annealing moves.

1. The first 50 starts used five keys based on sign counts and 45 random keys.
2. The next 50 began with the best of those keys. Each assigned random letters to 15% of the sign classes.

No start used CypherSolver's key or a key sheet.

The same key won 36 of the first 50 searches and 86 of the 100 overall.
The 20 best results agreed on all 60 classes.

In [key.tsv](key.tsv), `sign` identifies the class, `letter` gives the main key's value and `tokens` counts its occurrences.
`firm` records whether the 20 best keys agree.
`decoded_as` gives the most frequent result for the class and `share` the proportion of occurrences with that result.
`null` means no letter.

[Back to top](#r5464-testing-the-first-sforza-reading)

<a name="4-the-decode-and-the-display-rule"></a>

## Which letters appear

I used expectation maximisation (EM) to estimate the probability of each sign given the letter, allowing for nulls and missing letters.
An order-4 letter model then selected the most probable letter at each position.

The same sign class can yield different letters in different contexts. The fitted table changed the main letter of nine classes.
The `decoded_as` column records a different measure, the most frequent result in context.
It differs from `letter` in 10 classes, including 6 where the most frequent result is `null`.
Reproducing [decryption.txt](decryption.txt) therefore requires more than the main key.

The reading displays a letter when three conditions hold.

1. The 20 best keys agree on its class.
2. All distinct keys in the leading group give the same result after decoding. Here there was only one key.
3. The probability of the letter is at least 0.7.

I chose the table structure and the 0.7 threshold on two simulations the size of R5425 to R5430 before examining any manuscript result.
A middle dot (`·`) marks a withheld letter or one of 88 nulls.

<a name="5-artificial-letters-of-this-size"></a>

## Five simulated letters

Each test used a printed Milanese dispatch from a volume held out of the language model.
I enciphered the text and simulated a reader that omits, adds, splits and merges signs.
At the lower noise level it omitted about 3% and added about 3%. Doubling the noise raised each rate to about 6%.

The simulated key followed a 1446 example in the same box.
It assigned several signs to common letters and included signs for words, names and nulls.
The two pages had 2,001 and 1,248 signs across 60 classes, matching R5464.

A displayed letter counted as correct only if the original sign represented that single letter. Words, nulls and damaged signs counted as errors.

| Test | Noise | Initial starts on the main key | Coverage | Accuracy of displayed letters |
| --- | --- | ---: | ---: | ---: |
| 1 | lower | 27 of 50 | 78.9% | 94.7% |
| 2 | lower | 38 of 50 | 82.2% | 92.3% |
| 3 | lower | 33 of 50 | 78.6% | 92.8% |
| 4 | twice | 33 of 50 | 71.0% | 89.9% |
| 5 | twice | 2 of 50 | 37.8% | 0.3% (a wrong key) |
| Record 5464 | unknown | 36 of 50 | 86.4% | not measured |

In test 5 a wrong key still displayed letters at 37.8% of positions. Only 0.3% of those letters were correct.
Two initial starts reached that key, compared with 27 to 38 in the other tests and 36 for R5464.

One failure gives too little evidence to set a threshold for the number of starts.
The actual noise level in the manuscript transcription remains uncertain.

<a name="6-the-pair-keeping-shuffle"></a>

## Shuffling signs while preserving pairs

This control used [R5425 to R5430](../r5425-r5430/check.md), not this record.
Shuffling the signs preserved the count of every adjacent pair.
None of 50 initial starts reached the leading solution, yet the display rule still assigned letters to 28% of signs.
Coverage alone gives little evidence of readable prose.

[Back to top](#r5464-testing-the-first-sforza-reading)

<a name="7-two-blind-readers"></a>

## Blind readings

On 12 November 2026, two large language models each read three texts once, in random order.
They saw no spaces, names identifying the source, dates, archive details, keys or notes.

- The plaintext reading omitted 88 nulls.
- Control W shuffled the words across the text and restored the original line lengths.
- Control L shuffled the letters within each word and left the gaps in place.

Each reader estimated the share of displayed letters that made sense in context.
A unigram model split the text into words using the vocabulary of the Milanese dispatches.

| Text | Reader 1 | Reader 2 | Rank by both |
| --- | ---: | ---: | --- |
| This reading | about 65% | about 70% | first |
| Control W | about 10% | about 15% | second |
| Control L | 1% or less | about 3% | third |

The estimates for the manuscript correspond to 56% to 61% of all 3,249 signs.
Both readers put it about 55 percentage points above control W, which preserves words but disrupts sentences.

- Reader 1 wrote, "Substantial stretches read as connected prose, although some words and transitions remain damaged."
- Reader 2 wrote, "It reads as clauses of one diplomatic letter, with gaps."

<a name="8-a-comparison-with-the-ledgers-decode"></a>

## Comparison with CypherSolver

Daniel Bourdeau first read parts of R5464 on 7 November 2026. His key established the main letters.
It assigns one letter to each sign class. Our keys agree on 46 of 60 classes, covering 2,815 signs (86.6%, or about 87%).

The comparison uses `targets/sforza1597/ctts/r5464_best/text_refined.txt` in the 7 November 2026 copy of CypherSolver.
I reduced the text to the same 21 letters and removed line 50.

I used one unigram segmentation per line. A gap ends a word.
The last columns count the share of all 3,249 signs inside vocabulary words at least four or five letters long.

| Decode | Coverage | In words of 4 letters or more | In words of 5 letters or more |
| --- | ---: | ---: | ---: |
| CypherSolver, refined | 100% | 44.8% | 28.7% |
| CypherSolver, letters shuffled over the text (mean of 20) | 100% | 10.5% | 2.1% |
| This reading, before the display rule | 95.2% | 49.7% | 36.5% |
| This reading as in `decryption.txt` | 86.4% | 43.9% | 32.0% |
| Words shuffled (mean of 20) | 86.4% | 42.6% | 29.7% |
| Letters shuffled (mean of 20) | 86.4% | 5.5% | 0.9% |

Shuffling letters gives a baseline. Shuffling whole words barely changes the counts because the measure ignores sentence order.

The test favours my reading. The vocabulary and letter model use the same dispatches.
Bourdeau used other Italian texts from the period. His own method put 27% of letters in words of at least four letters.

<a name="9-what-does-not-support-the-read"></a>

## Limits

No key sheet or clear text checks this reading. Individual words still need comparison with the manuscript.
Repeated words and longer passages carry more weight than a single word familiar to the model.

The simulations include one wrong solution. Only the other records had a test that shuffled signs while preserving adjacent pairs.
The blind scores estimate readability. The [reading](reading.md) marks supplied letters and doubtful readings.

<a name="10-credits"></a>

## Credits

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
[DECODE R5464](https://de-crypt.org/decrypt-web/RecordsView/5464) (DECRYPT). Daniel Bourdeau supplied the sign transcription through CypherSolver.

[Sforza letters](../README.md) · [Back to top](#r5464-testing-the-first-sforza-reading)
