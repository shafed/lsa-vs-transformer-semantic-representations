# LSA vs MiniLM: does embedding geometry explain quality?

Code and LaTeX source of the paper _«Сравнительный анализ линейной и нелинейной
моделей векторного представления текста»_ (Borets A. S., Shaparenko F. A.),
accepted to the 14th International Scientific and Technical Conference
"Evolutionary Processes of Information Technologies" (2026, RSCI). Presented at
Optotech-2026 (03.12.2026) as «Спектральные свойства векторных представлений
текста в моделях LSA и all-MiniLM-L6-v2».

## Question

A linear model (LSA: TF-IDF followed by truncated SVD, k = 300) and a
non-linear one (the transformer `all-MiniLM-L6-v2`, 384 dimensions) both map a
text to a vector. Do geometric properties of these vector spaces explain which
model gives better results on downstream tasks?

## Setup

- **Geometry:** participation ratio, effective rank, isotropy score, hubness
  (skewness of the 5-nearest-neighbour occurrence counts).
- **Tasks:** STS Benchmark (semantic similarity, Spearman ρ), 20 Newsgroups
  (classification with logistic regression; clustering with k-means), MRPC
  (paraphrase detection, F1).

## Results

| Metric                    | LSA (k = 300) |    MiniLM |
| ------------------------- | ------------: | --------: |
| STS-B Spearman ρ          |         0.564 | **0.820** |
| 20NG accuracy             |         0.673 | **0.703** |
| 20NG clustering ARI       |         0.170 | **0.374** |
| MRPC F1                   |         0.817 | **0.835** |
| Participation ratio       |         198.6 |     117.9 |
| Effective rank            |         284.9 |     313.0 |
| Isotropy score            |         0.012 |     0.001 |
| Hubness (skewness, k = 5) |         3.536 |     1.768 |

MiniLM is far ahead on similarity and clustering and only slightly ahead on
classification and paraphrase detection. A more "spread out" space is not
enough: LSA has the higher participation ratio and isotropy yet the lower
quality. Of the four geometric measures only hubness lines up with quality.
LSA quality on STS-B grows with k (ρ = 0.41 at k = 50, 0.56 at 300, 0.59 at
500), see `results/lsa_sensitivity.csv`.

**Limitations.** The comparison is unequal: MiniLM is pre-trained on a large
corpus, LSA is fit only on task data. One model per class, so the results do
not generalize to all linear or non-linear models.

## Layout

- `python/experiment.py` — the whole experiment; writes `results/` and
  `python/figures/`.
- `results/` — numbers used in the paper (`numbers.tex` is included by the
  LaTeX source).
- `article.tex`, `inc/` — paper text (Russian, LaTeX, GOST bibliography);
  `article.docx` — the submitted version.
- `scratch/` — earlier modular draft of the experiment, kept for history.

## Run

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn datasets sentence-transformers
python python/experiment.py
```

Datasets download automatically (Hugging Face `datasets`, scikit-learn).
