<a name="jean-bazin-to-henri-de-valois-king-elect-of-poland-cracow-september-1573"></a>

# Jean Bazin to Henri de Valois, king-elect of Poland, September 1573

From Cracow, Jean Bazin reports on the disputed coronation date, the Danzig settlement and a truce with Muscovy.
The letter also reveals a problem with the manuscript. The two middle leaves read in reverse order.

[French](reading.md) · [English](translation.md) · [Page order](#what-the-decipherment-adds) · [Summary](#what-the-letter-says) · [1867 edition](#comparison-with-the-1867-edition) · [Key](#the-cipher-and-the-key) · [Method](#decipherment) · [Limits](#limits) · [Glossary](#glossary) · [Files](#files)

Bibliothèque nationale de France, **Cinq cents de Colbert 338, pp. 191 to 198**.
[Gallica manuscript, ark btv1b10033937d](https://gallica.bnf.fr/ark:/12148/btv1b10033937d).
[CypherSolver](https://github.com/dbourdeau/cyphersolver) listed catalogue entry 1571 as open on 11 November 2026.

The French court sent Bazin to Poland to report to the newly elected king.
The [1867 edition](https://archive.org/details/henridevaloisetl03noaiuoft) dates the letter **15 September 1573**.
My initial reading of the subscription gave "XX[e?]". The heading and the letter identify Henri, correcting my earlier attribution to Charles IX as recipient.

<a name="what-this-read-adds-to-the-print-of-1867"></a>

## What the decipherment adds

I recovered a key from 15,409 signs without a known phrase, key sheet or related cipher letter.
Only then did I find the clear text printed by the marquis de Noailles in *Henri de Valois et la Pologne en 1572*,
vol. 3 (Paris, 1867), pp. 475 to 484. Page 474 gives Bazin's instructions.

The edition contains gaps and no key. This reading adds a [sign table](key.tsv), [a comparison by label](key_check.tsv) and [seven omitted passages](check.md#5-passages-missing-from-the-edition).
The three longest omissions, on pp. 193, 195 and 196, have the strongest readings.
Three are about 75 to 300 letters long. Four are shorter.

**Reading order.** The text follows pages **191, 192, 195, 196, 193, 194, 197, 198**.
The [joins between leaves](check.md#8-the-order-of-the-pages) support this order.
Use the following links to follow the argument without changing the passage numbers.

| Manuscript pages | Passages | French | English |
| --- | --- | --- | --- |
| 191 to 192 | 1 to 5 | [French](reading.md#p191) | [English](translation.md#p191) |
| 195 | 9 to 11 | [French](reading.md#p195) | [English](translation.md#p195) |
| 196 (clear) | 15 | [French](reading.md#p196) | [English](translation.md#p196) |
| 193 | 6 to 8 | [French](reading.md#p193) | [English](translation.md#p193) |
| 197 to 198 | 12 to 14 | [French](reading.md#p197) | [English](translation.md#p197) |
| 198 (clear) | 16 | [French](reading.md#p198-clear) | [English](translation.md#p198-clear) |

Page 194 has no passage secure enough for the edited reading. The [decryption](decryption.txt) includes its rows.

## What the letter says

**Great Poland, p. 192.** The diet took up just three articles.
One asked a lord to choose between two offices. The print identifies the palatine of Cracow, also marshal of the realm.
The others concerned a financial accounting and religious liberty.

**Money and Danzig, p. 195.** Bazin names sums of three or four hundred thousand florins and fifty thousand florins a year.
Danzig settles for two hundred thousand florins, half now and half later.
The report mentions Denmark, the port and trade with Muscovy.

**The burial and coronation, p. 196, in clear.** The election set the coronation for 3 October.
That date is now in dispute. The late king must first be buried.

**Little Poland and Lithuania, p. 193.** Meetings remain uncertain.
Bazin refers to the chancellor and the archbishop. The print says the Infanta ordered rich garments "to show the contentment and the hope".

**The Muscovite and the Tartars, p. 197.** Asked for a truce until the coronation, the Muscovite grants a year.
Bazin suggests another election may follow if Henri fails to arrive by Saint Martin's day (11 November).
He attributes Lithuania's peace to the Muscovite's losses in a battle with the Tartars two years earlier.

**The Ottomans, pp. 197 and 198.** Letters from "Mahomet Bascha" congratulate the Poles on the election and urge payment of the Tartars' pension.
Polish frontier soldiers, called Cossacks, raided the Tartars and took eight pieces of artillery.
The raid angered "the Grand Seigneur". A dispatch promises redress and seeks to calm him.

**Requests, p. 198.** Bazin asks whether to write to "Monsieur d'Acqs" and seeks instructions about the cost of a castellan's horses and soldiers.

[Back to top](#jean-bazin-to-henri-de-valois-king-elect-of-poland-september-1573)

<a name="the-check-in-short"></a>

## Comparison with the 1867 edition

| Measure | Result |
| --- | ---: |
| Same letter where the two texts align | **84.1% (12,254 of 14,570)** |
| Range by page | 78.3% (p. 191) to 89.4% (p. 198) |
| Alignment with a different passage | 47.0% |
| Counting every extra decoded letter as an error | 80.1% |
| Firm names and facts confirmed | 18 of 18 |
| Proposed readings confirmed (Danzig, Muscovy and liberty of religion) | 3 of 3 |

The [French](reading.md) and [English](translation.md) texts retain the readings made before the comparison.
The print contradicts [four points](check.md#4-where-the-texts-disagree), including the number of horses and the destination of the late king's body.
Spelling changes and omissions in the edition also affect the scores.

## The cipher and the key

The [transcription](transcription.txt) uses 53 labels for sign shapes.
The key assigns one letter per label, with several labels for common letters.
No frequent label shows evidence of being a null.

The key matches the printed letter at 83.8% of aligned sign positions.
Twelve labels correspond to two common printed values each, for example e and i.
These account for the largest identifiable share of errors.

Seven labels may each represent two letters together, such as ss or ll.
The model allows only one. No label maps to `g`, which explains "arande" for *grande*.

<a name="how-it-was-read"></a>

## Decipherment

1. Two independent transcriptions agreed on 94% of 15,409 signs. For each recurring disagreement the model selected one of the two labels.
   It omitted signs present in only one transcription.
2. A language model scored the resulting plaintext using French chronicles, letters, memoirs and pamphlets from 1441 to 1666.
   A search of the training text found no trace of this letter. The longest shared passage was a 27-letter courtesy formula.
3. Of 120 random starts, 89 finished near the best score.
   I displayed a letter when at least 90% of those runs agreed. This supplied a letter at 99.3% of signs.

<a name="caveats"></a>

## Limits

A single word can mislead. Longer passages give more evidence.
The clear passages come from the scan and contribute no evidence about the cipher key.
The [comparison](check.md) uses one alignment based on my output, which favours the recovered key.

<a name="words-used-here"></a>

## Glossary

| Term | Meaning |
| --- | --- |
| Crib | A piece of plaintext known in advance |
| Null | A sign that gives no letter |
| Sign label | The name assigned to a shape in the transcription |
| Sign token | One occurrence of a sign |
| Diet | An assembly of the nobles of a region or of the realm |
| Castellan | The governor of a castle and its district |

## Files

[French reading](reading.md) · [English translation](translation.md) · [Edition, cover names and tests](check.md) · [Transcription](transcription.txt) · [Decryption](decryption.txt) · [Key](key.tsv) · [Values against the print](key_check.tsv)

[All collections](../README.md) · [Back to top](#jean-bazin-to-henri-de-valois-king-elect-of-poland-september-1573)
