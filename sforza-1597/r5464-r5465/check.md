<a name="decode-records-5464-and-5465-second-read-what-supports-the-read-and-what-does-not"></a>

# R5464 and R5465. Testing a shared Sforza cipher key

A single key recovers long Italian passages in both letters.
One test supports a shared key. A second leaves open whether some values differ between the letters.

[Results](#results) · [Signs](#signs-and-transcription) · [Key](#recovering-the-key) · [One key or two?](#do-the-two-letters-share-a-key) · [Display rule](#the-key-and-displayed-letters) · [Simulations](#simulated-letters) · [Controls](#controls) · [Two transcriptions](#comparing-the-transcriptions) · [Blind readings](#blind-readings) · [Limits](#limits) · [Files](#files) · [Credits](#credits)

[Italian and English](reading.md) · [Plaintext rows](decryption.txt) · [First R5464 reading](../r5464/check.md) · [First R5465 reading](../r5465/check.md)

<a name="1-in-short"></a>

## Results

I read the two letters together from ciphertext. The earlier readings used another transcription and a separate key for each record.
Coverage counts signs with a displayed letter. Accuracy is known only for the simulations.

| Measure | R5464 | R5465 | Both |
| --- | ---: | ---: | ---: |
| Signs | 3,156 | 5,535 | 8,691 |
| Rows | 83 on two pages | 145 on three pages in two images | 228 |
| Displayed letters | 2,947 | 5,239 | 8,186 |
| Coverage | 93.4% | 94.7% | 94.2% |
| Displayed letters matching the key | 97.1% | 96.2% | 96.5% |

Of 100 starts, 66 reached the leading group of keys. After shuffling signs, 15 did.
The five main simulations averaged 94% accuracy among displayed letters.
Both blind readers found sentences in both manuscripts. They estimated that 70% to 75% of the displayed letters made sense.

<a name="2-the-signs-our-transcription"></a>

## Signs and transcription

A sign is one occurrence of a written symbol. A label such as `G023` names its shape.
I used the same labels across all nine records in the box. Errors can split a shape across labels or group different shapes together.

[My transcription](../TRANSCRIPTION.md) follows DECODE's two images of R5464.
For R5465, DECODE counts three pages. I transcribed the two faces in the second image separately, left and right.
The [plaintext file](decryption.txt) identifies margin, interlinear and cancelled rows. Each counts as a separate text.

One machine reader transcribed each page. A second model checked selected positions on page 1 of each record.
On the remaining three faces it independently reread a sample of rows.

| Sample | Signs in agreement | Share |
| --- | ---: | ---: |
| R5464, page 2 | 199 of 275 | 72% |
| R5465, page 2 left | 81 of 175 | 46% |
| R5465, page 2 right | 103 of 140 | 74% |

A hidden test on two other pages in this box matched 70% of the labels shared between halves of the same page.

Where two labels are possible (`G009|G023`), I used the first.
A final `?` marks a doubtful sign that I retained.
Joined ink (`[...~...]`), an unclassified sign (`[?]`), a gap (`[gap]`) and clear text (`[cleartext]`) interrupt the sequence.
The boundaries of cancellations (`<del>` and `</del>`) also break the sequence.
R5464 has six breaks, R5465 has 46.

<a name="3-how-we-found-the-key"></a>

## Recovering the key

The order-4 letter model uses 1.32 million letters from five printed volumes of Milanese diplomatic dispatches of the 1460s and 1470s (Mandrot and Gingins-La Sarra).
Each of 100 starts ran for 600,000 simulated annealing moves.
Ten starting keys came from sign counts. The other 90 were random.
None used an earlier solution, a key from CypherSolver or a manuscript key sheet.

A key belongs to the leading group if it agrees with the top key at 90% or more of sign positions.
A label is *firm* if at least 18 of the 20 best keys give it the top key's letter.

I fitted both letters together. The leading group had 66 starts. The other 34 fell into 32 groups of one or two.
Of 165 labels, 149 were firm.

Two simulations compared taking the first label with mixing both alternatives. Their error rates differed by at most 0.005.
I chose the first label before applying the method to these letters.

I had seen about 20 lines from the earlier R5464 analysis before fixing this reading, including simulation results and a line with place names.
The settings and rules were already fixed. That exposure changed no choices.

[Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)

<a name="4-one-key-for-two-records-the-test-and-its-limits"></a>

## Do the two letters share a key?

The first comparison of the five faces produced conflicting results.

- Sign counts suggested different keys in five of six pairs drawn from different records.
- Three other tests favoured one key. Keys fitted to individual faces agreed on 84% to 94% of their shared signs.
- The minimum thresholds in those tests came after an initial look at the data. A threshold could turn an inconclusive result into support for one key.

I then specified a new test, its simulations and its decision rule before calculating any results.
I applied it once to the two records.

### The two tests

Twelve pairs of simulated letters matched the sizes of R5464 and R5465.
Six pairs shared one key. Each writer favoured different signs for the same letters, at three strengths with two pairs each.
The other six pairs used different keys drawn from the same stock of signs.

For **word coverage**, I read each letter with the other's key without refitting it.
A score of 0 corresponds to shuffled text. A score of 1 corresponds to the letter's own key.
The **held-out fit** compares a shared key with two separate keys in nats per sign.

| Measure | Manuscripts | Simulated shared key | Simulated separate keys | Result |
| --- | ---: | --- | --- | --- |
| Word coverage | 0.536 | 0.504 to 0.921 | −0.071 to 0.073 | Same key |
| Held-out fit | −0.313 | −0.278 to −0.063 | −0.559 to −0.399 | Inconclusive |

The two directions differ. R5464's key on R5465 scores 0.367. R5465's key on R5464 scores 0.704.
Their mean, 0.536, sits near the low end of the shared-key range and far from the separate-key range.
The held-out fit falls between the two ranges.

When judged against the other simulations, no simulated pair received an incorrect classification on either measure.
The rule accepts "same key" if at least one measure supports it and neither supports different keys.

This result supports using one key at this sample size. A few differences in code values could still pass the test.
If those differences exist, the joint reading can be wrong at those positions.

### Applying the R5465 key to R5464

After the joint reading I applied the key from R5465 alone to R5464 without refitting it.
The key recognised signs at 2,223 of 3,156 positions.
There, the resulting letters agree with the joint reading's best letters at 86.0% of positions.
Agreement reaches 88.5% where the joint reading displays a letter.

[Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)

<a name="5-the-decode-the-display-rule-and-the-key"></a>

## The key and displayed letters

I fitted a table by expectation maximisation (EM) from each of the five distinct keys in the leading group.
The reading uses the best-fitting table.
The model allows nulls and missed letters. It estimated a null rate of 0.005. I fixed the miss rate at 0.03.

Each row of [channel.tsv](channel.tsv) pairs a sign label with a letter or null.

| Column | Meaning |
| --- | --- |
| `weight` | Probability of the sign given the letter. For each letter, the full set of weights across all labels in the box sums to 1. |
| `share_of_label` | Mean probability of the letter across occurrences of this sign. For each label, the full set of shares sums to 1. |

These sums apply before rounding and filtering. I kept a row if either value reached 0.01.
The table contains fitted probabilities only.

At each sign the order-4 model and fitted table select the most probable letter in context.
The [key table](key.tsv) gives the key letter and occurrence count for each label.

| Column | Meaning |
| --- | --- |
| `table_letter` | Letter most favoured by the fitted table |
| `shown` | Number of occurrences with a displayed letter |
| `shown_as_key` | Fraction of displayed letters that match the key letter |

The main letter of the fitted table differs from the key for 46 of 165 labels.
The key alone gives 7,901 of the 8,186 displayed letters (96.5%).

A displayed letter must meet three conditions.

1. Its label is firm.
2. The readings from the 5 distinct keys in the leading group agree.
3. The probability of the letter is at least 0.7.

I chose the table structure and threshold on simulated letters before seeing any manuscript result.
A middle dot (`·`) marks a withheld letter or one of 10 nulls.

An exact reconstruction of [decryption.txt](decryption.txt) requires the language model and decoding code, which are separate from this collection.
Repeating the decoding from the saved starts reproduced the result at every position.

<a name="6-twins-of-this-size"></a>

## Simulated letters

In each simulation, I enciphered a printed Milanese dispatch from one volume and trained the test model on the other four.
The structure came from key sheet no. 14 in cartella 1597.
It specified the numbers of signs per letter, signs for words and doubled letters, and nulls.

I chose that structure on 7 November 2026, before deciding to work from ciphertext alone.
I consulted no key sheet for this reading.

A simulated reader grouped signs on each page and matched the groups across pages, introducing errors.
Three settings produced roughly the disagreement seen in the hidden transcription test.
I specified five trials at one setting and one at each of the other two.

A displayed letter counted as correct only if the original sign represented that single letter. Words, nulls and damaged signs counted as errors.

Each test matched the sign counts and row lengths on all five faces.
The table gives fractions. A score of 0.941 means that 94.1% of the displayed letters were correct.

| Test | Reader setting | Starts in leading group | Coverage | Accuracy of displayed letters |
| --- | --- | ---: | ---: | ---: |
| 1 | declared | 69 of 100 | 0.862 | 0.941 |
| 2 | declared | 74 of 100 | 0.864 | 0.944 |
| 3 | declared | 67 of 100 | 0.844 | 0.929 |
| 4 | declared | 64 of 100 | 0.868 | 0.948 |
| 5 | declared | 61 of 100 | 0.848 | 0.939 |
| 6 | cleaner | 61 of 100 | 0.901 | 0.958 |
| 7 | noisier | 68 of 100 | 0.808 | 0.931 |
| R5464 and R5465 | unknown | 66 of 100 | 0.942 | not measured |

Accuracy averaged 94% in the five primary tests. Between 61 and 74 starts reached the leading group, compared with 66 for the manuscripts.

Coverage on the letters (94.2%) exceeds the whole simulated range (80.8% to 90.1%).
Fewer or more consistent labels in the manuscript transcriptions could explain this. The reason remains open.

The simulations assume one writer and one key for both letters.
Two writers could have used one key, or some values could differ. These tests cannot measure the cost of assuming a shared key in that case.
The halves of manuscript pages also look more alike than the simulated halves. No reader setting has an established match to the manuscripts.

Two noisier simulations used the earlier transcription's 3,249 signs for R5464 alone.
See the [comparison](#comparing-the-transcriptions) for their results.

<a name="7-controls"></a>

## Controls

### Shuffling signs

I joined the uninterrupted runs of both records and shuffled the signs while preserving the count of each adjacent pair.
At most 0.0077 of pairs could cross a boundary between runs.
With the same method, 15 of 100 starts reached the leading group and 53.0% of signs displayed a letter.

### A held-out page

I set aside the shortest page, R5464 page 2 (1,228 signs).
The new fit used R5464 page 1 and all of R5465. I applied the fitted table unchanged to the held-out page.

- The display rule retained letters at 63.7% of positions. Of those letters, 97.6% agree with the full reading.
- Across all positions, the most probable letters agree at 72.6%.

### Matches in the training text

After decoding, I looked for the longest sequence of most probable letters on each page that also occurs in the training text.

| Page | Letters | Longest match |
| --- | ---: | --- |
| R5464, 1 | 24 | `elabonadispositionedeque` |
| R5464, 2 | 18 | `elnostrosignoredio` |
| R5465, 1 | 20 | `elprefatosignoreduca` |
| R5465, 2 left | 26 | `llustrissimasignoriauostra` |
| R5465, 2 right | 31 | `delaillustrissimasignoriauostra` |

The seven simulations yielded 13 to 54 letters per page, the shuffle 12 to 14.
All five manuscript matches exceed the shuffled range and fall within the simulated range.

The reading includes "Antonio da Trezo", "Pierantonio", "Iacomo dal Borgo" and "Piero Feli·e".
The strings `antoniodatrezo`, `pierantonio`, `iacomodalborgo` and `pierofelice` never occur in the training text.
By contrast, `uenetia` (Venice) occurs 84 times, often within `uenetiani`.

[Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)

<a name="8-the-earlier-reads-and-the-second-read-side-by-side"></a>

## Comparing the transcriptions

I kept the two transcriptions separate.
The first readings used Daniel Bourdeau's transcription. The cross-checks applied the new method to his transcription one letter at a time.
The joint reading uses my transcription of both letters.

| Measure | First readings | Cross-checks | Joint reading |
| --- | --- | --- | --- |
| Starts | 50 initial, then 50 from the best initial key | 100 independent per letter | 100 independent for both |
| R5464 signs | 3,249 | 3,249 | 3,156 |
| R5464 coverage | 86.4% | 86.4% | 93.4% |
| R5464 starts in the leading group | 36 of 50 initial | 77 of 100 | 66 of 100 jointly |
| R5465 signs | 5,828 | 5,822 | 5,535 |
| R5465 coverage | 68.0% | 68.4% | 94.7% |
| R5465 starts in the leading group | 31 of 50 initial | 61 of 100 | 66 of 100 jointly |

The R5465 cross-check omitted the last row. Its six signs may be a stamp.

The [first R5464 simulations](../r5464/check.md#five-simulated-letters) gave 92% to 95% accuracy in three tests, 90% in one and a wrong key in one.
The first R5465 reading had no simulations.
Both noisier tests for the R5464 cross-check gave 87.7% accuracy, with 2 and 78 starts out of 100 in the leading group.
The five joint tests gave 92.9% to 94.8%, averaging 94%.

### Agreement by page

For the cross-checks I removed nulls and aligned the most probable letters by edit distance.
For the [first R5464](../r5464/decryption.txt) and [first R5465](../r5465/decryption.txt) outputs, I used global alignment with `·` matching any letter.

Each comparison counts only positions where both readings display letters.

| Page | Cross-check against joint reading | First against joint reading |
| --- | ---: | ---: |
| R5464, 1 | 94.8% | 96.2% of 1,620 |
| R5464, 2 | 96.4% | 96.7% of 1,060 |
| R5464, both | 95.4% of 2,701 | 96.4% of 2,680 |
| R5465, 1 | 89.1% | 93.3% of 1,190 |
| R5465, 2 | No reliable alignment | No reliable alignment |

**R5465 page 2.** Bourdeau's transcription treats the image as one page. Mine splits it into left and right faces.
The earlier row order is unknown. Left then right gives 39.6% agreement. Right then left gives 46.0%.
The layout, transcription and reading all remain possible causes.

Under the global alignment, shuffled letters give 33.6% to 39.1%.
Four pairs of different pages from R5463 to R5465 give 48.7% to 68.9%.
Even different texts can therefore agree at roughly 40% to 70% of positions.

Both [R5464 readings](../r5464/reading.md) mention an alliance by marriage, a defensive league with the Pope, secret writings, the king and a return to Milan.
The first R5465 reading yielded fragments. The [joint reading](reading.md) gives longer passages.

[Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)

<a name="9-two-blind-readers"></a>

## Blind readings

On 12 November 2026 two large language models judged each case separately.
I fixed the cases, random seeds, instructions and decision rule in advance.
Each reader saw three unspaced texts in random order, without source names, dates, archive details, keys or notes.

- The plaintext reading omitted agreed nulls and marked breaks with `…`.
- Control W shuffled whole words and restored the original line lengths.
- Control L shuffled letters within each word, leaving gaps in place.

A unigram model split words using the vocabulary of the Milanese dispatches.
A text counted as connected sentences if both readers ranked it first, identified the same language and judged it to contain sentences.

The readers assessed R5464 and R5465 separately, with one response per reader and record.
On R5464, Reader 2 tried to consult a file outside the test set and gave no answer.
The figures below use the repeat allowed by the test plan.

For calibration I included simulation 1 in the layout of R5465. The readers did not know it was simulated.
On this portion, 94.2% of displayed letters were correct.

When a reader included gaps, I divided its estimate by the fraction of positions showing letters.
The fractions were 2,947 of 3,150 for R5464 and 4,771 of 5,305 for the simulation.
Parentheses preserve original estimates. "As given" means the reader did not specify a denominator.

| Case | Reader | Reading | W, words shuffled | L, letters shuffled |
| --- | ---: | --- | --- | --- |
| R5464 | 1 | About 75% (70% with gaps) | About 11% (10%) | 1% or less (under 1%) |
| R5464 | 2 | About 75% (70%, gaps counted as failures) | 10% (as given) | 2% (as given, about 3,100 letters) |
| R5465 | 1 | About 70% (60% to 80% of displayed letters) | 25% (15% to 35%) | 2% (0% to 5%) |
| R5465 | 2 | About 70% (60% to 80%, gaps excluded) | 30% (as given) | 8% (as given) |
| Simulation | 1 | About 67% (60% with gaps) | About 11% (10%) | 1% or less |
| Simulation | 2 | About 60% (as given) | 25% (as given) | 1% (as given) |

Both readers ranked the unshuffled text first, identified Italian and judged all three cases to contain sentences.
They gave each manuscript at least as high a score as the simulation.
These are estimates of readability. Letter accuracy remains unknown.

The margin above control W measures the effect of retaining word order.
For R5464, R5465 and the simulation respectively, Reader 1 gave margins of 64, 45 and 56 percentage points.
Reader 2 gave 65, 40 and 35 points, using the original W estimates.

- **R5464.** Reader 1 described "damaged prose". Reader 2 wrote, "It reads as sentences, with missing letters (·) and local damage."
- **R5465.** Reader 1 said that "despite substantial damage, it reads as correspondence containing connected statements".
  Reader 2 wrote, "It does read as sentences, with gaps and some bad patches."

Reader 2 identified "Antonio da Trezo as ambassador of Your Highness, Naples, Pier Antonio in a place of suspicion, a protest of loyalty, a plea for pardon, and a close".

The same models gave the [first R5464 reading](../r5464/check.md) about 65% and 70%.
Both gave the [first R5465 reading](../r5465/check.md) about 55%.

### Checking the quotations

All 28 quotations by Reader 1 matched the manuscripts' decoded text.
Of Reader 2's 33 quotations, 19 matched exactly, two matched without gap marks and three matched only as fragments split at ellipses or brackets.
Nine changed, doubled or supplied letters. Examples include "ambasciata" for `ambasiata` and "affinita" for `afini`.
Reader 2 acknowledged filling some gaps.

For the simulation, all 14 quotations by Reader 1 matched exactly.
Of Reader 2's 13 quotations, six matched exactly, one matched after dropping gap marks and three matched only as separate fragments.
The other three did not match.

[Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)

<a name="10-what-does-not-support-the-read"></a>

## Limits

No key sheet or clear text verifies these readings. The words still need comparison with the manuscript.
The weakest transcription check is R5465 page 2 left, with 46% agreement. The two versions of that page do not align reliably.

A shared key can miss local differences. The two directions of the word test differ, and the held-out fit was inconclusive.
In the earlier 3,249-sign R5464 tests a wrong key still displayed letters at 38% of positions.

Familiar phrases such as "illustrissima signoria vostra" can come from the model's training texts.
Repeated passages and names absent from those texts carry more weight.

<a name="11-the-files"></a>

## Files

| File | Contents |
| --- | --- |
| [reading.md](reading.md) | Italian passages, supplied letters, doubts and English translations |
| [decryption.txt](decryption.txt) | Plaintext rows with one character per sign and a source note |
| [key.tsv](key.tsv) | One row per label |
| [channel.tsv](channel.tsv) | Fitted probabilities |
| [check.md](check.md) | Method, results and source credits for both TSV files |

<a name="12-credits"></a>

## Credits

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
DECODE (DECRYPT) supplied the images for [R5464](https://de-crypt.org/decrypt-web/RecordsView/5464) and [R5465](https://de-crypt.org/decrypt-web/RecordsView/5465).
The images are for research only. No image or crop appears here.

Daniel Bourdeau made the [CypherSolver](https://github.com/dbourdeau/cyphersolver) transcription for the first readings and cross-checks.
His partial reading of R5464 on 7 November 2026 included "sempre desiderat amici" and "facto stamatina tornare".
On 12 November he reported indications of Italian and Latin in R5465, with fragments in both languages.

[Sforza letters](../README.md) · [Back to top](#r5464-and-r5465-testing-a-shared-sforza-cipher-key)
