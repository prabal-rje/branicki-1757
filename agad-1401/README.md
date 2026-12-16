<a name="agad-1401-a-polish-letter-on-stanisławs-abdication-4-february-1736"></a>

# AGAD 1401, Polish exiles and the abdication of Stanisław Leszczyński

On 4 February, probably in 1736, a writer in Prussia reports that France can no longer keep Stanisław on the Polish throne.
The exiles insist on two conditions for his abdication.

[Read the letter](reading.md) · [English](translation.md) · [Summary](#what-it-says) · [The cipher](#the-cipher) · [Checks](#decipherment) · [Date](#the-date) · [Addressee](#the-addressee) · [Earlier work](#earlier-work) · [Status](#status) · [Files](#files)

Archiwum Główne Akt Dawnych (AGAD), Warsaw, fonds 338, **1/338/0/1/1401**. [Catalogue and scans](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225114).

## What it says

The courier Orlik brings what he expects will be welcome news.
France has agreed preliminary articles with Vienna and announced an armistice. The Polish exiles despair.

They send Orlik back with two conditions.

1. The powers of Europe must recognise Stanisław as the lawfully elected King of Poland and let him keep the title for life.
2. Stanisław must call a Diet and exercise his royal rights there, including filling vacant offices. Only then can he abdicate and Augustus begin his reign.

A second courier leaves Versailles on 11 January. Du Theil has taken the articles to Vienna, and the French court wants Stanisław to abdicate at once.
The king presses for consent. The confederated estates refuse and ask for several weeks to consider the matter.

Two lords leave for Warsaw with passports from Keyserling, the Russian envoy.
The writer asks what the Turkish power and the Khan intend to do.

## The cipher

One number stands for each letter. A dash separates words.
The [key](key.tsv) gives all 30 letter signs. Undotted groups can stand for names.
This cipher differs from the one in the [French letters](../letters/README.md).

| Group | Reading | Evidence |
| --- | --- | --- |
| 125 | Stanisław | All 12 occurrences fit the king, who abdicated in January 1736. |
| 455 | August | Both uses (2) place the start of his reign after the abdication. |
| 136, 142 | Warszawa | Adjacent clear text names Warszawa twice. |
| 675 | [?Monti] | The writer calls him minister to the confederated estates. I found no text that gives Monti this office in 1736. |

Two undotted groups spell words in the letter key. Each has only one possible division.
In the passage about the Tatars, 435 splits into `4.3.5` ("ham") and 4345 into `4.3.45` ("han"). Both refer to the Khan.

The nine unread groups are 145, 156, 175, 195, 289, 505, 613, 715 and 5455.
The [number tables](../letters/numbers.md) give the evidence and alternatives for each.

<a name="how-it-was-read"></a>

## Decipherment

I matched Polish next-letter counts on this letter alone, without a key, another letter or a known phrase.
That recovered **98.2% of the letter tokens**. Reading the numbers against the Polish confirmed those values and resolved the rare signs.

| Check | Result |
| --- | --- |
| Two transcriptions | Agreement on 99.1% of 2,844 tokens. I resolved all 23 differences on the scan. |
| Later inspection | In row `p7.19` the scan gives two words, `5 - 79`, in place of the group `5.79`. |
| Polish language model | The key scores -3.52 per letter. Three shuffled controls score -4.70 to -4.86. |
| Search with that model | The resulting key agrees on 93.1% of tokens. |
| Blind reading | A reader without context recognised Polish and Latin, rejected three controls as noise and translated about 85% of the clauses. |

The model uses 19th- and 20th-century Polish. This letter includes long passages in Latin.
The search found a key that scores higher (-3.07) despite wrong values.

I changed the model once because it favoured long runs of one letter. The margin over the controls rose from 1.11 to 1.19.
A short search on half the letter collapsed to a poor key. There is no held-out result.

[Back to top](#agad-1401-polish-exiles-and-the-abdication-of-stanisław-leszczyński)

## The date

The dateline reads "D. 4. Feb:". The third digit of the year looks like a 2.
The Vienna preliminaries and the courier's departure on 11 January point to **1736**. I supply that year in brackets.

## The addressee

The catalogue suggests Branicka. The writer addresses a man and asks about Turkish plans.
The recipient remains unidentified. A flourish takes the place of a legible signature.

## Earlier work

On 7 November 2026 I checked the [CypherSolver](https://github.com/dbourdeau/cyphersolver) catalogue, target folders and issues.
Entry 1579 left this letter open. Its other three letters, 1398, 1399 and 1400, use the French cipher.

I found no earlier decipherment or clear copy in the following sources.

- The unit's card and scans, and the cards for 1397, 1402 and 1403.
- Letters [446](../reading_446.md), [1398, 1399 and 1400](../letters/README.md), which share only stray phrases with 1401.
- A keyword search of Konopczyński (1909) and one web search for the names.

The search excluded a unit-by-unit survey of the Branicka fonds, other archives with the exiles' papers of 1736 and printed correspondence from 1733 to 1736.

## Status

The [reading](reading.md) marks cipher passages in bold. **518 of 530 cipher words read (97.7%).**
The remaining 12 comprise nine unread groups, two instances of [?Monti] and `cza[s]`, where the writer used 12 for 21.
The clear passages are a working transcription.

[CypherSolver](https://github.com/dbourdeau/cyphersolver/tree/main/targets/exiles1736) lists the letter as complete at 97.7% and credits me with the key.

## Files

[Polish and Latin](reading.md) · [English translation](translation.md) · [Transcription](transcription.txt) · [Line-by-line decryption](decryption.txt) · [Letter key](key.tsv)

© 2026 Prabal Gupta. First published here on 7 November 2026. Reuse with attribution under CC BY 4.0.

[All collections](../README.md) · [Back to top](#agad-1401-polish-exiles-and-the-abdication-of-stanisław-leszczyński)
