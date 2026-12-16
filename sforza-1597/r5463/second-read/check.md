<a name="decode-record-5463-second-read-what-supports-the-read-and-what-does-not"></a>

# R5463. A second reading from a separate transcription

The two readings agree at 94.9% of the 976 aligned positions where both display a letter.
Both recover passages about practice and experience in writing in cipher.

[Results](#results) · [Signs](#signs-and-transcription) · [Key](#recovering-the-key) · [Display rule](#the-key-and-displayed-letters) · [Simulations](#simulated-letters) · [Controls](#controls) · [Two transcriptions](#comparing-the-transcriptions) · [Blind readings](#blind-readings) · [Limits](#limits) · [Files](#files) · [Credits](#credits)

[Italian and English](reading.md) · [First reading](../reading.md) · [First set of tests](../check.md) · [Plaintext rows](decryption.txt)

<a name="1-in-short"></a>

## Results

The second reading uses my transcription of one page of Italian ciphertext.
Coverage measures how often a letter appears. Only the simulations have a known plaintext for measuring accuracy.

| Measure | Result |
| --- | --- |
| Signs and labels | 1,137 signs in 37 rows, 37 labels |
| Displayed letters | 1,110 of 1,137 signs (97.6%) |
| Starts in the leading group | 94 of 100 |
| Displayed letters matching the key | 1,079 of 1,110 (97.2%) |
| Shuffled signs with original pair counts | 25 of 100 starts in the leading group, 58.1% coverage |
| Agreement with the new method on the first transcription | 92.0% of 984 positions |
| Agreement with the first reading | 94.9% of 976 positions |
| Blind estimates of letters that made sense | About 87% and 72% of displayed letters. Both readers found sentences. |
| Accuracy on five simulated letters of this size | 84.3% to 90.0% of displayed letters, mean 87% |

<a name="2-the-signs-our-transcription"></a>

## Signs and transcription

A sign is one occurrence of a written symbol. A label such as `G023` names its shape.
I used the same labels across all nine records in the box. Errors can split a shape across labels or group different shapes together.

I made [this transcription](../../transcription/R5463_p_signs.txt) from the DECODE image.
One machine reader covered the page. A second model checked selected positions only.

For a blind test I presented the two halves again as separate pages under new names.
They shared 26 labels. The matching procedure assigned the same sign to 16 of them (62%).

Where two labels are possible (`G009|G023`), I used the first.
A final `?` marks a doubtful sign that I retained.
Joined ink (`[...~...]`), an unclassified sign (`[?]`), a gap (`[gap]`) and clear text (`[cleartext]`) interrupt the sequence.
All three breaks on this page are joined ink.

<a name="3-how-we-found-the-key"></a>

## Recovering the key

The order-4 letter model uses 1.32 million letters from five printed volumes of Milanese diplomatic dispatches of the 1460s and 1470s (Mandrot and Gingins-La Sarra).
Each of 100 starts ran for 600,000 simulated annealing moves.
Ten starting keys came from sign counts. The other 90 were random.
None used an earlier solution, a key from CypherSolver or a manuscript key sheet.

A key belongs to the leading group if it agrees with the top key at 90% or more of sign positions.
A label is *firm* if at least 18 of the 20 best keys give it the top key's letter.

The leading group attracted 94 of the 100 starts. Four other groups had 3, 1, 1 and 1.
All 37 labels met the test for a firm value.

On two simulations I compared using the first label with mixing both alternatives.
The starts used the first label in both cases. The error rates differed by at most 0.005.
I selected the first label before decoding.

[Back to top](#r5463-a-second-reading-from-a-separate-transcription)

<a name="4-the-decode-the-display-rule-and-the-key"></a>

## The key and displayed letters

I fitted the probability table from the one key in the leading group using expectation maximisation (EM).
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

The key alone gives 1,079 of the 1,110 displayed letters (97.2%).
The other 31 depend on context.

A displayed letter must meet three conditions.

1. Its label is firm.
2. The readings from all distinct keys in the leading group agree. This group had only one key.
3. The probability of the letter is at least 0.7.

I chose the table structure and threshold on simulated letters before seeing any manuscript result.
A middle dot (`·`) marks a withheld letter or the one null.

An exact reconstruction of [decryption.txt](decryption.txt) requires the language model and decoding code, which are separate from this collection.
Repeating the decoding from the saved starts reproduced the result at every position.

<a name="5-twins-of-this-size"></a>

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

Each test matched the page's sign count and row lengths.
The table gives fractions. For example, 0.866 means 86.6% of the displayed letters were correct.

| Test | Reader setting | Starts in leading group | Coverage | Accuracy of displayed letters |
| --- | --- | ---: | ---: | ---: |
| 1 | primary | 99 of 100 | 0.807 | 0.866 |
| 2 | primary | 95 of 100 | 0.808 | 0.900 |
| 3 | primary | 78 of 100 | 0.789 | 0.884 |
| 4 | primary | 70 of 100 | 0.734 | 0.843 |
| 5 | primary | 20 of 100 | 0.828 | 0.866 |
| 6 | cleaner | 99 of 100 | 0.872 | 0.903 |
| 7 | noisier | 31 of 100 | 0.632 | 0.847 |
| R5463 | unknown | 94 of 100 | 0.976 | not measured |

The five primary tests averaged 87% accuracy. Across all seven, 20 to 99 starts reached the leading group, compared with 94 for R5463.
The manuscript has higher coverage than any simulation (97.6% against 63.2% to 87.2%).
One possible explanation is that the transcription has fewer, more consistent labels. The cause remains open.

**Two further tests failed to converge.** They matched Bourdeau's longer transcription (1,372 signs) and used a noisier reader.
In each case only one of 100 starts reached the leading group.
Coverage was 58.2% and 25.4%. Accuracy among displayed letters was 84.5% and 87.9%, respectively.

Every simulation assumes one writer and one key structure.
The halves of manuscript pages look more alike in the comparison tests than halves of the simulations.
No setting has an established match to the manuscript.

<a name="6-controls"></a>

## Controls

**Adjacent pairs.** I joined all uninterrupted runs on the page into one sequence, shuffled it and repeated the analysis.
The shuffle preserved each adjacent pair count. At most 0.0026 of pairs could cross a boundary between runs.
The leading group attracted 25 of 100 starts. The reading still displayed letters at 58.1% of signs.

**Held-out page.** R5463 has only one page, so this test was unavailable.

**Training text.** The longest passage shared with the training text was `perintenderepiucose` (19 letters).
The seven simulations yielded 14 to 21 letters, the two failed searches 16 and 20, and the shuffle 12.
A match of 19 letters does not establish that the reading is correct.

**A name.** Row L33 gives "Zohane Antonio da Pavia".
Neither `zohaneantonio` nor `antoniodapauia` occurs in the training text.

[Back to top](#r5463-a-second-reading-from-a-separate-transcription)

<a name="7-the-earlier-read-and-the-second-read-side-by-side"></a>

## Comparing the transcriptions

The [first reading](../check.md) and the cross-check both use Daniel Bourdeau's transcription.
The cross-check runs the new method on that transcription.
I kept the two transcriptions of the same DECODE image separate.

| Measure | First reading | Cross-check | Second reading |
| --- | --- | --- | --- |
| Transcription | Bourdeau | Bourdeau | Mine |
| Starts | 50 initial, 50 from the best initial key | 100 independent | 100 independent |
| Signs | 1,372 | 1,372 | 1,137 |
| Coverage | 78.0% | 77.7% | 97.6% |
| Starts in the leading group | 16 of 50 initial, 17 in the competing group | 20 of 100 | 94 of 100 |
| Simulated letter accuracy | 86% to 90% in four of five tests. One wrong key. | Two failed searches at this size | 84.3% to 90.0%, mean 87% |

Two alignments measure agreement where both readings display letters.

- **Cross-check.** I removed nulls and aligned the two most probable letter sequences by edit distance. They agree at 92.0% of 984 positions.
- **First reading.** A global alignment with the [first plaintext](../decryption.txt) lets `·` match any letter. The readings agree at 94.9% of 976 positions.

With the second alignment, shuffling the letters gives 39.1% agreement.
Four pairs of different pages from R5463 to R5465 give 48.7% to 68.9%.
Unrelated passages can therefore agree at roughly 40% to 70% of positions under this test.

The [earlier passages](../reading.md) include "Antonio da Pa·ia", "che spero receuere", "solum per long·· exercitatione et perientia" and "honesto modo per intendere piu".
All four recur with small differences.

<a name="8-two-blind-readers"></a>

## Blind readings

On 12 November 2026 two large language models judged each case separately.
I fixed the cases, random seeds, instructions and decision rule in advance.
Each reader saw three unspaced texts in random order, without source names, dates, archive details, keys or notes.

- The plaintext reading omitted agreed nulls and marked breaks with `…`.
- Control W shuffled whole words and restored the original line lengths.
- Control L shuffled letters within each word, leaving gaps in place.

A unigram model split words using the vocabulary of the Milanese dispatches.
A text counted as connected sentences if both readers ranked it first, identified the same language and judged it to contain sentences.

For calibration I repeated the test on a simulation of R5464 and R5465 in the layout of R5465.
The readers did not know it was simulated. The key gave 94.2% correct letters among those displayed.

When a reader included gaps, I divided its estimate by the fraction of positions showing letters.
This fraction was 1,110 of 1,136 for R5463 and 4,771 of 5,305 for the simulation.
Parentheses give the original estimates. "As given" means the reader did not specify a denominator.

| Text | Reader 1 | Reader 2 | Both ranked it |
| --- | --- | --- | --- |
| R5463 | About 87% (85% with gaps) | About 72% (70% with gaps) | First |
| W, words shuffled | About 46% (45%) | About 31% (30%) | Second |
| L, letters shuffled | About 2% (2%) | About 5% (5%) | Third |
| Simulation, separate case | About 67% (60% with gaps) | About 60% (as given) | First |

Both readers identified Italian and judged R5463 and the simulation to contain sentences.

- Reader 1 wrote, "It reads substantially as connected sentences in a letter concerning instruction and writing in cipher."
- Reader 2 wrote, "It reads as sentences for most of its length."

The manuscript led control W by about 41 percentage points for each reader.
The simulation led W by about 56 points for Reader 1 and 35 for Reader 2, using the latter's original estimates.
Both readers preferred the manuscript even though its accuracy is unknown.
The same models gave the [first reading](../check.md#blind-readings) about 70% to 75% and 65%.

### Checking the quotations

I compared each quotation with the text the reader saw.
All 13 from Reader 1 and 17 of 19 from Reader 2 matched.
Reader 2 wrote "amicitia" for `amicicia` and "tanti" for `tenti` across L11 to L12.

Reader 1 cited "zohane antonio da pauia" in L32 to L35. Reader 2 identified "Messer Zohane Antonio" in L01.
Both cited the passage about long practice and experience in L27 to L28.

For the simulation, all 14 quotations by Reader 1 matched exactly.
Of Reader 2's 13 quotations, six matched exactly, one matched after dropping gap marks and three matched only as separate fragments.
The other three did not match.

[Back to top](#r5463-a-second-reading-from-a-separate-transcription)

<a name="9-what-does-not-support-the-read"></a>

## Limits

No key sheet or clear text verifies the reading. The machine transcription and the proposed words still need comparison with the manuscript.
The first reading's simulations include a wrong key that still displayed letters at 66% of 1,372 signs.

The model can produce familiar phrases from the dispatches.
Repeated passages and names absent from the training text carry more weight.
Blind estimates measure readability. They cannot establish how many letters are correct.

<a name="10-the-files"></a>

## Files

| File | Contents |
| --- | --- |
| [reading.md](reading.md) | Italian passages, supplied letters, doubts and English translations |
| [decryption.txt](decryption.txt) | Plaintext rows with one character per sign and a source note |
| [key.tsv](key.tsv) | One row per label |
| [channel.tsv](channel.tsv) | Fitted probabilities |
| [check.md](check.md) | Method, results and source credits for both TSV files |

<a name="11-credits"></a>

## Credits

Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597.
[DECODE R5463](https://de-crypt.org/decrypt-web/RecordsView/5463) (DECRYPT) supplied the image for research only. No image or crop appears here.

Daniel Bourdeau made the [CypherSolver](https://github.com/dbourdeau/cyphersolver) transcription for the first reading and cross-check.
His notes identify "desideroso", "sperare" and "perche".

[Sforza letters](../../README.md) · [Back to top](#r5463-a-second-reading-from-a-separate-transcription)
