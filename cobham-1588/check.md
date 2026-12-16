<a name="blind-statistical-check-cobham-1588"></a>

# Testing the Cobham cipher key on four held-out letters

The corrected key scores higher on each of Brice Dudout's four transcriptions.
I fitted it from contemporary glosses on ff. 75r and 89r alone.

[Original tables](#test-a-dudouts-sign-tables) · [Scan checks](#test-b-rows-checked-against-the-scans) · [Counting note](#counting-note)

Both tests use an English character 5-gram model (`en_lm5.bin`, 49,426,520 bytes).
Viterbi decoding with a beam search compares alternative readings for signs with several values.
The Monte Carlo test uses 1,000 control keys. Each shuffles the alphabet while preserving how many values each sign can take.

<a name="test-a-zero-touch-test-on-brice-dudouts-untouched-13-november-2026-tsvs"></a>

## Test A. Dudout's sign tables

I applied the three changes from f. 89r to the original TSVs of 13 November 2026.
When Dudout gave two choices such as `{a|b}`, I kept his first choice.
The gain is the change in log probability per character. Higher scores indicate more likely English.

| Record | 5-grams | CypherSolver key (`Y=r/y, T=t, L=l`) | Gloss key (`Y=m, T=e, L={l,p}`) | Gain |
| --- | ---: | ---: | ---: | ---: |
| `R8490` (5 May 1588) | 193 | `-2.9277` | `-2.9232` | `+0.0045` |
| `R8492` (1588) | 272 | `-3.5964` | `-3.4436` | `+0.1528` |
| `R8495` (27 May 1588) | 169 | `-4.2897` | `-3.8365` | `+0.4532` |
| `R8496` (9 June 1588) | 116 | `-4.1812` | `-3.6194` | `+0.5617` |
| **Pooled (all 4 letters)** | **762** | **`-3.6851`** | **`-3.4292`** | **`+0.2560`** |

The corrected key outscored all 1,000 controls. The mean control score was -7.2403 with a standard deviation of 0.6698.
The best scored -5.4767. The pooled result sits 5.69 standard deviations above the mean (`Z = +5.69`).

<a name="test-b-blind-evaluation-on-native-scan-verified-rows-705-5-grams"></a>

## Test B. Rows checked against the scans

I applied the same key to rows verified on the full-resolution images.

| Record | 5-grams | Score |
| --- | ---: | ---: |
| R8490 | 164 | -2.5817 |
| R8492 | 183 | -2.4534 |
| R8495 | 197 | -2.8710 |
| R8496 | 149 | -2.4294 |
| **Pooled** | **705** | **-2.6072** |

The corrected key again outscored all 1,000 controls.
Their mean was -7.2070 with a standard deviation of 0.6196. The best scored -5.4480 (`Z = +7.42` for the corrected key).

## Counting note

The individual letter counts sum to 750 in Test A and 693 in Test B.
The reported pooled counts are 762 and 705, respectively.
The difference of 12 in each test is consistent with counting four extra 5-grams across each of three joins.
The figures alone cannot establish how the tests handled those joins.

[Cobham to Walsingham](README.md) · [Key](key.tsv) · [Letters](reading.md) · [Back to top](#testing-the-cobham-cipher-key-on-four-held-out-letters)
