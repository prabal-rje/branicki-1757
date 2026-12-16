<a name="melchiorre-biglia-to-rome-december-1565-a-cipher-letter-from-vienna"></a>

# Melchiorre Biglia to Rome, a cipher letter from Vienna, December 1565

Two readings agree on **82.2% of aligned letters** once gaps are set aside.
They disagree on how the cipher works. Biglia's two-digit syllables explain much of the difference.

[Passages](reading.md) · [Summary](#what-the-letter-says) · [Results](#comparison-with-the-published-reading) · [Errors](#where-the-reading-fails) · [Method](#decipherment) · [Caveats](#caveats) · [Glossary](#words-used-here) · [Files](#files)

Veneranda Biblioteca Ambrosiana, Milan, **Trotti 22**, register of Melchiorre Biglia's letters.
Letter 2 occupies fol. 7r, lines 33 to 45, and fol. 7v, lines 1 to 23.
The Università Cattolica digital library holds the images. I know of no DECODE record for this letter.

Brice Dudout transcribed the digits, reconstructed a key from the ciphertext and published a reading in
[*L'Europe chiffrée*](https://bdudout.github.io/europe-chiffree/en/documents.html) on 29 October 2026.
No contemporary key is known. I used his transcription from [CypherSolver](https://github.com/dbourdeau/cyphersolver), `targets/biglia1565`.
I consulted his key and plaintext only after completing my reconstruction.

<a name="what-the-read-says"></a>

## What the letter says

The [Italian and English passages](reading.md) come from my reconstruction.
The comparison measures letter agreement. It does not verify each interpretation.

- **First person.** "Me", "trouarmi" and "certifico" appear alongside "afezione e deuotione" (affection and devotion) and "tante amoreuoli nimostratione" (so many loving demonstrations).
- **Troops.** "Milia fanti" suggests a thousand foot soldiers and "[d]ue mila cauali" two thousand horse. The phrase "li capi di ss[e] fanti" refers to their captains.
- **Rank and kinship.** "Uerso el re" means "toward the king". Someone wished to send a person "di su[o] sangue", of his own blood.
- **Date.** The last line has "di ·ecembre del", of December, of [the year].

<a name="the-check-in-short"></a>

## Comparison with the published reading

I aligned the letters within each word at the same position in the digit stream.
For example, if a position has no proposed letter (`·`), the first measure skips the gap. The second counts it as an error.

| Comparison with Dudout | Result |
| --- | ---: |
| Aligned letters, ignoring gaps | 957 of 1,164 (82.2%) |
| Aligned letters, counting gaps as errors | 953 of 1,407 (67.7%) |
| Words shifted by 1 to 5 places | 27.7% to 32.4% |
| Words shuffled with 20 random seeds | 29.0% on average |
| Exact words, ignoring gaps | 151 of 359 (42.1%) |
| Cipher elements at the same position and length | 702 of 1,275 (55.1%) |
| Same measure excluding word spaces | 318 of 888 (35.8%) |
| Matching word boundaries | 376 of 379 |

See the [full comparison](check.md) for denominators, controls and results by class.

<a name="what-the-read-gets-wrong"></a>

## Where the reading fails

**Syllables.** I treated each digit outside a word space as a separate cipher element.
That division misses all 521 two-digit syllables. Even so, joining the two predicted letters recovers 307 of the 521 syllables.

**Whole words.** Three single digits stand for words, `9` for *e* (and), `4` for *quel* (that) and `3` for *questo* (this).
A one-letter prediction can reproduce only *e*.

**Zeros.** My model reads each of the 32 occurrences of `000` as a word space and a single 0.
In 21 cases the reference reading starts a pair with that last 0.

**Gaps and simulations.** The model supplies 1,246 of 1,539 letter positions (81.0%).
On simulated letters it got 88.2% to 91.8% of the displayed letters right.
The simulations assumed the same single-digit scheme, so they missed its cost on the manuscript.

[Back to top](#melchiorre-biglia-to-rome-a-cipher-letter-from-vienna-december-1565)

<a name="how-it-was-read"></a>

## Decipherment

1. **Input.** I used 2,303 digits in 36 lines, without a key, manuscript image, known phrase or related cipher.
2. **Boundaries.** I treated `00` as a word ending, `000` as a space followed by the code 0 and each remaining digit as a separate code.
3. **Italian model.** The training text contains 1.3 million letters from Milanese dispatches of the 1460s and 1470s, with word spaces. Merging `u/v` and `i/j` leaves 21 letters.
4. **Key recovery.** A hidden sequence of letters produces the observed digits. Expectation maximisation (EM) estimates the probabilities in the [key](key.tsv).
   Each of the 10 digits has two to five possible letters with a share of at least 0.1 each.
5. **Search.** I ran 100 random starts and refined the best 40 with a longer letter context.
   I display a letter when the top 5 starts agree and the best assigns probability 0.7 or higher.
6. **Control.** In the first stage with 20 starts, shuffled digits scored −3,965.4 in log likelihood. The actual digits scored −3,668.5.

## Caveats

Dudout's modern reconstruction gives a sense for 95.0% of the words.
It classes 313 as certain, 42 as probable, 7 as restored and 19 as unresolved.
I count probable and restored words as correct in the comparison.

- I divided Dudout's text into codes using the fewest possible codes. Some words allow two divisions.
- Both readings inherit any errors in the shared transcription. The language model predates the letter by about a century.
- Short words are the least certain. A form read as "lo" or "la" (the) occurs 25 times. It could be a title or an error.
- Before the comparison I saw counts of reference codes by class. I had already fixed the method and display rule. I saw no key values or plaintext.

## Words used here

| Term | Meaning |
| --- | --- |
| Code | One or two digits representing a letter, syllable or word |
| Cut | A division of the digit stream into cipher elements |
| EM | A method that updates probabilities in steps to improve the fit to the text |
| Folio | One leaf. 7r is the front of leaf 7 and 7v the back. |
| Log likelihood | A measure of how well the model explains the text. Higher values indicate a better fit. |
| Crib | Plaintext known in advance |
| Random start | One search from a randomly chosen key |
| Twin | A simulated letter encrypted with a known key and read by the same method |
| Gap | A position without a displayed letter, marked `·` |

## Files

[Italian and English](reading.md) · [Comparison](check.md) · [Decryption by folio and line](decryption.txt) · [Fitted key](key.tsv) · [Comparison of digit values](key_check.tsv)

The images and Dudout's transcription remain with their respective sources.

[All collections](../README.md) · [Back to top](#melchiorre-biglia-to-rome-a-cipher-letter-from-vienna-december-1565)
