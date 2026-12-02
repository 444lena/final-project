# Splice-site classification from 60-nt DNA windows

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/444lena/final-project/blob/main/splice_site_classification.ipynb)

Final project: can a machine learning model classify a 60-nucleotide DNA window as a splice **donor** (EI), **acceptor** (IE), or **neither** (N), and which positions drive its predictions?

I compare multinomial logistic regression (linear) with a random forest (nonlinear), each on position-specific **one-hot** features (60 × 4 = 240) and on position-free **3-mer counts** (64), to ask whether *where* a sequence occurs matters more than simply *whether* it is present.

## Contents

| Path | What it is |
|---|---|
| `splice_site_classification.ipynb` | The full analysis, runs top to bottom in Colab or Jupyter |
| `environment.yml` | Conda environment for running locally |
| `ai_usage.md` | Log of how AI was used, with prompts, outputs, and verification notes |
| `data/splice.data`, `data/splice.names` | The UCI dataset and its documentation (CC BY 4.0, see Data) |
| `results/` | Outputs of the notebook: `results.json`, `table1_cv_model_comparison.csv`, and `fig1`–`fig4` PNGs. `run_log.txt` is a saved copy of the text the notebook prints when run (it is not written by the notebook itself). |

## How to run

**Google Colab:** open the notebook from GitHub (`File > Open notebook > GitHub`, repo `444lena/final-project`) and choose `Runtime > Run all`. The notebook downloads `data/splice.data` from this repo automatically.

**Locally:**

```bash
git clone https://github.com/444lena/final-project.git
cd final-project
conda env create -f environment.yml
conda activate splice-site
jupyter notebook splice_site_classification.ipynb
```

All randomness uses `random_state = 42`, so re-running reproduces every number and figure in `results/`. Package versions are printed at the top of the notebook. The committed results were produced with Python 3.12.3, pandas 3.0.6, NumPy 2.5.4, scikit-learn 1.9.1, and Matplotlib 3.11.2; other versions may change results slightly.

## Data

UCI Machine Learning Repository, *Molecular Biology (Splice-junction Gene Sequences)*, dataset ID 69 (https://doi.org/10.24432/C5M888). 3,190 primate gene sequences of 60 nt each from GenBank 64.1, labeled EI (767), IE (768), or N (1,655). Licensed CC BY 4.0. The original files are copied unchanged into `data/`.

## Method summary

1. Check that every sequence has length 60; drop the instance name; encode ambiguity codes as missing (all-zero one-hot block).
2. Remove exact duplicate sequences (185 removed; 3,005 remain: 679 EI, 673 IE, 1,653 N).
3. Stratified 80/20 split: 2,404 training and 601 test sequences.
4. Stratified 5-fold cross-validation on the training set for five configurations (majority-class baseline plus two models on two feature sets); the best by CV macro-F1 is refit on the full training set and evaluated once on the test set.
5. Importance by position: random forest on one-hot features, importances summed over the four bases at each position.

## Results

Cross-validation on the training set (mean ± SD over 5 folds):

| Model | Features | Accuracy | Macro-F1 |
|---|---|---|---|
| Majority-class baseline | None | 0.550 ± 0.001 | 0.237 ± 0.000 |
| Logistic regression | One-hot (240) | 0.930 ± 0.008 | 0.918 ± 0.010 |
| Logistic regression | 3-mer counts (64) | 0.634 ± 0.020 | 0.574 ± 0.021 |
| Random forest | One-hot (240) | 0.965 ± 0.005 | 0.958 ± 0.008 |
| Random forest | 3-mer counts (64) | 0.663 ± 0.011 | 0.574 ± 0.009 |

Held-out test set (random forest, one-hot; n = 601): accuracy 0.963, macro-F1 0.958 (majority-class baseline: 0.549 and 0.236). Of 22 errors, 17 involve class N and 5 confuse EI with IE.

Position importance: the top six positions are −1, −2, +2, +1, +5, and −3; five lie within 4 nt of the junction, and the eight positions in that window hold 52.9% of total importance.

Hypotheses: H1 (test macro-F1 ≥ 0.85 and above the baseline) is supported. H2 (at least 3 of the top 6 positions within 4 nt of the junction) is supported.

## AI use

I used Claude to help refine the project idea, script, as well as to revise my proposal and report drafts for revision and suggestions. I also had Claude run the analysis to ensure that everything ran smoothly and accurately after completion of the Colab notebook. AI was not used to write any text or to generate or simulate data; all data are the real UCI sequences. Prompts, outputs, and verification notes are logged in [`ai_usage.md`](ai_usage.md).

## References

- Mount, S. M. (1982). A catalogue of splice junction sequences. *Nucleic Acids Research, 10*(2), 459–472. https://doi.org/10.1093/nar/10.2.459
- Noordewier, M. O., Towell, G. G., & Shavlik, J. W. (1990). Training knowledge-based neural networks to recognize genes in DNA sequences. *Advances in Neural Information Processing Systems 3*, 530–536.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
- UCI Machine Learning Repository. (1991). Molecular biology (splice-junction gene sequences) [Data set]. https://doi.org/10.24432/C5M888
