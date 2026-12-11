# Willem Lodewijk of Nassau to an unnamed officer, Leeuwarden, 5 April 1594

A Dutch letter partly in cipher, kept in Ernst Casimir's key folder at the Koninklijk Huisarchief in The Hague (`A23-311`, scan 027). The key and plaintext were recovered from the ciphertext alone.

- Archive: Koninklijk Huisarchief, The Hague, A23-311, scan 027 (via Koninklijke Verzamelingen). No archive image is redistributed here.
- Ledger target: `targets/casimir1618` at https://github.com/dbourdeau/cyphersolver (https://cyphersolver.com/casimir1618.html).
- Prior work: Daniel Bourdeau inventoried KHA A23-311, spotted the two word signs shared with key sheet 028, and transcribed the 9 cipher runs into `cipher_027_v2.txt` (259 signs, 29 distinct). None of the folder's keys fit scan 027, since the letter notes at the close that they went back to an older key ("die olde").

## What the letter says

Writing from Leeuwarden on 5 April 1594, Willem Lodewijk of Nassau, stadholder of Friesland, writes about the start of the spring campaign:

- The recipient can make do until the last of June, which suits Willem Lodewijk well.
- Because of the wet weather, it will not be possible to take the field very early.
- The Lords States' army (`der heeren [Staten] kriegsvolck`) is not ready before May.
- A soldier (`deser [soldaat]`) reported to Willem Lodewijk as if the recipient wanted a reinforcement of soldiers (`versterckung van [soldaat][soldaat]`).
- Willem Lodewijk says they would scarcely know how to bring those troops across (`swaerlick solden weten [abvr] te brengen`), and dare not risk it this time.
- The matter is postponed until the recipient sends a better answer on how and by what means (`woe ende wes weges`).
- In clear text at the end, Willem Lodewijk guesses from the recipient's answer that their latest cipher proved very obscure, so they used the old one ("die olde").

Read it in [Dutch](reading.md) and [English](translation.md).

## The cipher ("die olde", 1594)

After four corrections to `cipher_027_v2.txt`, the 9 runs hold 258 signs of 27 kinds: 19 letters, 6 word dividers, and 2 word signs.

The 19 monoalphabetic letter signs account for 217 tokens: `a = S21`, `b = S12`, `c = S18`, `d = S01`, `e = S02`, `g = S19`, `h = S13`, `i = S09`, `k = S15`, `l = S05` (including `v1` `S24`, already merged in `v2`), `m = S29`, `n = S03`, `o = S16`, `p = S14`, `r = S22`, `s = S23`, `t = S07`, `u/v = S10`, and `w = S20`. The letters `u` and `v` share `S10`. The letters `f`, `q`, `x`, `y`, and `z` do not appear in these runs.

Six signs work as homophonic word-boundary dividers (37 tokens, 14.3%): `S04` (`o`, 19 times, doubled as `S04 S04` five times at phrase breaks), `S11` (`8`, 7 times), `S08` (`:`, 3 times), `S17` (heart shape, 3 times, always after `t`), `S26` (`9`, 3 times), and `S27` (reversed `d`, 2 times, always after `n`). Every one of the 37 divider tokens sits at a word boundary or run end, never inside a word. None of these six signs appears in the alphabet of key sheet 028.

Two nomenclator word signs (4 tokens, 1.6%) carry over from key sheet 028: `S28` (double circle) is `Staten` in Run 3, and `S32` (barred circle) is `soldaat` in Run 4 and doubled `S32 S32` (`soldaten`) in Run 5.

[key.tsv](key.tsv) lists every sign with its class, value, count, and shape.

## Corrections to `cipher_027_v2.txt`

Two manuscript crops are posted on `cyphersolver.com` (`casimir1618_runs.jpg` for Runs 1 to 3, and `casimir1618_olde.jpg` for Run 9). Checking those crops fixes four sign readings and two clear-text typos in `targets/casimir1618/cipher_027_v2.txt`:

1. Run 3, second group (`S10 S16 S16 S16 S22 S26` -> `S10 S16 S16 S22 S26`): the scan has two `S16` (`o`) signs, not three (`vooor` -> `voor`).
2. Run 1, token 7 (`S06` -> `S23`): this is the same cursive beta (`s`) used elsewhere, removing the single-use label `S06` (`le?ten` -> `lesten`).
3. Run 2, token 13 (`S21` -> `S01`): the sign has the tall straight stem of `S01` (`d`), not the flagged top of `S21` (`a`), giving `weders` instead of `weaers`.
4. Run 2, token 29 (`S25` -> `S17`): this is the same heart-shaped word divider seen after `kont` in Run 1 and after `wtgestelt` in Run 8, removing the single-use label `S25` (`dat · velt`).

In the surrounding clear text, Run 2 opens after `diewiel men dat` (not `dicwiel mes det`), Run 3 closes before `verdich is` (not `verdick is`), and the `|` before `S04 S04` in Run 2 of `cipher_027_v2.txt` is a crop seam rather than a word space on the page.

## Limits

Runs 4 to 8 are not in the two public crops, so they stay as transcribed in `cipher_027_v2.txt`.

In Run 6, positions 23 to 26 (`S21 S12 S10 S22`) decode literally as `abvr` inside `weten abvr te brengen`. Those positions sit right on two edits flagged in `targets/casimir1618/recheck_027.md`: position 24 changed from `S02` to `S12`, and position 25 changed from the tangled, overwritten sign `S33` to `S10` with moderate confidence. On the original scan of Run 6, this word is likely `aver`/`over` ("over") or `daer` ("there").

The letters `f`, `q`, `x`, `y`, and `z` do not occur in the 9 runs, so their signs are not attested here.

## Files

- [key.tsv](key.tsv): all 27 signs (19 letters, 6 word dividers, 2 word signs) with counts and shapes.
- [transcription.txt](transcription.txt): all 9 runs in `signs_027.md` labels with the four sign fixes and two clear-text fixes applied.
- [decryption.txt](decryption.txt): mechanical application of `key.tsv` to `transcription.txt`, run by run.
- [reading.md](reading.md): Early Modern Dutch reading of all 9 runs in clear-text context.
- [translation.md](translation.md): English translation and lexical notes.

## Credit

- Koninklijk Huisarchief, The Hague, A23-311, scan 027, via Koninklijke Verzamelingen. No archive image is redistributed.
- Daniel Bourdeau (`dbourdeau/cyphersolver`, `targets/casimir1618`) for the folder inventory, sign legend (`signs_027.md`), recheck notes (`recheck_027.md`), and base transcription (`cipher_027_v2.txt`).

© 2026 Prabal Gupta. First published here, 11 December 2026. Released under CC BY 4.0: reuse it, and credit me.
