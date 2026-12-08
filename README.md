# Bayesian re-analysis of perceived vowel duration

This project reanalyses Experiment 1 from Sanker (2019), examining whether coda voicing influences perceived vowel duration using Bayesian logistic regression.

## Data processing and model

Trials with missing vowel labels or response times of 0.25 seconds or less were excluded, leaving 5,753 responses from 24 participants. Responses longer than five seconds were retained.

The outcome is coded 0 for “Short” and 1 for “Long”. The Bayesian logistic regression includes duration step, coda type and their interaction, with voiceless unaspirated codas as the reference category. Participant effects are not included.

## Data source

Sanker, C. (2019). Influence of coda stop features on perceived vowel duration. *Journal of Phonetics, 75*, 43–56.

The data originate from Sanker’s study; this repository contains our re-analysis.

## Repository contents

- `submission.qmd`: analysis code and report.
- `data/durationperc1.csv`: Experiment 1 dataset.
- `cache/exp1_bm.rds`: saved Bayesian model.

## Reproducing the analysis

Download and unzip the repository, keeping the folder structure unchanged. Open the RStudio project and then `submission.qmd`.

Install any missing packages listed at the beginning of the document, then render the report. If the saved model is present in `cache/`, it will be loaded rather than fitted again.
