# KhibDB and TransKhib

KhibDB is a curated, multi-species database of experimentally reported lysine 2-hydroxyisobutyrylation (Khib) sites. The website supports browsing by species, keyword and batch searches, and BLAST protein sequence searches. The prediction page checks for exact matches to curated sites and scores the remaining windows with TransKhib.

[KhibDB website](https://khibdb.wuxl-group.com/) · [Prediction page](https://khibdb.wuxl-group.com/predict)

## Repository contents

- [`Database/data.tsv`](Database/data.tsv) contains the aligned sequence windows and class labels used to train TransKhib.
- [`Model/TransKhib_seed2026.pt`](Model/TransKhib_seed2026.pt) contains the trained weights, model configuration, and decision threshold for the website's default TransKhib model.

## Training samples

The UTF-8 tab-separated file has two columns, `sequence` and `label`. Each sequence is a 43-position window with lysine (`K`) at position 22 (1-based). `*` denotes terminal padding and `X` denotes an unknown residue.

| `label` | Meaning | Rows |
| --- | --- | ---: |
| `1` | Experimentally reported Khib site | 79,777 |
| `0` | Putative negative lysine site without a Khib annotation in the source data | 79,777 |

The 159,554 rows are the samples used to fit the deployed model. Each row represents a site sample.

## Model checkpoint

Model/TransKhib_seed2026.pt contains the trained weights, model configuration, and classification threshold for TransKhib.
The KhibDB prediction page first checks each input window for an exact match to a curated site. For unmatched windows, TransKhib predicts a positive site when the model probability reaches or exceeds the threshold stored in the checkpoint.

## License and data permissions

Non-commercial research prediction and independent evaluation are permitted.
Training, retraining, fine-tuning, distillation, commercial use and redistribution
require prior written permission from the applicable rights holders. See [LICENSE](LICENSE) for the checkpoint and documentation and
[DATA_LICENSE.md](DATA_LICENSE.md) for the training data.
