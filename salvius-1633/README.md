<a name="johan-adler-salvius-to-axel-oxenstierna-lubeck-27-june-1633"></a>

# Johan Adler Salvius to Axel Oxenstierna, Lübeck, 27 June 1633

A Latin postscript reports a proposal for a complete break with Sweden.
Contemporary notes in two related letters supply the key to all 15 alphabetic cipher passages in this one.

[Read the passages](reading.md) · [Findings](#reading-the-15-cipher-passages) · [Dates](#dates-and-attribution) · [Limits](#limits) · [Files](#files) · [Credit](#credit)

Riksarkivet, Stockholm, **Oxenstiernska samlingen E 708**, DECODE [R4339](https://de-crypt.org/decrypt-web/RecordsView/4339) (`Oxenstiernska_samlingen_E_708-2`).
The four pages carry no interlinear decipherment. The dateline reads "Datum Lubeck den 27. Junij Stil. vet. Ao 1633" (Old Style).
The signature is `JAS`.

<a name="summary-of-result"></a>

## Reading the 15 cipher passages

The [Swedish and Latin passages](reading.md) discuss delay, a counterweight to Sweden and the death of Gustavus Adolphus.
The 15 groups yield *liws*, *obscure*, *ambigue*, *videntur*, *dilation*, *balance*, *condolera*, *denigrera*, *ambiguum*, *Lebzelters*, *incuriosus*, *prevenire*, *gener*, *aurem* and *separationem*.

### How the key transfers

I took values from interlinear glosses on [R4338](https://de-crypt.org/decrypt-web/RecordsView/4338) (8/18 June 1633) and [R4340](https://de-crypt.org/decrypt-web/RecordsView/4340) (15 August 1633).
Several numbers stand for the same letter. The alphabet lies between 12 and 82, and the 16 numbers from 84 to 99 are nulls.
The [key](key.tsv) also lists 13 codes for names, words and grammatical forms.

In the held-out letter R4339, the glosses alone cover **93 of 137 two-digit tokens (67.9%)**.
The table assigns 32 more by their position in a block and 12 by the null range.
For example, `29.51.59.16.93` gives *liws* ("light"). The last number contributes no letter.

The [Latin test](check.md) used a fixed ±2 rule to extend values to neighbouring codes.
The result scored 5.57 standard deviations above 1,000 shuffled keys. The full 1633 key scored 5.95 above the mean.

## Dates and attribution

Brice Dudout identified Salvius as the likely writer from the Riksarkivet volume listing on 14 November 2026.
At that point [CypherSolver](https://github.com/dbourdeau/cyphersolver), catalogue 207, target `targets/oxenstierna1633`, listed no transcription, key or reading.

DECODE groups all four records under 1646. CypherSolver grouped them under June 1633.
The dates on the letters distinguish the June and August correspondence from [R4341](https://de-crypt.org/decrypt-web/RecordsView/4341).
That letter, also signed `JAS`, dates from Stockholm, 1/11 February 1635, and uses a separate nomenclator.

## Limits

About 18 rarer codes in R4339 have no gloss in R4338 or R4340.
They include `828`, `2523`, `2066 1/2`, `2320`, `2888` and `3841`.
Two numbers after *aurem*, `20.18`, also remain open. Brackets mark these gaps.

## Files

- [Key](key.tsv) gives the alphabet, nulls and other codes with the evidence for each.
- [Transcription](transcription_r4339.txt) gives my reading of all 15 two-digit runs.
- [Reading](reading.md) pairs each sequence with its Swedish or Latin context and explains the main passages in English.
- [Checks](check.md) compare both keys with 1,000 permutations under a classical Latin 4-gram model.

## Credit

Riksarkivet, Stockholm, Oxenstiernska samlingen E 708. **[DECODE](https://de-crypt.org/decrypt-web/RecordsView/)** (DECRYPT), [R4338](https://de-crypt.org/decrypt-web/RecordsView/4338), [R4339](https://de-crypt.org/decrypt-web/RecordsView/4339), [R4340](https://de-crypt.org/decrypt-web/RecordsView/4340), [R4341](https://de-crypt.org/decrypt-web/RecordsView/4341).
The images remain with DECODE. Brice Dudout proposed the attribution in [CypherSolver contribution 569](https://github.com/dbourdeau/cyphersolver/pull/569).

DECODE records use the address `https://de-crypt.org/decrypt-web/RecordsView/<n>`, where `<n>` is the record number.

Mihály Héder and Beáta Megyesi, ["The DECODE Database of Historical Ciphers and Keys: Version 2"](https://doi.org/10.3384/ecp188397), HistoCrypt 2022.

[All collections](../README.md) · [Back to top](#johan-adler-salvius-to-axel-oxenstierna-lübeck-27-june-1633)
