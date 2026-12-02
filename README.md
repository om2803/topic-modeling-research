# Word Embedding Augmented Topic Modeling Techniques

B.Tech final-year research project, Department of Computer Science and Engineering, **NIT Rourkela** (May 2025).
Author: **Om Kumar** · Supervisor: Prof. Panthadeep Bhattacharjee

Topic modeling finds latent themes in large text collections. Classical models such as LSA, pLSA, LDA and NMF work on
sparse word counts and miss subtle semantic relationships between words. This project compares those classical
models with **embedding-augmented variants** (CBOW Word2Vec combined with each model) across 18 public text datasets,
and measures topic coherence, document-topic distributions and semantic separability through 3D PCA visualisations.

## Key findings
- Embedding-augmented models tend to improve topic coherence and interpretability on **smaller, more homogeneous** datasets.
- Classical models tend to perform better on **large or domain-specific** datasets.
- The right model depends on the size and nature of the corpus; the thesis gives concrete recommendations by dataset type.

## Models compared
| Classical | Embedding-augmented (Word2Vec CBOW) |
|---|---|
| LSA | En.LSA |
| pLSA | En.pLSA |
| LDA | En.LDA (EW-LDA) |
| NMF | En.NMF (TF-IDF weighted Word2Vec + NMF) |

## Repository layout
```
notebooks/   one notebook per dataset (same pipeline), plus an Amazon LDA / EW-LDA / NMF comparison
results/     output figures: 3D PCA document-topic plots per model, for the datasets that have them
thesis/      full B.Tech thesis (PDF)
slides/      final research presentation
```

## Notebooks
| # | Notebook | Dataset domain |
|---|---|---|
| 00 | `00_amazon_comparison_lda_ewlda_nmf.ipynb` | Amazon reviews: LDA vs EW-LDA vs NMF vs TF-IDF-weighted Word2Vec NMF (Google Colab) |
| 01 | `01_amazon_reviews` | Product reviews |
| 02 | `02_news_articles` | News |
| 03 | `03_bbc_news` | News |
| 04 | `04_british_airways_reviews` | Airline reviews |
| 05 | `05_cnn_news` | News |
| 06 | `06_covid_papers` | Research papers |
| 07 | `07_finance_legal_docs` | Finance / legal documents |
| 08 | `08_flipkart_reviews` | Product reviews |
| 09 | `09_ieee_papers` | Research papers |
| 10 | `10_mcdonalds_reviews` | Store reviews |
| 11 | `11_neurips_papers` | Research papers |
| 12 | `12_news_category` | News |
| 13 | `13_indian_express_news` | News |
| 14 | `14_nlp_research_papers` | Research papers |
| 15 | `15_physics_papers` | Research papers |
| 16 | `16_science_research_papers` | Research papers |
| 17 | `17_uci_drug_reviews` | Drug reviews |
| 18 | `18_war_news` | News |

Each notebook runs the same pipeline: text preprocessing (lower-casing, tokenisation, stop-word removal), training
the classical models and their Word2Vec-augmented versions, **c_v topic coherence**, document-topic mapping, and
3D PCA visualisation. Outputs are saved inside the notebooks.

## Running the notebooks
The datasets are public Kaggle datasets and are **not included** in this repository (size and licensing).
Download the dataset for the notebook you want, then update the file path in its data-loading cell.
The dataset list and sources are in Table 4.1 of the thesis.

```bash
pip install -r requirements.txt
python -c "import nltk; [nltk.download(p) for p in ('punkt','punkt_tab','stopwords','wordnet')]"
jupyter notebook
```

## Thesis
[`thesis/Word_Embedding_Augmented_Topic_Modeling_BTech_Thesis.pdf`](thesis/Word_Embedding_Augmented_Topic_Modeling_BTech_Thesis.pdf)
