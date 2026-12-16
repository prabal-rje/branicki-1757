<a name="blind-statistical-check-salvius-1633-decode-r4339"></a>

# Salvius, 1633. A held-out test on DECODE R4339

Two related letters provide direct readings for 93 of 137 two-digit tokens (67.9%).
The test measures how well the resulting passages fit a separate model of classical Latin.

[Reading](reading.md) · [Method](#method) · [Results](#results)

## Method

I used only the glosses from R4338 and R4340 to set the initial values.
The automatic rule extends those values within contiguous blocks by up to two positions (`+/-2`), without fitting the rule on R4339.

A character 4-gram model scores sequences of four letters.
Its training text contains 526,617 characters from Caesar, Tacitus and Cicero, with no overlap with the 17th-century Swedish correspondence.
For each test, 1,000 letter permutations preserve the groups of signs for each letter and the null block.

## Results

| Key | 4-grams | Latin score | Shuffled mean ± SD | Best shuffled | Z |
| --- | ---: | ---: | ---: | ---: | ---: |
| Automatic completion | 64 | -2.1539 | -4.4871 ± 0.4188 | -2.8897 | +5.57 |
| Full 1633 key, all 15 runs | 73 | -2.1322 | -4.4783 ± 0.3944 | -2.9123 | +5.95 |

Both scores exceed all 1,000 controls. A Z score of +5.57 puts the automatic result 5.57 standard deviations above its shuffled mean.
The comparison concerns the two-digit alphabet. The rare number codes remain unresolved.

[Salvius to Oxenstierna](README.md) · [Key](key.tsv) · [Back to top](#salvius-1633-a-held-out-test-on-decode-r4339)
