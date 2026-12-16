<a name="francia-346-cipher-letters-of-1632-to-1634-in-the-vaticans-france-series"></a>

# Francia 346. The Barberini-Ceva cipher, 1632 to 1634

These Italian dispatches mention the Imperial court, plenipotentiaries and a proposal for universal peace.
The solver recovered 39 of 40 letter codes from the ciphertext alone.

[Letters](#what-the-letters-say) · [Scores](#accuracy-and-recovery) · [Errors](#where-the-key-fails) · [Method](#method) · [Appendix and limits](#limits-and-appendix) · [Files](#files) · [Terms](#terms) · [Credits](#archival-credits)

The [full collection](../francia-346-full/README.md) gives later readings with the published key.
This selection preserves the first readings and compares them with that key.

## What the letters say

The [Italian passages and translations](reading.md) identify each record, page and row.
The published key confirms 19 of 21 names and phrases, supports two in part and contradicts none.

| Subject | Examples |
| --- | --- |
| People and powers | Benavides in seven places, the Imperial court, the Swedes and Germans, and plenipotentiaries (envoys with full powers to negotiate) |
| Places | Nuremberg in [R76](../francia-346-full/r76.md) and Regensburg in [R78](../francia-346-full/r78.md) |
| Peace and war | "Universal peace", "maritime forces", "victory" and "a successor" |
| Business | An embassy, a priory, "the offers of pensions" and a "writing" (a document) |
| Dates | 30 November, 3 December, February and "the 23rd of last month" |

<a name="the-check-in-short"></a>

## Accuracy and recovery

Of the 7,012 displayed tokens that represent single letters, 6,953 are correct (99.2%).
The same 6,953 letters account for only **65.7% of all 10,591 graded outputs**.
The remaining 3,579 non-letter tokens include syllables, nulls and pairs taken across code boundaries.

| Measure | Result for the 13 main records |
| --- | ---: |
| Letter codes correctly identified | 39 of 40 |
| Reference letters with a displayed value | 93.8% (7,012 of 7,474) |
| Precision among these letters | 99.2% (6,953 of 7,012) |
| Recovery of all reference letters | 93.0% (6,953 of 7,474) |
| Correct values among displayed code types | 39 of 69 |
| Equal letters after alignment by record | 74.9% (7,966 of 10,641) |
| Alignment with a different record | 35.9% (only the percentage is available) |

The [detailed comparison](check.md) gives the counts for each group, including four independent sources of plaintext.

<a name="what-the-read-gets-wrong"></a>

## Where the key fails

The solver treats each digit pair as one letter.
Of its 80 pair codes, 40 represent letters, 22 represent syllables, eight are nulls and ten are false pairs.
The solver displays a letter for 29 of those 40 non-letter types.

- **Letters.** All 59 errors on graded single letters come from `07`. The solver gives *l* for *h*.
- **Syllables.** These include *che* (that), *per* (for) and *di* (of).
  Two [reference values](check.md#reference-text) come from a later reading of contemporary decipherments.
- **Words and names.** The solver misses all 780 three-digit codes. After one of these, it can misread every pair up to the next word space.
- **Artificial letters.** Tests on letters made with a known key gave 99.3% to 99.8% correct output.
  They used letter codes alone and could not reveal errors on syllables, nulls or words.

[Back to top](#francia-346-the-barberini-ceva-cipher-1632-to-1634)

<a name="how-it-was-read"></a>

## Method

I read 12,283 tokens in 13 records without a key, a known plaintext passage or another cipher.
I consulted George Lasry's published key only after fixing the result.

1. **Divide the digits.** The solver inferred a rule from the ciphertext.
   Treat a lone `6` as a space, a lone `2` as a null and the other digits as pairs.
2. **Score candidate keys.** I used Italian letter frequencies from Muratori's writings.
   The catalogue identifies the language. One group of records scored slightly higher in Spanish.
3. **Compare 100 random starts.** All finished within 18.9 nats of the best score.
   Of these, 37 reached the limit of 200 steps.
4. **Print a letter** when a code occurs at least three times and at least 90% of starts within 100 nats agree.
   This displays 69 of 80 code types and 90.4% of tokens (11,101 of 12,283).

<a name="caveats"></a>

## Limits and appendix

The R74 to R78 transcriptions draw on earlier human readings.
For the later leaves I used a reconciled draft. Applying the published key to the same digits can leave a transcription error invisible on both sides.

I reconstructed the reference boundaries for R76 and the later leaves.
On four records with earlier boundaries, the reconstruction matches 98.1% of letter codes (2,634 of 2,684).
The comparison excludes 1,041 reference tokens containing doubtful digits. It treats *u* and *v* as one letter and *i* and *j* as one.

The output often has *fratelo* for *fratello* (brother) or *toco* for *tocco* (touch).
These forms may reflect the clerk's spelling or an error in the reading.

Six records in the [appendix](check.md#six-additional-records) use a second key fitted to all 19 records.
It gets 38 of 76 displayed code types right.

## Files

| File | Contents |
| --- | --- |
| [Readings](reading.md) | Names, phrases, Italian passages, English translations and individual checks |
| [Decryption](decryption.txt) | All 498 rows, with gaps and DECODE page labels |
| [Inferred keys](key.tsv) | Main and appendix readings for each pair |
| [Code comparison](key_check.tsv) | Inferred and published values side by side |
| [Results](check.md) | Scores, controls and errors |
| [Transcription guide](TRANSCRIPTION.md) | Page index and notation for the [later leaves](transcription/) |

<a name="words-used-here"></a>

## Terms

A **code** is a group of digits standing for a letter, syllable, word or nothing.
A **null** contributes nothing to the plaintext. A **token** is one occurrence of a code.
The **cut** is the division of the digits into codes.

A **crib** is a known piece of plaintext. A **random start** begins a search from a random key.
A **nat** is a unit of log likelihood. Higher scores indicate a better fit.
A **twin** is an artificial test letter with a known key.

## Archival credits

Archivio Apostolico Vaticano, Segreteria di Stato, **Francia 346**.
The main reading covers R74, R75, R76, R77, R78, R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648.
The appendix adds R5642, R5645, R5646, R5649, R5650 and R5651.

Cite [DECODE](https://de-crypt.org/decrypt-web/RecordsView/74) (DECRYPT) and the record numbers.
The images are for research only and do not appear here.
[CypherSolver](https://github.com/dbourdeau/cyphersolver) calls this the Barberini-Ceva cipher in `targets/ceva1632/cipher.py`.

George Lasry published his reconstruction on DECODE. His key note is dated 24 October 2020.
See G. Lasry, B. Megyesi and N. Kopal, ["Deciphering papal ciphers from the 16th to the 18th Century"](https://doi.org/10.1080/01611194.2020.1755915),
*Cryptologia* 45(6), 2021 (online 2020).

[All collections](../README.md) · [Back to top](#francia-346-the-barberini-ceva-cipher-1632-to-1634)
