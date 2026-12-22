# LDA_SBMI

Code and data for the article *Mapping Digital Servitization, Ethical Leadership, and Dynamic Capabilities: A Topic-Modeling Study Relevant to Sustainable Business Model Innovation*.

The study fits a Latent Dirichlet Allocation (LDA) model to the full texts of 240 publications (80 each retrieved with "digital servitization", "ethical leadership" and "dynamic capabilities") and validates the topics with coherence, stability, sensitivity and robustness checks.

## Repository structure

| Path | Content |
|---|---|
| `Build_Text_Dataset.ipynb` | Extracts the full text of the 240 PDFs (pypdf 5.9.0, NFKC normalization) and writes `data/journal_fulltext.csv` |
| `LDA_Analysis.ipynb` | Pre-processing, model selection (k = 2–10), final model (k = 3), validation, sensitivity (k = 4) and robustness checks; reproduces every value reported in the article |
| `data/article_references.csv` | The 240 publications: file name, keyword, authors, year, title, journal, DOI |
| `output2/LDA_Results.xlsx` | All result tables (21 sheets), including document–topic proportions (sheet 15) |
| `output2/*.png`, `output2/figures_bw_en/` | Figures of the article |
| `screening/` | Re-run of the Google Scholar searches in Publish or Perish (14 December 2026) and the Scopus DOI queries |
| `supplementary/` | Supplementary Tables S1–S3 |

## Full texts

The full texts are protected by publisher copyright and are not included. To reproduce the analysis, obtain the PDFs listed in `data/article_references.csv` (file names `fileNNNx.pdf`, where x = s, e or d for the three keywords), place them in a folder named `pdf`, and run that notebook to create `data/journal_fulltext.csv`. Then run `LDA_Analysis.ipynb`.

## Reproducibility

All models are estimated with scikit-learn 1.9.1 using one thread (`n_jobs = 1`), so results are identical on every computer. Install the environment with

```
pip install -r requirements.txt
```

## Citation

Please cite the article when using this code or data.
