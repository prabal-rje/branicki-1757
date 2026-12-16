<a name="morosini-1587-to-1589-cipher-despatches-of-the-vaticans-france-series"></a>

# Morosini's cipher dispatches from France, 1587 to 1589

What conditions would France put on publishing the decrees of the Council of Trent?
Three Vatican dispatches return to that question. The [Italian passages and English translations](reading.md) give the wording.

[Letters](#what-the-letters-say) · [Correction and scores](#comparison-with-the-published-key) · [Errors](#why-letters-go-missing) · [Method](#how-i-read-the-cipher) · [Tests](#shorter-passages-and-artificial-letters) · [Second search](#a-second-search) · [Limits](#limits-of-the-comparison) · [Files](#files) · [Terms](#terms) · [Credits](#archival-credits)

I recovered part of the plaintext from 232,130 digits in 35 DECODE records.
I used A. Meister's printed key and George Lasry's partial reconstruction only to check the result.

<a name="what-the-read-says"></a>

## What the letters say

| Subject | Passages |
| --- | --- |
| The Council of Trent | "Without any limitation" in [R18](reading.md#r18-page-1), "without any condition" in [R22](reading.md#r22-page-1). [R33](reading.md#r33-page-1) mentions the lords of Guise in the same discussion. |
| The Church in France | "The liberty of the church" may refer to the Gallican church. R18, R19 and R22 mention the nuncio, "monsignor of Rimini", the legate and the Holy See. |
| People and places | [Guise, the King, Navarre, Épernon, Montmorency and possibly the League](reading.md#names-places-and-dates). The dispatches name Paris, the Sorbonne, Chartres, Rome, Lyon, Orléans, Angers and Savoy. |
| Towns and soldiers | [R52](reading.md#r52-page-1) names the castellan of Angers and Monsieur de Brissac. A *martiale*, perhaps a marshal, has to come back with "possible speed". The passages also mention a castle, a [bridge on a river and soldiers receiving pay](reading.md#r58-page-1). |
| A June closing | "Most humble and most obedient servant" in [R57](reading.md#r57-page-2-a-closing). |

<a name="the-check-in-short"></a>

## Comparison with the published key

**Correction of 12 November 2026.** The files here use the second-best of 20 initial random starts to split the digits into cipher elements.
The rule specified the best start. The cause of the discrepancy is unknown.

| Measure | First reading, in these files | Reading under the stated rule |
| --- | ---: | ---: |
| Same boundaries as the reference | 74.4% (91,903 of 123,582) | 74.0% (91,481 of 123,582) |
| Precision on matched single-letter codes | 95.1% (80,553 of 84,667) | 95.2% (80,251 of 84,284) |
| Recovery of all single-letter codes | 72.7% (80,553 of 110,821) | 72.4% (80,251 of 110,821) |
| Correct code types with at least three matched letters | 31 of 34 | 31 of 34 |

The two readings differ on 25 of 135 shared code types.
The 12 shorter tests (up to 10,000 tokens) followed the rule. The six longer tests remain unchecked for this discrepancy.

**Why the percentages differ.** Both scores count the same 80,553 correct letters in the first reading.
Precision counts only the 84,667 single-letter codes whose boundaries match. Recovery includes all 110,821 reference letters, even those the solver split incorrectly.

Of the 88,127 proposed letter codes that match *any* reference code, 91.4% give the right letter.
A separate [line-by-line comparison](check.md#letter-agreement-by-line) found 83.2% agreement (98,964 of 118,881 aligned pairs).
Shifting the reference by seven lines gave 31.0% (36,533 of 117,814).

[Back to top](#morosinis-cipher-dispatches-from-france-1587-to-1589)

<a name="what-the-read-gets-wrong"></a>

## Why letters go missing

- **Boundaries.** The printed key uses `212` for *a*. The solver accepts three digits only when the middle one has a dot.
  It splits `212` into `21` and `2`, giving *ai*. This rule misses all 10,520 undotted three-digit letters, 8.5% of 123,582 tokens.
- **Letter values.** The solver reads `2` as *i* instead of *a* (3,398 graded tokens).
  It drops `1`, which stands for *r* (679 tokens).
- **Nulls.** The printed key drops `8`, alone or with the next digit.
  The solver prints letters for all 949 reference nulls with matching boundaries.
- **More than one letter.** The solver assigns at most one letter per code.
  Some two-digit codes stand for syllables such as *et* (and), *con* (with) and *qu* (4,608 occurrences).
  Others represent *che* (that), *per* (for), *non* (not) and other short words (3,346 occurrences).

<a name="how-it-was-read"></a>

## How I read the cipher

I combined the 35 DECODE transcriptions, retaining the dots.
The search used the ciphertext alone, without a key, a known plaintext passage or another cipher.

1. **Identify possible codes.** Allow one or two digits, or three with a dot on the middle digit.
   A dot changes the code type. Three-digit codes represent words and receive no letter.
2. **Score the Italian.** Estimate each letter's probability from the preceding four.
   The order-5 model uses 11.2 million letters from 15th-century Milanese dispatches and ten historical Italian prose texts.
3. **Search for a key.** Of 100 random starts, 13 reached the best score.
   Another 16 came within 0.13 nats of it.
4. **Display a value** for codes seen at least three times when at least 90% of those 29 starts agree.
   This covers 99.0% of tokens (133,724 of 135,052). Rare codes and word codes account for the gaps.

The key treats 9,870 tokens (7.3%) as nulls. They include `1`, `19`, `56`, `65`, `76` and several dotted codes.

## Shorter passages and artificial letters

I repeated the search on [18 passages](check.md#shorter-passages) of 1,000 to 50,000 tokens.
Three produced the wrong key despite agreement among random starts.

| Tokens | Records |
| ---: | --- |
| 1,000 | R17 |
| 10,000 | R35 to R38 |
| 50,000 | R30 to R44 |

Before comparing the reading with Meister's key, I made [artificial letters](check.md#artificial-test-letters) of the same sizes.
They followed the solver's assumptions, so they could not expose the missing three-digit codes.
None produced a wrong key.

Mean recovery by size ranged from 49.7% to 72.7% on the real text, including the full collection.
The artificial letters gave 81.1% to 96.6% recovery. At full length they gave 99.6% to 99.9% precision and 95.4% to 95.8% recovery.
The artificial recovery measure also counts nulls and word codes in its denominator.

## A second search

After the comparison, I tested a search for missing two-digit codes, undotted three-digit codes and word codes.
I hid examples in artificial letters. The search found a frequent pair that meant nothing, classified it as a word and missed the rarer forms.
I stopped there. This second search has no results for the historical letters.

[Back to top](#morosinis-cipher-dispatches-from-france-1587-to-1589)

<a name="caveats"></a>

## Limits of the comparison

- **Reference text.** Applying the printed key to DECODE's transcriptions gives an estimated 1% to 3% letter error rate.
  The reference selects one set of boundaries where several are possible. It includes 41 tokens that cannot match.
- **Prior information.** Before the search I knew the reference contained 123,582 tokens. I did not use this count to fit or tune the model.
- **Spelling and dates.** Single consonants in *dela* and *tuto* may reflect the scribe's spelling. I did not count them as errors.
  The years remain unread. I did not test which codes represent numbers.
- **Language.** I used Italian throughout. Earlier readings identify R35 as a Spanish memorandum. It has the lowest precision of the 35 records.
- **Interpretation.** The comparison scores letters. It does not verify each name or English translation.

## Files

| File | Contents |
| --- | --- |
| [Selected readings](reading.md) | Italian quotations with record, page, line and English translation |
| [Decryption](decryption.txt) | All 3,572 lines, including gaps |
| [Recovered key](key.tsv) | One row per code type |
| [Key comparison](key_check.tsv) | Values and counts beside the published reading |
| [Checks](check.md) | Counts, shorter passages, controls and the corrected result |
| [R31 transcription guide](TRANSCRIPTION.md) | My separate transcription of six pages, distinct from the DECODE transcriptions used above |

<a name="words-used-here"></a>

## Terms

| Term | Meaning |
| --- | --- |
| Code or cipher element | One to three digits representing a letter, syllable, word or nothing |
| Boundaries or cut | Where one code ends and the next begins |
| Token | One occurrence of a code |
| Null | A code with no plaintext value |
| Nomenclator | The part of a key for words and names |
| Crib | A known piece of plaintext |
| Random start | One search from a randomly chosen key |
| Window | A passage read independently |
| Twin | An artificial test letter with a known key |
| Nat | A unit of log likelihood. A higher score indicates a better fit. |
| Nuncio | The Pope's ambassador |

## Archival credits

Archivio Apostolico Vaticano, Segreteria di Stato, **Francia 18/3** ([R17](https://de-crypt.org/decrypt-web/RecordsView/17)) and **Francia 22** (R18 to R22, R27 to R49, R51, R52 and R55 to R58).
Volunteers transcribed the records for **[DECODE](https://de-crypt.org/)** (DECRYPT). Cite DECODE and the record numbers.
The images and volunteer transcriptions are for research only and do not appear here.

A. Meister, *Die Geheimschrift im Dienste der päpstlichen Kurie* (Paderborn, 1906), pp. 393 to 394, no. 40.
George Lasry's partial reconstruction accompanies [R18](https://de-crypt.org/decrypt-web/RecordsView/18) (October 2020).

[All collections](../README.md) · [Back to top](#morosinis-cipher-dispatches-from-france-1587-to-1589)
