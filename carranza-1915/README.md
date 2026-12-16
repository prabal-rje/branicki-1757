<a name="carranzas-cipher-telegrams-may-and-june-1915"></a>

# Venustiano Carranza's cipher telegrams, May and June 1915

Ten telegrams from Carranza's headquarters in Veracruz record the cost of the war against Villa.
The orders to generals and purchasing agents concern ammunition, rifles, pay and transport.

[Spanish](reading.md) · [English](translation.md) · [Telegram index](#the-ten-telegrams) · [The keys](#the-keys) · [Checks](#decipherment) · [Earlier work](#earlier-work) · [Uncertainties](#open-questions) · [Files](#files)

CEHM-Carso, Mexico City, **Fondo CDLXXX**. [Example catalogue record](https://www.cehm.org.mx/Buscador/FichaBasica/38647?Tipo=A).

<a name="what-they-say"></a>

## The ten telegrams

Select an item number for the Spanish text or a recipient for the English translation.

| Item | Date in 1915 | Recipient | Message |
| --- | --- | --- | --- |
| [1.17.1](reading.md#1171-to-ildefonso-vásquez-nuevo-laredo-veracruz-17-may-1915) | 17 May | [Vásquez](translation.md#1171-vásquez), Nuevo Laredo | The customs administrator will receive ten thousand dollars for General Dávila. The message reports two consignments leaving New York that day, 200,000 7 mm cartridges and 200,000 .30-30. |
| [1.22.1](reading.md#1221-to-general-vicente-dávila-nuevo-laredo-veracruz-17-may-1915) | 17 May | [Dávila](translation.md#1221-dávila), Nuevo Laredo | Headquarters confirms the money and supplies and asks Dávila to handle future requests. |
| [1.23.1](reading.md#1231-to-general-alfredo-ricaut-nuevo-laredo-veracruz-17-may-1915) | 17 May | [Ricaut](translation.md#1231-ricaut), Nuevo Laredo | Ricaut must ask Dávila how much he needs each month for pay, provisions and equipment. |
| [1.24.1](reading.md#1241-to-general-álvaro-obregón-estación-trinidad-faros-veracruz-17-may-1915) | 17 May | [Obregón](translation.md#1241-obregón), Estación Trinidad | The line to Apam is being reinforced. New ammunition will take four or five days, so the convoy at Apam must proceed. |
| [1.29.1](reading.md#1291-to-lic-eliseo-arredondo-mexican-embassy-washington-veracruz-17-may-1915) | 17 May | [Arredondo](translation.md#1291-arredondo-may), Washington | The consul in Havana, Manuel Méndez, is to receive 425 dollars. |
| [1.32.1](reading.md#1321-to-r-p-denegri-constitutionalist-consul-san-francisco-veracruz-18-may-1915) | 18 May | [Denegri](translation.md#1321-denegri), San Francisco | General Nájera will take supplies and funds to the Arrieta generals. |
| [1.33.1](reading.md#1331-to-lt-col-aarón-sáenz-care-of-general-obregón-veracruz-18-may-1915) | 18 May | [Sáenz](translation.md#1331-sáenz), care of Obregón | The First Chief's private secretary reports that Sáenz's brothers have arrived. |
| [1.39.1](reading.md#1391-to-lic-eliseo-arredondo-washington-faros-9-june-1915) | 9 June | [Arredondo](translation.md#1391-arredondo-june), Washington | Will the American government allow repairs to the steamer "Progreso" in New York? |
| [1.40.1](reading.md#1401-to-francisco-s-elías-3016-equitable-bldg-broadway-new-york-heroica-veracruz-9-june-1915-muy-urgente) | 9 June | [Elías](translation.md#1401-elías), New York | The urgent message requests 915 Lee rifles and their ammunition for the next day's steamer. |
| [1.42.1](reading.md#1421-to-general-pablo-gonzález-apizaco-faros-9-june-1915) | 9 June | [Pablo González](translation.md#1421-gonzález), Apizaco | A general who left that afternoon carries a million pesos in small bills. |

## The keys

**Six number telegrams.** Each number represents a letter. Four blocks of 26 numbers each run through the alphabet from a different starting letter.

| Telegrams | 1-26 starts at | 27-52 starts at | 53-78 starts at | 79-104 starts at |
| --- | --- | --- | --- | --- |
| 1.17.1, 1.22.1, 1.23.1 | Y | U | A | Q |
| 1.24.1, 1.33.1 | Q | G | Q | K |
| 1.42.1 | W | G | E | M |

**Four letter telegrams.** A complete table swaps 13 pairs of letters.
The clear words *lunes* and *miércoles* match the actual weekdays of 17 May and 9 June 1915.
I infer that the weekday identifies the day's table. The [key](key.tsv) gives the pairs, including the partial set for 1.32.1.

<a name="how-it-was-read"></a>

## Decipherment

I recovered the keys from ciphertext without a key sheet or a decipherment of a related telegram.
Matching Spanish next-letter counts yielded enough fragments to infer the blocks of the number keys.
For the letter telegrams I fitted a one-to-one substitution to Spanish and read the resulting text.

| Check | Result |
| --- | --- |
| Initial count matching | Across six runs on the largest set (758 tokens), 65% to 77% of tokens matched the final reading. For the 199-token Obregón set the figure was 35%. |
| Transcription | Two readings agreed on 99.2% of 1,292 tokens. The typed numbers are clear. I checked sample pages against the scans. Some differences remain unchecked. |
| Four random starts | The search scored -2.61 per letter for Nuevo Laredo and -2.26 for Obregón. Shuffled numbers scored -5.7 to -5.9. |
| Held-out telegrams | The key from 1.17.1 alone reads 1.22.1 and 1.23.1. The key from 1.24.1 alone reads 1.33.1. |
| Blind reading | A reader without context identified four Spanish passages, gave the same sense and rejected two shuffled strings as noise. |
| Literal decryption | 1,013 of 1,050 number tokens (96.5%) yield the letter in the reading. Most differences involve typing slips and overstruck digits. The [decryption](decryption.txt) keeps the original results. |

[Back to top](#venustiano-carranzas-cipher-telegrams-may-and-june-1915)

## Earlier work

On 7 November 2026 [CypherSolver](https://github.com/dbourdeau/cyphersolver) catalogue 1464 listed the telegrams as open.
Its notes cite published Constitutionalist keys in Ángel and Morales-Luna (2008) and Narváez (2025), and key sheets in CEHM Fondo XXI.

I checked the catalogue, target folders and issues, both sides of all ten sheets and their CEHM cards.
I also searched part of the CEHM catalogue by name and shelf term. No clear copy or decipherment emerged.

Narváez, "Some Cryptographic Cases of the Constitutionalist Movement, 1914-1915", *Historia Mexicana* 75/2 (2025), prints other Constitutionalist tables.
I checked the full article and figures. They contain neither these tables nor readings of the ten telegrams.

The key family may already be in print. The following sources remain unchecked.

- Narváez, *Criptografía diplomática, política y militar en México (1813-1926)* (2019).
- Obregón, *Ocho mil kilómetros en campaña* (1917).
- The rest of CEHM Fondo XXI, the recipients' papers and Mexican state archives without online images.

<a name="what-stays-open"></a>

## Open questions

- **1.32.1.** The Denegri reading rests on 21 letters. One sign looks like ñ where the word needs t.
- **1.42.1.** "Cosío Rovelo" is a proposed reading of the general's name.
- **1.22.1.** A short passage at the end of page 1 remains unclear.

[CypherSolver](https://dbourdeau.github.io/cyphersolver/carranza1915.html) reapplied the key without the scans and confirmed Spanish in the number telegrams ([issue 321](https://github.com/dbourdeau/cyphersolver/issues/321)).
It lists "key recovered from ciphertext-only". A printed copy of the same tables would change its classification to "read with a key from print".

## Files

[Spanish](reading.md) · [English](translation.md) · [Telegram forms as typed](transcription.txt) · [Letter-by-letter decryption](decryption.txt) · [Keys](key.tsv)

© 2026 Prabal Gupta. First published here on 7 November 2026. Reuse with attribution under CC BY 4.0.

[All collections](../README.md) · [Back to top](#venustiano-carranzas-cipher-telegrams-may-and-june-1915)
