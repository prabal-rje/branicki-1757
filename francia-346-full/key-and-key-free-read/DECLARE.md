<a name="the-declaration-before-any-result"></a>

# Francia 346. Test plan for the later digit records

I specified these tests at 16:12 (UTC−3) on 12 November 2026, before counting any new page.
They apply a key inferred from ciphertext to a further set of transcriptions.

[Key and model](#fixed-key-and-model) · [Application](#applying-the-model) · [Measures](#measures-for-historical-ciphertext) · [Shared key](#do-the-records-share-a-key) · [Transcriptions](#comparing-transcriptions-of-r5626-to-r5651) · [Shape labels](#pages-with-shape-labels) · [Prior knowledge](#prior-knowledge) · [Computing limits](#computing-limits) · [Credit](#credit)

This public edition of 13 November 2026 preserves the original rules and numbers.
"Real" refers to historical ciphertext. A "twin" is an artificial text with a known key.
At the time of this declaration I had not compared these new readings with the published key.
See [prior knowledge](#prior-knowledge) for results I already knew.

<a name="1-what-is-frozen"></a>

## Fixed key and model

| Item | Specification |
| --- | --- |
| [Key](../../francia-346-leaves/key.tsv) | Use the displayed value for each of 80 pairs in the 13-record group `one2`. Of these, 69 show a letter and 11 show `?`. |
| Boundaries (`H6`) | A single `6`, a single `2`, one of 80 pairs or an escape |
| Model of cipher elements | 30 expectation-maximization (EM) steps on every segment of `one2` |
| Values | A lone `6` separates words. A lone `2` is a null. An escape leaves a gap. |
| Agreement | Display a letter for a code with at least three tokens if at least 90% of random starts within 100 nats of the best score agree. |
| Input | Mask doubtful digits and gaps. End a segment at clear text or a page break. |
| Page test | The share of `6` is at most 0.10. With 20 or more runs, P5 must also be at most 0.30. |
| Rule 1 | Mask a run of eight or fewer digits at a break for clear text. |
| Rule 2 | Mask a row with at least three interior escapes if they account for at least 10% of its tokens. |

I rebuilt the model once before 16:12 from the original `one2` input.
Viterbi decoding reproduced every saved segment in all 13 records.
The test keeps the displayed values. It runs no new random starts or EM steps on the key.

<a name="2-how-i-apply-them-to-the-new-pages"></a>

## Applying the model

At 16:12 the input reader accepted all 113 files. Of these, 35 pages contain cipher rows.
The input consists of unverified machine transcriptions. This test uses no images.

1. Apply Viterbi decoding with the fixed model. Run no EM steps on the new text.
2. Apply rules 1 and 2 as in the earlier study, mask the affected spans and decode again.
3. Test each of the 35 pages. Read all of them, flag the failures in [the report](READ-digit.md) and exclude those pages from the shared-key test.
4. Keep the key, model for code boundaries, roles and rules fixed. In particular, read `07` as *l*.

A lone `6` prints a space. A lone `2` prints nothing.
`·` marks an escape, mask or hidden code. `|` marks clear text and `/` a page end.

<a name="3-the-measures-of-the-read-real"></a>

## Measures for historical ciphertext

Report each measure by record and for the full set.

- **Pair tokens** count two-digit elements under the fixed model.
- **Coverage** divides pairs that display a letter by all pair tokens.
- **Unshown output** has three counts. An escape is an unpaired digit other than `6` or `2`.
  A hidden token belongs to one of the 11 hidden pair types. Masks cover doubts, unread positions and gap notes.
- **Pairs outside the key** must total zero because the key covers all 80 possible pairs.

The model has no three-digit codes. **P5** measures how often a run between consecutive sixes has odd length.
Only runs without a two qualify. An odd run may contain a triple, a lone digit or a misread digit.
P5 cannot distinguish them.

Report the number of runs, odd runs and P5 alongside the earlier values, 0.258 on 260 runs in the new leaves and 0.130 in the pilot.

**The 0.80 rule.** Compute coverage separately for each record and jointly for records that fit.
Below 0.80 pooled coverage, estimate the cost of a new fit. A new fit requires a separate decision.

[Back to top](#francia-346-test-plan-for-the-later-digit-records)

<a name="4-the-one-key-check-real-code-counts-key-free"></a>

## Do the records share a key?

The digit group contains 23 records. R5625 has no cipher rows, leaving 22.
Count pairs, lone sixes and lone twos on qualifying pages after masking. Exclude escapes.
Apply the same model to the pilot records R74 to R78 in `one2`.

| Test | Reference | Procedure |
| --- | --- | --- |
| A | Pooled pilot | Score bits per token under the pilot unigram model with 0.5 added to each count. Permute the record and pilot tokens 999 times, seed 2026111451. |
| B | Other 21 new records | Leave out each record in turn and run 999 permutations. |

### Artificial controls

Make six single-key twins with the same generator and seeds as the earlier study.
Use Italian with seeds 2026111181, 2026111182 and 2026111183.
Use seed 2026111181 for each of Latin, French and Spanish.

Match the lengths, masks and breaks of the 13 records in `one2` followed by the 22 new records.
Take the frequencies of lone sixes and lone twos from `one2`.

One detail changes from the earlier study, which fitted the model to each entire twin.
Fit each twin's model only on the part corresponding to `one2` and apply it to all records.
This matches the treatment of the historical text.

### Decisions and power

Compare the excess score for each record with the largest excess for the same position across the six twins.

| Result | Rule |
| --- | --- |
| Differs | *p* below 0.05 and excess above the largest twin excess |
| Not decided | *p* below 0.05 only |
| Fits | All other cases |

To estimate sensitivity, change a quarter of each record's code types in each of 100 draws.
Run 199 permutations per draw. Report the fraction with test A *p* below 0.05.
Flag low power on small records.

Repeat the check on the earlier split of R5626 to R5651 for comparison.
The new text supplies the main result.

<a name="5-the-comparison-with-the-earlier-key-free-works-read-records-r5626-to-r5651"></a>

## Comparing transcriptions of R5626 to R5651

Use the same model and `one2` key for the earlier selection and the new one.
For each record, report pair counts, coverage and the share of matching letters after alignment.
Check whether each previously identified name, place and date remains legible.

Mark the six appendix records that previously used the `all` key.
They are R5642, R5645, R5646, R5649, R5650 and R5651. Here they use `one2`.

[Back to top](#francia-346-test-plan-for-the-later-digit-records)

<a name="6-the-shape-label-pages-structure-only-real"></a>

## Pages with shape labels

Test structure only. A label applies to a single page.
Count types and repetitions within each page, without fitting a key.

<a name="61-the-measures"></a>

### Measures

Report tokens, doubtful tokens, label types and their counts, and the five most frequent labels with their shares.
Give figures by page, by record and overall.

- **Repeated groups.** For each length from 2 to 6, count groups occurring at least twice on one page.
  Break groups at gaps or clear text. Skip `·`, the sign U+2014 and `_` without consuming a position.
  Compare with the mean over 20 shuffles of that page.
- **Descriptive measures.** Compare each page's unigram entropy and index of coincidence with the digit pages and Italian twin letters.
- **Labels.** Count `x?` as `x` and `[a|b?]` as `a`. Count `[?]` as a token without a label type.
  Treat `n{bar}` as a distinct label.

<a name="62-the-one-question-the-digit-cipher-in-another-notation-or-another-system"></a>

### Does the notation represent the digit cipher?

**K95** is the smallest number of label types covering 95% of a page's labelled tokens.
The digit cipher uses ten signs. K95 at most 10 indicates "ten-sign", 14 or more indicates "more signs", and 11 to 13 is inconclusive.

**S** tests whether the labels form pairs.

1. Try each label *c* with at least 30 tokens as a separator. For each, try no null or any label *d* with at least 20 tokens.
2. Take runs between consecutive occurrences of *c* that contain no *d*. Require at least 20 runs.
3. Calculate the fraction of odd-length runs for each choice. S is the smallest fraction.
4. Require S at most 0.30 and below the first percentile of 199 shuffles of the page (seed 2026111261).

For comparison, the earlier study found P5 between 0.11 and 0.27 on clean digit pages. A random order gives about 0.5.
Run S on those pages with digits as labels.
If fewer than 80% of pages with at least 20 runs show pair structure, base the decision on K95 alone.

| Page result | Rule when S is informative |
| --- | --- |
| Digit cipher in another notation | Ten-sign and pair structure |
| Another system | More signs and no pair structure |
| Not decided | All other cases, including fewer than 200 labelled tokens |

For the full set, use a verdict if at least 75% of decided pages support it.
Otherwise report "mixed or not decided".
Splitting one digit shape across labels, as in `[g|9?]`, can raise K95. S only partly addresses that problem.

<a name="63-what-a-fit-would-need"></a>

### Requirements for a fit

Specify the letter model, input size, twins and cost. This test includes no fit.

<a name="7-exposure"></a>

## Prior knowledge

I knew the earlier method, result, inferred key and implementation.
The [first study](../../francia-346-leaves/README.md) reported three findings from its comparison with the published key.

- The published value of `07` is *h*. The inferred key gives *l*.
- Of 80 pairs, 22 represent syllables such as *che*, *per* and *di*, eight are nulls and ten are false pairs.
- Three-digit codes stand for words and names.

These findings do not change the model, key or thresholds. I retain `H6` and the earlier P5 measure.
I did not consult the published key file, scoring files, plaintext, images or separate decryption for this test.

<a name="8-compute"></a>

## Computing limits

The declaration allowed up to two local workers and no paid computing.
The starting conditions were fewer than 11 heavy jobs, more than 8 GB free and a one-minute load below 28.

## Credit

Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346.
[DECODE](https://de-crypt.org/decrypt-web/RecordsList) (DECRYPT) supplied the source images for R5625 to R5659 (digits) and R5667 to R5686 (shape labels).
The images are for research only. Publication or redistribution requires the archive's permission.

[Key and first reading](README.md) · [Back to top](#francia-346-test-plan-for-the-later-digit-records)
