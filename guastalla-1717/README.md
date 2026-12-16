# Guastalla, 24 September 1717. The duke refuses a "lettera reversale"

Antonio Ferdinando Gonzaga, Duke of Guastalla, will accept a grant of land from the imperial court only on his family's old terms.
The land brings in too little to justify surrendering his rights.

[Italian](reading.md) · [English](translation.md) · [Summary](#what-it-says) · [The cipher](#the-cipher) · [Checks](#decipherment) · [Date](#the-date) · [Names](#the-names) · [Earlier work](#earlier-work) · [Status](#status) · [Files](#files)

Biblioteca Estense Universitaria, Modena, Autografoteca Campori, **Lettera A, "Antonio Ferdinando, duca di Guastalla", cc. 15-16**.
[Manuscript images](https://lodovico.medialibrary.it/media/schedadl.aspx?id=848189d6-1008-497b-bcde-0e3a3ad9757f).

## What it says

An unnamed correspondent writes on the 15th with news from the imperial court.
Trautson has returned from his estates. The writer expects Starhemberg and Trautson the following week.

The duke wants a clear answer. Has the court dropped its demand for a *lettera reversale*?
He says signing it would have the same effect as the eleventh article of the declaration, or worse.
It would amount to a tacit surrender of his rights.

He will accept the grant on the terms of the old investitures to his forebears, without prejudice to himself or his heirs.
In the clear closing he wishes the correspondent's son, "il Signor Contino", a return to health.

## The cipher

Most letters have two-digit numbers in alphabetical order from `a = 30` to `z = 67`.
The exception is `b = 25`. A single final digit can encode a word's last vowel.

| Final digit | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- |
| Vowel | a | e | i | o | u |

Context gives three probable whole words, `2 = che`, `18 = non` and `1 = e`.
About ten other numbers probably stand for names or titles. The [key](key.tsv) lists every number.

<a name="how-it-was-read"></a>

## Decipherment

I matched Italian letter counts and fitted the key from this ciphertext alone, without another letter, a known phrase or a key sheet.

One transcription reversed the writer's 3 and 7 on two pages. After correcting that reversal, two transcriptions agreed on 92.0% of 3,064 digits.
I checked each difference on the scan. In 22 places context decided between the two shapes.

Where the first digit of a pair could be either 3 or 7, I wrote 3 when the two transcriptions differed.
The key gives each `3x` pair and its `7x` counterpart the same letter. This convention leaves the plaintext unchanged.

| Check | Result |
| --- | --- |
| Italian model | -2.04 nats per letter. The same fit on three shuffled copies gave -3.69 to -3.75. |
| Held-out half | A key fitted to the first half agreed with the full key on 98.3% of the second half. |
| Blind reading | A reader without context reported "Italian, virtually certain", rejected two shuffled controls as noise and translated about 85% with the same sense. |

[Back to top](#guastalla-24-september-1717-the-duke-refuses-a-lettera-reversale)

## The date

The dateline reads "Guastalla 24 7bre 1717". The abbreviation "7bre" means **September**.
The catalogue gives 24 July 1717.

Ireneo Affò's history of Guastalla (vol. IV, 1785) describes negotiations that led to an imperial draft in January 1718.
That sequence fits the September date.

## The names

The cipher gives "Trauston" and "Starhemberg". They fit Prince Trautson and a Count Starhemberg, ministers at the imperial court in 1717.
I have not checked this in print.

The paired codes 92 93 before "per cui" may refer to the Emperor.

## Earlier work

[CypherSolver](https://github.com/dbourdeau/cyphersolver) catalogue 1569 originally listed this letter as open alongside Campori letters of 1612 and 1725.
This reading covers only Guastalla. I checked the catalogue, target folders and issues on 7 November 2026.

I found no earlier reading, draft, clear copy or key in the following sources.

- The letter's four pages and the 13 other items in the folder.
- Campori records from Guastalla for 1716 to 1718, and records marked "cifrata" for 1710 to 1725.
- Searches by name and Affò, vol. IV. Affò recounts the events without quoting or deciphering this letter.

The recipient's papers remain unexamined. A draft or clear copy may survive among the Gonzaga papers in Parma or Mantua, or in the imperial archives in Vienna.

## Status

[CypherSolver](https://dbourdeau.github.io/cyphersolver/guastalla1717.html) lists a partial reading with the "key recovered from ciphertext-only".
Its maintainer reapplied the key without the scans and reproduced 95.2% of 1,668 letters.

His [word-list test in issue 329](https://github.com/dbourdeau/cyphersolver/issues/329) gives weak support.
The recovered key places 35.2% of letters in listed words. The best of 300 shuffled keys places 34.5%.
The reading marks the unresolved groups and doubtful passages.

## Files

[Italian](reading.md) · [English](translation.md) · [Transcription](transcription.txt) · [Line-by-line decryption](decryption.txt) · [Key](key.tsv)

© 2026 Prabal Gupta. First published here on 7 November 2026. Reuse with attribution under CC BY 4.0.

[All collections](../README.md) · [Back to top](#guastalla-24-september-1717-the-duke-refuses-a-lettera-reversale)
