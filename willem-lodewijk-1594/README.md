# Willem Lodewijk of Nassau to an unnamed officer, Leeuwarden, 5 April 1594

The Dutch stadholder of Friesland postpones sending reinforcements in wet weather.
His closing explains why the cipher differs from the keys filed with the letter. He has gone back to "die olde", the old one.

[Dutch](reading.md) · [English](translation.md) · [Summary](#what-the-letter-says) · [Cipher](#the-cipher-die-olde-1594) · [Corrections](#corrections-to-cipher_027_v2txt) · [Limits](#limits) · [Files](#files) · [Credit](#credit)

Koninklijk Huisarchief (KHA), The Hague, **A23-311, scan 027**, in Ernst Casimir's folder of keys.
[CypherSolver's account](https://cyphersolver.com/casimir1618.html) includes two crops from the manuscript.

## What the letter says

Willem Lodewijk welcomes news that the recipient can manage until the end of June.
Rain will delay the spring campaign. The army of the Lords States (`der heeren [Staten] kriegsvolck`) will be ready in May at the earliest.

A soldier (`deser [soldaat]`) has suggested that the officer wants reinforcements (`versterckung van [soldaat][soldaat]`).
Willem Lodewijk scarcely knows how to get the men across (`swaerlick solden weten [abvr] te brengen`).
He will take no risk this time. He asks for a better answer about how and by what means (`woe ende wes weges`).

In the clear closing he says the reply suggests the latest cipher proved too obscure. He has used the old one instead.

## The cipher ("die olde", 1594)

The nine cipher passages contain 258 signs of 27 kinds after four corrections.
A substitution alphabet accounts for 217 occurrences, word dividers for 37 and whole words for 4.

### Letter signs

| Letter | Sign | Letter | Sign | Letter | Sign |
| --- | --- | --- | --- | --- | --- |
| a | S21 | i | S09 | r | S22 |
| b | S12 | k | S15 | s | S23 |
| c | S18 | l | S05 | t | S07 |
| d | S01 | m | S29 | u/v | S10 |
| e | S02 | n | S03 | w | S20 |
| g | S19 | o | S16 | | |
| h | S13 | p | S14 | | |

In version `v2`, Bourdeau had already merged `S24` from `v1` into `S05`.
The letters `u` and `v` share `S10`. The nine passages contain no `f`, `q`, `x`, `y` or `z`.

### Word dividers

All 37 dividers (14.3%) fall at word boundaries or at the end of a passage.
None of the six shapes appears in the alphabet of key sheet 028.

| Sign | Shape | Count | Position |
| --- | --- | ---: | --- |
| S04 | `o` | 19 | Doubled as `S04 S04` at five phrase breaks |
| S11 | `8` | 7 | Word boundary |
| S08 | `:` | 3 | Word boundary |
| S17 | Heart | 3 | Always after `t` |
| S26 | `9` | 3 | Word boundary |
| S27 | Reversed `d` | 2 | Always after `n` |

### Word signs

Two word signs also occur on key sheet 028. They account for 4 tokens (1.6%).
The double circle `S28` gives *Staten* in run 3.
The barred circle `S32` gives *soldaat* in run 4 and the doubled form `S32 S32` gives the plural *soldaten* in run 5.

[Back to top](#willem-lodewijk-of-nassau-to-an-unnamed-officer-leeuwarden-5-april-1594)

## Corrections to `cipher_027_v2.txt`

Daniel Bourdeau's original transcription counted 259 signs of 29 kinds.
I checked the public crops `casimir1618_runs.jpg` (runs 1 to 3) and `casimir1618_olde.jpg` (run 9) on `cyphersolver.com`.

| Run and position | Earlier | Here | Evidence |
| --- | --- | --- | --- |
| 1, sign 7 | `S06` | `S23` | The same cursive beta (`s`) appears elsewhere. `le?ten` becomes `lesten`, eliminating the only `S06`. |
| 2, sign 13 | `S21` | `S01` | The straight stem of `d` lacks the flagged top of `a`. This gives `weders` for `weaers`. |
| 2, sign 29 | `S25` | `S17` | The heart in `dat · velt` also follows `kont` in run 1 and `wtgestelt` in run 8. This eliminates the only `S25`. |
| 3, second group | `S10 S16 S16 S16 S22 S26` | `S10 S16 S16 S22 S26` | Two `S16` signs give `voor`. The third would give `vooor`. |

The clear words before run 2 read `diewiel men dat`, previously `dicwiel mes det`.
Those after run 3 read `verdich is`, previously `verdick is`.
The `|` before `S04 S04` in run 2 marks the edge of a crop.

## Limits

Runs 4 to 8 lie outside both crops. The [transcription](transcription.txt) follows `targets/casimir1618/cipher_027_v2.txt` there.

In run 6, positions 23 to 26 (`S21 S12 S10 S22`) give `abvr` in `weten abvr te brengen`.
Two signs coincide with changes in `targets/casimir1618/recheck_027.md`.
At position 24 Bourdeau changed `S02` to `S12`. At position 25 he read the overwritten `S33` as `S10` with moderate confidence.
The original may read *aver* or *over* ("over") or *daer* ("there").

## Files

- [Key](key.tsv) lists all 27 signs, their classes, values, counts and shapes.
- [Transcription](transcription.txt) uses the labels in `signs_027.md`, with four sign corrections and two corrections to the clear text.
- [Decryption](decryption.txt) applies the key to each run.
- [Early Modern Dutch](reading.md) and [English](translation.md) include the surrounding clear text and notes.

## Credit

Koninklijk Huisarchief, The Hague, A23-311, scan 027, via Koninklijke Verzamelingen. The images remain with the archive.

Daniel Bourdeau inventoried the folder for [CypherSolver](https://github.com/dbourdeau/cyphersolver), target `targets/casimir1618`.
He supplied the transcription, sign legend and recheck notes, and spotted the two word signs shared with sheet 028.
None of the folder's keys fits scan 027. The letter key and plaintext here come from the ciphertext.

© 2026 Prabal Gupta. First published here on 11 December 2026. Reuse with attribution under CC BY 4.0.

[All collections](../README.md) · [Back to top](#willem-lodewijk-of-nassau-to-an-unnamed-officer-leeuwarden-5-april-1594)
