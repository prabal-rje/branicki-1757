# Charles V to Ferrante Gonzaga, Monzón, 11 August 1542

Charles V orders his viceroy of Sicily to pay two commanders for their galleys.
He can offer no money from his other kingdoms.

[Spanish](reading.md) · [English](translation.md) · [Summary](#what-it-says) · [Outside check](#outside-check) · [The cipher](#the-cipher) · [Method](#how-it-was-solved) · [Six words](#open-questions) · [Context](#historical-context) · [Files](#files)

Biblioteca Estense Universitaria, Modena, Autografoteca Campori, **Lettera K, Karl V, sfasc. IV, cc. 109-110**.
[Manuscript images](https://lodovico.medialibrary.it/media/schedadl.aspx?id=c710a32c-42a7-4159-8abc-472aed58f7c9).

The back names Ferrante Gonzaga, Prince of Molfetta, and marks this copy as a duplicate.
Charles signs "Yo el Rey". Idiáquez countersigns.

## What it says

Sicily cannot support its infantry, its galleys and the fort of La Goleta without help.
Charles says his other kingdoms face shortages at least as severe. The Turkish fleet makes supplies for La Goleta a priority.

Spies report that the French are concentrating on the frontier of Perpignan and threatening Navarre.
Charles repeats his order to pay the Count of Anguillara. Viscount Cicala must also receive the pay for his galleys.
Someone has approached him about another contract.

## Outside check

Carlo Capasso used Gonzaga's registers at Parma in "Il governo di Don Ferrante Gonzaga in Sicilia dal 1535 al 1543",
[*Archivio Storico Siciliano*, n.s. 31 (1906)](https://archive.org/details/nsarchiviostoric31soci).

| The cipher says | Capasso says |
| --- | --- |
| Pay "el sueldo del Conde de la Anguillara", "os lo tornamos a encargar" | Pp. 387, 409: the Emperor presses Gonzaga to pay the Count, Virginio Orsini, whose galleys burden the Sicilian treasury. |
| Pay Cicala, who "es solicitado" for another contract | P. 387: in June, Captain Cicala threatens to leave imperial service unless he gets 8,000 ducats. |
| "El mayor esfuerço de los franceses viene a la frontera de Perpiñán" | P. 408: the main French effort is for now toward Spain. |
| Sicily cannot pay without outside help | P. 409: the treasury is exhausted. |

On pp. 409 to 410 Capasso writes that "proprio in questo momento" the Count joined the French with his galleys.
Gonzaga sent Cicala after him on 24 August. He feared blame for failing to pay the Count as ordered.

The Emperor appears to have repeated the order just days before news of the defection reached Sicily.
The exact date of the Count's departure remains unknown. Capasso cites other letters. I found no citation of this one.

[Back to top](#charles-v-to-ferrante-gonzaga-monzón-11-august-1542)

## The cipher

A small digit above a consonant sign adds a vowel.
The digits 1 to 5 and 6 to 9 followed by 0 both run through `a, e, i, o, u`.
For example, `x` with a 2 gives `de`. Without a digit, `x` gives `n`.

The [transcription](transcription.txt) labels shapes. The [key](key.tsv) gives each label's value and frequency.
The [decryption](decryption.txt) applies the key without manual edits.

| With a digit | Consonant |
| --- | --- |
| x | d |
| z | r |
| d | p |
| n | m |
| a | t |
| w | tr |
| q | n |
| t | l |
| g | c with 7, 8, 9 or 0, h with 6 |
| b | s |
| S, I, F | b |
| P | f |
| Q | pr |
| c | g with digits 1 to 5, qu with digits 6 to 0 |

| With no digit | Letter |
| --- | --- |
| h | e |
| v | o |
| y | a |
| t | y |
| n | u |
| D | i |
| x, z | n |
| f, T | s |
| o, r, Q | r |
| c | l, or d at the end of a syllable |
| C | c |
| E | p |
| M | m |
| G, F | f |
| s | a doubled or palatal consonant: ss, ll, rr or ñ |
| X, g | nulls |

### Two values inferred from context

- In all four occurrences of `g` with 6 the scan clearly shows 6. Each word needs "haver". Reading the pair as "ha" fits all four, and no cipher word needs "ca".
- A bare `c` gives `d` at the end of a syllable in "seguridad", "necesidad" and "podrá". Elsewhere it gives `l`.

### Less common signs

| Label | Shape | Label | Shape |
| --- | --- | --- | --- |
| D | Delta | S | Sigma |
| P | Hooked stem | Q | Looped angle |
| I | Short stroke | C | Arch |
| E | Slant with a dot | G | Triangle |
| X | Crossed loop | | |

## How it was solved

The count matching used for the Branicki letters failed on this combination of signs and digits.
I inferred the pattern from sign frequencies in this letter alone, then fitted a key with a Spanish language model.
The search used no key sheet, other letter or known phrase.

Two transcriptions agreed on 94.4% of signs. I checked each difference on the scan.
A full-size inspection on 7 November 2026 recovered two signs at line endings that both transcriptions missed. The total is 707 signs.

| Check | Result |
| --- | --- |
| Spanish model on the first transcription | -2.21 per letter with the key, -3.33 with shuffled signs |
| Six random starts on the first transcription | All six reached the same key. |
| Held-out test on the first transcription | A key fitted on the first half agrees with the full key on 89.7% of tokens in the second half. Each half has about 350 tokens. |
| Blind reading | A reader without context recognised Spanish and rejected two shuffled controls as noise. |

[Back to top](#charles-v-to-ferrante-gonzaga-monzón-11-august-1542)

<a name="what-stays-open"></a>

## Open questions

**240 of 246 cipher words read (97.6%).** The [notes on individual signs](doubtful_places.md) compare the key, scans and alternatives.
The two recovered signs resolve "que es solicitado" and "que sucediesse".

Six words still appear to contain an omission or a copying error.

| Literal result | Reading | Reason |
| --- | --- | --- |
| rrandes | [g]randes | The alphabet has no bare g. |
| dela=i | de [?allí] | Three possible readings score almost equally. |
| ten | t[a]n | The scan clearly shows 2. |
| elpedientes | e[x]pedientes | The sign gives l. |
| screbil | nos [?screbir] | The last sign gives l. |
| amenaban | amena[ça]van | A syllable appears to be missing. |

Capasso supports "Anguillara" for "lannuilara", so I count it as read.
I found no printed copy of this letter. A clear chancery draft may survive in the Spanish archives, which I have not checked.

[CypherSolver](https://github.com/dbourdeau/cyphersolver) catalogue 1560 originally listed the letter as unread.
Its [Gonzaga entry](https://github.com/dbourdeau/cyphersolver/tree/main/targets/gonzaga1542) now records a complete solution at 97.6% and credits me with the key.
The undated letter at cc. 131-132 belongs to the same catalogue entry and falls outside this reading.

<a name="context-from-memory-and-not-checked-here"></a>

## Historical context

These background details have no independent check here.
France declared war on Charles V in July 1542. That autumn a French army under the Dauphin besieged Perpignan without taking it.
La Goleta was the Spanish fort at Tunis. Alonso de Idiáquez was a secretary of Charles V.

## Files

[Spanish](reading.md) · [English](translation.md) · [Transcription](transcription.txt) · [Key](key.tsv) · [Decryption](decryption.txt) · [Doubtful readings](doubtful_places.md)

The Biblioteca Estense retains the page images under CC BY-NC-SA. They do not appear here.

© 2026 Prabal Gupta. First published here on 7 November 2026. Reuse with attribution under CC BY 4.0.

[All collections](../README.md) · [Back to top](#charles-v-to-ferrante-gonzaga-monzón-11-august-1542)
