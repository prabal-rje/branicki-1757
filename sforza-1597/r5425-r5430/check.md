<a name="decode-records-5425-to-5430-what-supports-the-read-and-what-does-not"></a>

# One key for six Sforza letters, R5425 to R5430

The [Italian passages and English translations](reading.md) describe a proposed league.
The reading gives a letter for 87.1% of the signs. The strongest checks come from a page held out of the fit and a second transcription.

[Results](#results) · [Signs](#signs-and-labels) · [Shared key](#do-the-pages-share-a-key) · [Search](#how-the-search-found-the-key) · [Display](#which-letters-appear) · [Simulations](#simulations-with-known-plaintext) · [Shuffle](#shuffling-the-signs) · [Held-out page](#a-held-out-page) · [Text matches](#matches-with-the-training-text) · [Second transcription](#a-second-transcription) · [Blind test](#blind-reading-test) · [Limits](#limits-of-the-reading) · [Credits](#archival-credits)

<a name="1-in-short"></a>

## Results

| Test | Result |
| --- | --- |
| Six manuscripts | 14,888 signs in 189 rows on six pages, with 124 distinct labels |
| [Plaintext reading](decryption.txt) | 12,963 of 14,888 signs have a displayed letter (87.1%) |
| Search | 52 of 100 starts reached the leading group of keys |
| Shuffled signs | 11 of 100 starts reached the leading group. Coverage fell to 29.9%. |
| Held-out page | 69.5% coverage on 1,221 signs. Of the displayed letters, 96.9% match the full reading. |
| Daniel Bourdeau's independent transcription | 62.5% coverage. Where both readings display a letter, they agree at 88.3% of 7,507 aligned positions. |
| Two blind readers | Both found Italian sentences in each record. They estimated that 40% to 69% of the letters made sense in context. |
| Nine simulations with known plaintext | 94.1% to 95.4% of displayed letters were correct in the five main trials. Across all nine, the range was 91.2% to 95.5%. |

**Coverage** measures how much of the text appears on the page.
No surviving key or clear copy establishes the accuracy of these six readings.
The machine transcription and the words still need comparison with the ink.

<a name="2-the-signs"></a>

## Signs and labels

I transcribed the DECODE images by machine and combined the page labels into a common set, `G001` to `G329`.
One **sign** is one written symbol. Its **label** identifies the shape. Several labels can stand for the same letter.

- Pages 2 of R5425 and R5426 contain no cipher. Each other record has one page.
- The [transcription](../transcription/) gives two possible labels for 782 signs (5.3%). For `G016|G046` I used `G016`.
- A gap, joined ink or clear text interrupts the sequence. The plaintext file leaves no mark there.
- I checked that each plaintext row contains one character for each label in the corresponding transcription row.

I chose the first of two labels on the evidence of simulations before decoding the manuscripts.
The initial search had already started. It used the first label under either rule.

<a name="3-which-pages-share-a-key"></a>

## Do the pages share a key?

Before decoding, I compared sign counts, neighbouring signs and the results of two solver tests for each pair of pages.
These tests support reading the six letters together. At this length they can miss small changes in a key.

Two pairs gave too little evidence, R5425 with R5426 and R5426 with R5427.
Each test required a minimum number of shared signs.
I set those thresholds after inspecting the manuscript results.
Excluding a test can change the overall decision from inconclusive to a shared key.

<a name="4-how-we-found-the-key"></a>

## How the search found the key

I used the method for R5463 to R5465 with 100 new starts.
I set the parameters and seeds in advance, apart from the shared-sign thresholds and the timing of the two-label choice.

The order-4 letter model uses 1.32 million letters from five printed volumes of Milanese diplomatic dispatches of the 1460s and 1470s (Mandrot and Gingins-La Sarra).
Ten starting keys came from sign counts. The other 90 were random starts.
Each ran for 600,000 simulated annealing moves. None used an earlier solution, a CypherSolver key or a manuscript key sheet.

Each group contains keys that agree with its best key at 90% or more of sign positions.

| Search result | Count |
| --- | ---: |
| Starts | 100 |
| Starts in the leading group | 52 |
| Groups | 49 |
| Starts in each of the next five groups | 1 |
| Distinct keys from the leading group used for decoding | 5 |
| Signs with firm labels | 99.8% |

A label is **firm** if at least 18 of the 20 best keys give it the same letter.
Only `G036`, `G056` and `G079` fall short. They cover 25 signs.

### Why one sign can have several readings

I used expectation maximization to fit a table of sign probabilities from each of the five keys.
The model allows nulls and missed letters. The fitted null rate was 0.028.
I selected the key whose table fit best.

The [fitted table](channel.tsv) gives one row for each letter or null that accounts for at least 1% of a label's occurrences.
Here `weight` gives that share. The `emission` column gives the probability of the sign given the letter or null.

The model chooses the most probable letter at each position in context.
A fixed substitution from [key.tsv](key.tsv) reproduces 11,923 of 12,963 displayed letters (92.0%) using `letter`.
Using `decoded_as` reproduces 12,040 (92.9%).
Exact reconstruction requires the language model and decoding code, which are separate from this collection.

### Columns in the key

| Column | Meaning |
| --- | --- |
| `sign` | Label in the transcription |
| `letter` | Letter in the selected key |
| `firm` | `yes` if the best keys agree at the level defined above |
| `tokens` | Occurrences of the label, counting only first choices |
| `decoded_as` | Most frequent reading for this label. A `null` gives no letter. |
| `share` | Fraction of occurrences with that reading |
| `shown` | Number of occurrences with a displayed letter |
| `shown_as_key` | Fraction of displayed letters that match the key. A hyphen means none were displayed. |

[Back to top](#one-key-for-six-sforza-letters-r5425-to-r5430)

<a name="5-the-display-rule"></a>

## Which letters appear

I display a letter only when all three conditions hold.

1. The label is firm.
2. Decoding from each of the five distinct keys gives the same letter.
3. The probability of that letter is at least 0.7.

I fixed the table structure and the threshold before seeing any manuscript result.
A middle dot (`·`) marks a withheld letter or one of 75 nulls.

<a name="6-twins-of-this-size"></a>

## Simulations with known plaintext

For each trial I enciphered a printed Italian dispatch from a volume held out of the language model.
I matched the sign count and row lengths of each of the six pages.

The key values were random. A key sheet in cartella 1597 supplied the numbers of signs for letters, words, doubled letters and nulls.
I chose that structure on 7 November 2026, before deciding to work from ciphertext alone.
I consulted no key sheet to recover the manuscript key.

A simulated reader omitted, added, split and joined signs. It could also match labels across pages incorrectly.
I compared transcriptions made in two halves with transcriptions of whole pages.
Three settings reflect the observed levels of disagreement. The main trials used the middle setting.

A displayed letter counted as correct only when the original sign represented that single letter.
A word sign, null or damaged sign counted as an error.

| Trial | Reader setting | Starts in leading group | Coverage | Accuracy of displayed letters | Key accuracy |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | main setting | 61 of 100 | 86.6% | 95.4% | 95.1% |
| 2 | main setting | 61 of 100 | 84.7% | 94.1% | 93.3% |
| 3 | main setting | 67 of 100 | 84.7% | 94.9% | 92.3% |
| 4 | main setting | 62 of 100 | 86.8% | 94.7% | 94.4% |
| 5 | main setting | 59 of 100 | 84.9% | 94.4% | 94.5% |
| 6 | cleaner reader, more join errors | 63 of 100 | 87.7% | 95.5% | 90.6% |
| 7 | noisier reader, no join errors | 62 of 100 | 80.5% | 93.7% | 91.1% |
| 8 | 70 shared labels, as in Bourdeau's transcription | 53 of 100 | 72.6% | 91.8% | 90.1% |
| 9 | 70 shared labels | 63 of 100 | 71.7% | 91.2% | 87.5% |
| The six records | unknown | 52 of 100 | 87.1% | not measured | not measured |

In the five main trials, 94.7% of displayed letters were correct on average (about 95%).
Across all nine trials, 53 to 67 starts reached the leading group, compared with 52 on the manuscripts.

Each simulation represents one writer and uses the same key structure.
The key tests found less similarity among simulated pages than among manuscript pages.
We do not know which reader setting best represents the transcription, or how closely the historical key matches this structure.

<a name="7-the-pair-keeping-shuffle"></a>

## Shuffling the signs

I shuffled the signs, preserving the frequency of each adjacent pair across the combined text, then repeated the search.
A continuous run ends at a gap, joined ink or clear text.
Run boundaries account for 0.92% of pairs. Up to that share can move across a break.

Only 11 of 100 starts reached the leading group, compared with 52 on the original sequence.
Even so, the display rule supplied a letter at 29.9% of positions.
The longest matches with the training text fell to 10 to 13 letters.

<a name="8-a-page-held-out"></a>

## A held-out page

I fitted the table on five pages and used it to decode `R5429-P` (1,221 signs).

| Comparison with the full reading | Result |
| --- | ---: |
| Coverage with R5429 held out | 69.5% |
| Coverage on the same page in the full reading | 87.3% |
| Agreement on the letters displayed in the held-out test | 96.9% |
| Agreement of the best letter at each position, across all signs | 81.2% |
| Agreement of the best letter where the full reading displays a letter | 86.4% |
| Signs with a letter probability of at least 0.7 in the held-out test | 73.2% |

[Back to top](#one-key-for-six-sforza-letters-r5425-to-r5430)

<a name="9-the-text-check"></a>

## Matches with the training text

After decoding, I searched the printed dispatches for the longest exact match on each page.
I used the best letter at every sign, including those withheld from display.

| Reading | Longest exact match by page, in letters |
| --- | --- |
| Six manuscripts | 20, 20, 17, 18, 18 and 17 |
| Simulation 1 | 29, 27, 18, 28, 19 and 22 |
| Simulation 2 | 34, 21, 24, 26, 24 and 33 |
| All nine simulations | 14 to 41 |
| Shuffled signs | 12, 12, 10, 13, 12 and 10 |

The manuscript matches, in order, are `stiadibonauogliachen`, `qualemandaialauostra`, `andolichequandola`,
`hopotutointenderee`, `dibonauogliaquanto` and `alaconfederatione`.

The longest matches (17 to 20 letters) fall within the range for enciphered Italian (14 to 41).
This check cannot detect frequent shorter matches or a preference for familiar wording.
The training text mentions France, Burgundy and Savoy hundreds of times. The Swiss and Bern also occur often.
The [reading](reading.md) gives counts for the names.

<a name="10-the-two-transcriptions-side-by-side"></a>

## A second transcription

Daniel Bourdeau transcribed the same DECODE images with the [CypherSolver](https://github.com/dbourdeau/cyphersolver) sign reader.
His external file is `targets/sforza1597/ctts/a_best/tokens.txt`.

I ran the same method on his 13,356 signs separately.
Of 100 starts, 63 reached the leading group. The reading covers 62.5% of his signs.
I removed nulls and aligned the two readings page by page.
They agree at 88.3% of the 7,507 positions where both display a letter. I kept the readings separate.

<a name="11-two-blind-readers"></a>

## Blind reading test

On 12 November 2026, two large language models each assessed seven cases once.
Each reader saw three unspaced texts in random order, without identifying names, dates, archive details, keys or notes.

- The plaintext reading omitted signs classified as certain nulls.
- Control W shuffled words across the text and restored the original line lengths.
- Control L shuffled letters within each word, leaving gaps in place.

The seventh case was a page from simulation 1 the size of R5427.
After both readers answered, I counted 1,805 correct letters out of 1,900 displayed (95.0%).

### Test criteria and results

I set the criteria in advance. Each reader had to identify Italian, find connected sentences and rank the reading first.
It also had to quote at least two exact passages of 12 or more letters.
Its estimate of the share that made sense had to reach 70% of its own estimate for the simulated page.

Both readers met the criteria on every manuscript and ranked the reading above both controls in all 14 sessions.

| Text | Reader 1 | Reader 2 | Rank from both |
| --- | ---: | ---: | ---: |
| Simulated page | 70% | 55% | 1 |
| R5425 | 50% | 46% | 1 |
| R5426 | 69% | 40% | 1 |
| R5427 | 65% | 52% | 1 |
| R5428 | 65% | 45% | 1 |
| R5429 | 60% | 51% | 1 |
| R5430 | 55% | 65% | 1 |
| Control W, seven cases | 10% to 60% | 9% to 50% | 2 |
| Control L, seven cases | 1% to 10% | 2% to 9%, once "under 5%" | 3 |

### What the percentages measure

These are the readers' estimates of how much text made sense in context.

- **Displayed letters.** Reader 1 used this measure except on R5426. Reader 2 used it on R5427 (about 1,000 of 1,932 letters, "a little over half") and R5430.
- **Letters and gaps.** I divided these estimates by the share of positions with a displayed letter. The original figures were 60% for Reader 1 on R5426 and 40% and 45% for Reader 2 on R5425 and R5429.
- **Unclear denominator.** I retained Reader 2's estimates for the simulated page (55%), R5426 (40%) and R5428 (45%). The first two gave no denominator. The third was unclear.

Where the denominator was clear, the estimates correspond to 40% to 60% of all signs on each manuscript page.
Reader 1's estimate for the simulated page corresponds to 61% of all signs.

The thresholds were 49% for Reader 1 and 38.5% for Reader 2.
The latter depends on the 55% estimate with no stated denominator.
Reader 1 on R5425 (50%) and Reader 2 on R5426 (40%) came close to their thresholds.

Two ranges crossed a threshold, both on R5425.
Reader 1 gave 40% to 60%. Reader 2 gave 30% to 50% before conversion, about 35% to 58% afterwards.
Reader 1 also allowed about ten percentage points either way on R5426 (around 60% before conversion), R5427 and R5428.
I used the point estimates as specified before the test.

### What the readers could follow

Of 96 quoted passages, 88 match the text exactly.
The other eight give the readers' own spellings of nearby passages.

Reader 1 wrote of R5426, "It often reads as damaged, connected political or diplomatic prose."
Reader 2 said of R5427, "Yes, over much of the text."

Reader 1 could follow parts of R5430.

> It reads locally as clauses and phrases from prose, although I cannot read it continuously.

Reader 2 gave a similar account.

> It reads as sentences in patches, broken by · and by some spans I cannot parse.

Control W preserves words. The readers identified unnatural order in 13 of 14 sessions.
In the other session, Reader 1 described the control for R5428 as "mixed or badly damaged".

[Back to top](#one-key-for-six-sforza-letters-r5425-to-r5430)

<a name="12-what-does-not-support-the-read"></a>

## Limits of the reading

- **One possible key error.** The reading often gives `li` where the context suggests `ssi`. The [passages](reading.md) show the words, supplied letters and doubts.
- **Shared key.** The page comparisons allow small differences in key values and gave no decision for two pairs.
- **Accuracy.** The simulations use one writer and one key structure. A different historical key could lower the rate of correct letters.
- **Independent evidence.** The held-out test covers less of R5429 than the full reading. Familiar names alone offer little evidence. The blind test measures readability, and no historian has verified these words against the manuscript.

<a name="13-credits"></a>

## Archival credits

The Archivio di Stato di Milano holds the letters in Carteggio Sforzesco, cartella 1597.
**DECODE**, the historical cipher database of DECRYPT, supplied images for R5425 to R5430 for research use.
This collection contains no images or crops.

My machine transcription of those images underlies [reading.md](reading.md), [decryption.txt](decryption.txt), [key.tsv](key.tsv), [channel.tsv](channel.tsv) and this page.
I used Daniel Bourdeau's transcription only for the comparison. His file remains in CypherSolver.

[Sforza letters](../README.md) · [Back to top](#one-key-for-six-sforza-letters-r5425-to-r5430)
