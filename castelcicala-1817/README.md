# Prince Castelcicala, Cifra Circolare (February and June to July 1817)

Two previously undated and unread dispatches in the Archivio di Stato di Napoli, Ministero degli affari esteri, busta 2337: DECODE records [R9586](https://de-crypt.org/decrypt-web/RecordsView/9586) (3 pages, signed "Castelcicala") and [R9588](https://de-crypt.org/decrypt-web/RecordsView/9588) (2 pages, signed "Il Principe di Castelcicala").

- **State:** from key. Both letters are read directly from the surviving British Library key sheet, Add MS 32297, ff. 76-77 (DECODE [R3586](https://de-crypt.org/decrypt-web/RecordsView/3586), headed "Cifra Circolare. 1814. 1820.").
- **Companion index:** British Library Add MS 32297, ff. 80-81 (DECODE [R3588](https://de-crypt.org/decrypt-web/RecordsView/3588), headed "Cifra Circolare. - Castelcicala 1814. 1820.") preserves the British Deciphering Branch's occurrence index for this same cipher.
- **Correspondents and dates recovered:** Prince Fabrizio Ruffo di Castelcicala, Neapolitan ambassador in Paris, writing to the Neapolitan ambassador in Madrid in mid-February 1817 (`R9586`, between 4 and 28 February 1817) and June to July 1817 (`R9588`).
- **Separate from the main Castelcicala series:** the other Castelcicala dispatches in ASNa Esteri 2337 (`R9553` to `R9585`, `R9587`, and `R9589`) use a different codebook ("Cifra della Segreteria di Stato", 1816 to 1823). They do not match `R3586` and remain unread in [STATUS.md](../STATUS.md).

## Coverage

I transcribed every code present on `R3586` into [key-cifra-circolare-r3586.tsv](key-cifra-circolare-r3586.tsv). Blank slots on the key sheet stay unmarked, and no missing value is guessed. Across both letters, `R3586` agrees with all `34` of `34` (`100.0%`) contemporary pencil glosses recorded on the leaves.

| Record | Recovered date | Tokens decoded verbatim | Distinct codes in R3586 | Absent codes (tokens) | Page |
| --- | --- | ---: | ---: | ---: | --- |
| `R9586` | Mid-February 1817 | 528 of 537 (98.3%) | 233 of 240 | 7 (9) | [r9586.md](r9586.md) |
| `R9588` | June to July 1817 | 416 of 432 (96.3%) | 205 of 220 | 15 (16) | [r9588.md](r9588.md) |
| **All** | | **944 of 969 (97.4%)** | **322 of 344** | **22 (25)** | |

## What the letters say

Both dispatches concern the post-Napoleonic commercial treaties of the Kingdom of the Two Sicilies, following the Anglo-Neapolitan commercial convention that Castelcicala and Lord Castlereagh signed in September 1816 (26 September 1816).

- **[R9586](r9586.md) (mid-February 1817):** Castelcicala reminds his colleague in Madrid that he sent the Anglo-Neapolitan convention and two additional articles on 4 February. He adds that he will sign a parallel convention with France within days (signed 28 February 1817 in Paris). He asks Madrid to obtain the same official note reserving the King's right to expel undesirable foreign subjects. He points out that King Charles III made no reservation over Spanish privileges when ceding Naples in 1759. He advises accepting minor verbal changes that leave the substance intact, and sets out the King's main concession: a 10% tariff reduction on Spanish imported goods.

- **[R9588](r9588.md) (June to July 1817):** Castelcicala reports that the Spanish Chargé d'Affaires in London wrote to the Neapolitan Chargé d'Affaires there (Romano). The note asked whether the new Anglo-Neapolitan commercial treaty followed the old Anglo-Spanish treaty of 1667. Romano replied verbally that Castelcicala and Castlereagh signed the treaty in September of the previous year, and that newspapers printed it in May. Surprised and uneasy, Castelcicala asks Madrid for the current status of the Spanish-Neapolitan convention. The Marchese di Circello had recently described that convention as nearing completion.

## Files

- [key-cifra-circolare-r3586.tsv](key-cifra-circolare-r3586.tsv): my visual transcription of all 322 matching code entries from British Library Add MS 32297, ff. 76-77 (DECODE `R3586`).
- [r9586.md](r9586.md): editorial Italian reading, English translation, absent code list, and exact line-by-line verbatim decode of `R9586`.
- [r9588.md](r9588.md): editorial Italian reading, English translation, absent code list, and exact line-by-line verbatim decode of `R9588`.

## Provenance and limits

- `key-cifra-circolare-r3586.tsv` is my own visual transcription of the British Library key sheet `R3586`. Blank slots on the key sheet are left open.
- The numeric cipher group streams of `R9586` and `R9588` come from the public cipher ledger's single-pass transcription from DECODE images. That transcription is cited here, not copied, so this folder holds no `transcription/` directory.
- The source group stream came from a single-pass transcription of reduced copies, and the top four lines of `R9588` page 2 are blurred on the photograph. A few decoded tokens therefore reflect probable digit slips in the group stream rather than errors in `R3586`. Examples include `535 Messina` where `585 nostra` fits before "corte", `253` for `523 Marchese` before "di Circello", and `257 corrier,e,i` where `857 ta` completes "difficolta". The verbatim decode blocks keep every such slot untouched. The editorial readings note each one.
- No DECODE image and no British Library image is in this repository.

## Credit

- **DECODE**, the database of historical ciphers of the DECRYPT project: records `R9586`, `R9588`, `R3586`, and `R3588` (`https://de-crypt.org/decrypt-web/RecordsView/<n>`). Reference: Mihály Héder and Beáta Megyesi, "The DECODE Database of Historical Ciphers and Keys: Version 2", HistoCrypt 2022, https://doi.org/10.3384/ecp188397.
- **Archives:** Archivio di Stato di Napoli, Ministero degli affari esteri, busta 2337 (`R9586` and `R9588`); British Library, Add MS 32297, ff. 76-77 (`R3586`) and ff. 80-81 (`R3588`).
- **Prior work credited:** the public cipher ledger separated `R9586` and `R9588` from the Segreteria di Stato series, transcribed their numeric cipher groups and faint pencil glosses, and listed both letters as unread before this key match.
