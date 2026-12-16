<a name="biglia-december-1565-the-check-against-dudouts-reading"></a>

# Biglia, December 1565. Comparison with Brice Dudout's reconstruction

The two methods recover much of the same Italian despite assigning different lengths to the cipher elements.
The most direct comparison is [letter agreement within words](#6-letter-agreement-within-words).

[Sources](#1-what-was-compared) · [Models](#2-the-two-cipher-models) · [Boundaries](#3-cipher-boundaries) · [Values](#4-values-at-matching-boundaries) · [Syllables](#5-joining-letters-into-syllables) · [Letters](#6-letter-agreement-within-words) · [Simulations](#7-simulated-letters) · [Limits](#8-limits)

Milan, Veneranda Biblioteca Ambrosiana, Trotti 22, letter 2, fol. 7r, lines 33 to 45, and fol. 7v, lines 1 to 23.
I know of no DECODE record or contemporary key for this letter.

## 1. What was compared

The first part of [the decryption](decryption.txt) gives one prediction per cipher element.
The reference is Brice Dudout's reconstruction from ciphertext, published in [*L'Europe chiffrée*](https://bdudout.github.io/europe-chiffree/en/documents.html) on 29 October 2026.
I used the copy in [CypherSolver](https://github.com/dbourdeau/cyphersolver), `targets/biglia1565`.

I fixed my reading at 00:22 on 12 November 2026 (UTC−3). The comparison ran once, from 00:31 to 00:38.
It changed no key value or line of text.

I divided Dudout's reading into 1,275 elements, choosing the fewest codes where there was a choice.
For both texts I used lower case, mapped `v` to `u` and mapped `j` to `i`.

<a name="2-the-cipher-as-my-read-found-it-and-as-the-key-has-it"></a>

## 2. The two cipher models

| Element | Model fitted from digits | Dudout's key |
| --- | --- | --- |
| Word space | `00` | `00` |
| Single digit | One element with several possible letters | A vowel or consonant. For example, 5 can be a or n. |
| Pair | No syllable pairs | Usually a consonant digit followed by a vowel digit |
| Whole word | No separate word codes | A small set, including 4 for "quel" |
| `000` | Space followed by the code 0 | Usually a space followed by a pair starting with 0 |

The [key comparison](key_check.tsv) lists my letter choices beside the single-digit values in Dudout's reading.

<a name="3-the-cut"></a>

## 3. Cipher boundaries

| Reference elements | Same position and length |
| --- | --- |
| All | 55.1% (702 of 1,275) |
| Not word spaces | 35.8% (318 of 888) |
| One digit | 100% (326 of 326) |
| Two digits | 40.4% (376 of 931), all word spaces |
| Three digits or more (words that the reading does not split) | 0% (0 of 18) |

The readings agree at 376 of 379 `00` boundaries.
None of my word spaces falls inside a reference word.

- **Three zeros.** In all 32 cases, I read a space and a single 0. The reference has a space followed by a pair starting with 0 in 21 cases.
  In 3 cases an undivided word follows the space. In 8 cases a lone zero follows.
- **Four zeros.** In all 3 cases, the reference has a word space followed by the code 00. My model gives one space.

<a name="4-the-letters-on-the-codes-that-my-cut-matches"></a>

## 4. Values at matching boundaries

| Reference elements | With a displayed value | Correct among displayed | Correct among all |
| --- | --- | --- | --- |
| All | 94.2% (660 of 701) | 91.7% (605 of 660) | 47.5% (605 of 1,275) |
| Not word spaces | 87.7% (278 of 317) | 82.4% (229 of 278) | 25.8% (229 of 888) |

These figures use the reported scoring counts, 701 and 317.
The boundary comparison in section 3 reports 702 and 318. The tables do not explain the difference of one in each count.

| Reference class | Codes | Matched | Correct among displayed |
| --- | ---: | --- | --- |
| letter | 288 | 98.6% (284) | 85.1% (212 of 249) |
| syllable | 521 | 0% (0) | none matched |
| word | 47 | 48.9% (23) | 50.0% (11 of 22) |
| word space | 387 | 99.2% (384) | 98.4% (376 of 382) |
| not fixed in the reading | 32 | 34.4% (11) | 85.7% (6 of 7) |

- The 23 matched word codes include 12 instances of 9 ("e"), 8 of 4 ("quel") and 3 of 3 ("questo").
  All 11 correct predictions are "e". The model also gives e for all 8 instances of 4.
- Six incorrect word spaces come from predicting letters at the lone zeros in section 3.
- "Not fixed" covers 22 undivided words and 10 single digits with only a bare value.

Word spaces account for most matches and require no key. Section 6 measures the letters separately.

[Back to top](#biglia-december-1565-comparison-with-brice-dudouts-reconstruction)

<a name="5-syllables-when-two-letters-are-joined"></a>

## 5. Joining letters into syllables

The first digit of a pair often yields the consonant and the second the vowel.
Joining the predictions inside each reference element recovers 307 syllables even though my model splits each pair.

| Reference class | Correct among all | Correct where no gap occurs |
| --- | --- | --- |
| syllable | 58.9% (307 of 521) | 79.5% (307 of 386) |
| letter | 73.6% (212 of 288) | 84.8% (212 of 250) |
| all but word spaces | 60.4% (536 of 888) | 79.4% (536 of 675) |

<a name="6-the-letters-word-by-word"></a>

## 6. Letter agreement within words

I matched each decoded word to the reference word at the same digits and aligned the letters by edit distance.
Of 381 words, 22 lack a reference spelling. **151 of the 359** scored words match exactly (42.1%).

| Measure | Gaps left out | Gaps counted as misses |
| --- | --- | --- |
| Equal letters, of aligned pairs | **82.2%** (957 of 1,164) | 67.7% (953 of 1,407) |
| Equal letters, of the reading's letters | 63.3% (957 of 1,513) | 63.0% (953 of 1,513) |

| Control (gaps left out) | Equal letters, of aligned pairs |
| --- | --- |
| Each word against the word 1 to 5 places later | 27.7% to 32.4% |
| Words in a random order (20 seeds) | 29.0% on average (26.4% to 31.5%) |
| Words of equal length in a random order (20 seeds) | 26.4% on average (24.3% to 31.1%) |

A single alignment of the whole letter gives 79.6% agreement (969 of 1,218).
Rotating the reference by half its length gives 38.6% (465 of 1,206).
Shuffling the words with 20 random seeds gives 39.3% on average.

Most omitted letters fall under gaps. The scored reference words contain 1,513 letters and my output contains 1,409 symbols.
Some codes spell more letters than they have digits. A model limited to one letter per digit cannot reproduce "che" or "qua" from two digits.

<a name="7-my-estimate-before-the-check"></a>

## 7. Simulated letters

| Measure | Twins (4 simulated letters) | Manuscript |
| --- | --- | --- |
| Correct among displayed letters | 88.2% to 91.8% | 82.2% word by word (957 of 1,164) |
| Letter positions with a prediction | 89.6% on average | 81.0% (1,246 of 1,539) |

The simulations assumed one code per digit.
They overestimated precision by 6.0 to 9.6 percentage points and coverage by 8.6 points because they shared the model's assumption about boundaries.

## 8. Limits

- **Reference.** Dudout recovered the sense of 95.0% of the words. He marked 313 certain, 42 probable, 7 restored and 19 unresolved. I accepted probable and restored words as correct.
- **Boundaries.** I supplied the divisions. Some words admit more than one, and 9 codes differ by a digit.
- **Context.** The comparison uses the value Dudout chose in each passage. Accepting any value allowed by his key raises agreement to 93.3% (616 of 660 displayed codes).
- **Transcription.** Both readings share any doubtful digits. The model supplies no value for a gap. Only the explicit gap penalty in section 6 counts it as an error.

[Biglia to Rome](README.md) · [Passages](reading.md) · [Back to top](#biglia-december-1565-comparison-with-brice-dudouts-reconstruction)
