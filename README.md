# Thesis: Incivility and Informality in Long vs. Short Online Text

This repository contains the data processing, linguistic analysis, and visualization notebooks for a thesis studying **incivility and informal language use**, comparing how they differ between **long-form and short-form text** (e.g. long posts/comments vs. short posts/tweets).

The full write-up is in [`FinalVersion.pdf`](FinalVersion.pdf). Everything else in this repo is the analysis pipeline that produced its results and figures.

## Dataset

The raw and intermediate datasets are too large for this repository. They're hosted on Google Drive:

[https://drive.google.com/drive/folders/1xv8utZOxWt5BVQP-f74Rm0n8Vk5UreT1](https://drive.google.com/drive/folders/1xv8utZOxWt5BVQP-f74Rm0n8Vk5UreT1)

That folder includes the training/testing data, the data after cleaning, and the LIWC output used by the notebooks below.

## Pipeline

The notebooks are meant to be run in **Google Colab** (each has an "Open in Colab" badge) with the dataset mounted from Google Drive. Run them in roughly this order:

| Step | Notebook | Purpose |
|---|---|---|
| 1 | [`Column_Cleaning.ipynb`](Column_Cleaning.ipynb) | Clean and normalize raw dataset columns |
| 2 | [`Remove_empty_data.ipynb`](Remove_empty_data.ipynb) | Drop rows with empty/missing text |
| 3 | [`Data_Sampling.ipynb`](Data_Sampling.ipynb) | Sample the cleaned dataset for downstream analysis |
| 4 | [`Data_Separation(long_and_short).ipynb`](Data_Separation(long_and_short).ipynb) | Split the dataset into long-text and short-text subsets |
| 5 | [`Text_Preprocessing.ipynb`](Text_Preprocessing.ipynb) | Tokenize, clean, and prepare text for feature extraction |
| 6 | [`Postag_Analysis.ipynb`](Postag_Analysis.ipynb) | Part-of-speech tagging and POS-sequence frequency comparison between long and short text |
| 7 | [`Trigram_analysis.ipynb`](Trigram_analysis.ipynb) | Bigram/trigram frequency comparison between long and short text |
| 8 | [`Incivility.ipynb`](Incivility.ipynb) | Lexicon-based detection of uncivil language |
| 9 | [`Uncivil_Words_short.ipynb`](Uncivil_Words_short.ipynb) / [`Uncivil_words_long.ipynb`](Uncivil_words_long.ipynb) | Apply the uncivil-word lexicon separately to short- and long-text subsets |
| 10 | [`liwc_informal_.ipynb`](liwc_informal_.ipynb) | LIWC-based informality composite scores (netspeak, swear, filler, nonflu, assent) |
| 11 | [`Data_Visualization_Distribution_table.ipynb`](Data_Visualization_Distribution_table.ipynb) | Distribution tables and charts summarizing the above results |

## Requirements

The notebooks are written for Google Colab and expect:

- A Google Drive mount (`from google.colab import drive`) pointing at a `Thesis/` folder containing the CSVs from the dataset link above
- `pandas`, `numpy`, `matplotlib`
- `twitter-text-parser` and `tqdm` (installed inline in `Data_Separation(long_and_short).ipynb`)
- A LIWC dictionary/output file for the informality analysis in `liwc_informal_.ipynb`

To run locally instead of on Colab, replace the Drive-mount cell in each notebook with a local path to the corresponding CSV.

## Repository layout

```
FinalVersion.pdf                              final thesis document
Column_Cleaning.ipynb                         step 1: column cleaning
Remove_empty_data.ipynb                       step 2: drop empty rows
Data_Sampling.ipynb                           step 3: sampling
Data_Separation(long_and_short).ipynb         step 4: long/short split
Text_Preprocessing.ipynb                      step 5: text preprocessing
Postag_Analysis.ipynb                         step 6: POS analysis
Trigram_analysis.ipynb                        step 7: n-gram analysis
Incivility.ipynb                              step 8: uncivil lexicon detection
Uncivil_Words_short.ipynb                     step 9a: short-text uncivil words
Uncivil_words_long.ipynb                      step 9b: long-text uncivil words
liwc_informal_.ipynb                          step 10: LIWC informality scores
Data_Visualization_Distribution_table.ipynb   step 11: figures and tables
```
