
# P14 — Confidence-Based Abstention in Arabic Hotel Review Sentiment Classification

## Project Information

- **Course:** AI-6302 — Natural Language Processing
- **Program:** MSc in Artificial Intelligence
- **University:** Al-Baha University
- **Instructor:** Dr. Mohammed A. Alliheedi
- **Team Members:** Najla Mohammed Alzahrani and Rawan Saeed Alzahrani

## 1. Project Overview

This project investigates confidence-based abstention in Arabic hotel review sentiment classification. Instead of forcing a classifier to predict the sentiment of every review, the system abstains when its prediction confidence falls below a predefined threshold.

Two Logistic Regression classifiers using word-level and character-level TF-IDF representations are compared to investigate the trade-off between coverage and selective risk.

### Data Usage Notice

The redistributed HARD dataset subset and associated experimental files containing review text are provided for academic and non-commercial purposes only, under written permission from Prof. Ashraf Elnagar.

**Commercial product use is prohibited.** See Section 3 for further details.


## 2. Research Question

How does the confidence threshold trade off selective risk against coverage, and does character n-gram TF-IDF provide a better trade-off than word-level TF-IDF?

## 3. Dataset

The project uses the Hotel Arabic-Reviews Dataset (HARD).

- Original downloaded records: 105,698
- Records after cleaning: 104,019
- Balanced experimental sample: 7,000 reviews
- Negative sentiment: ratings 1–2
- Positive sentiment: ratings 4–5
- Neutral reviews are excluded.
- Random seed: 42

The original HARD repository describes a balanced subset of 93,700 reviews. However, the downloaded `balanced-reviews.zip` archive used in this project contained 105,698 records before cleaning. After preprocessing, 104,019 records remained, from which a balanced experimental sample of 7,000 reviews was selected.

The experimental sample consists of 3,500 positive and 3,500 negative reviews. Both models were evaluated using the same fixed training, validation, and test splits to ensure a controlled comparison.

### Dataset Splits

| Split | Reviews |
|---|---:|
| Training | 5,000 |
| Validation | 1,000 |
| Test | 1,000 |
| Total | 7,000 |

### Dataset Source and Version

- **Dataset:** Hotel Arabic-Reviews Dataset (HARD)
- **Original source:** https://github.com/elnagara/HARD-Arabic-Dataset
- **Archive filename:** `balanced-reviews.zip`
- **SHA-256:** `1939c1ca59ff50bd3887223b153c7fb5c9fd232b405320244c55791bc8b5d448`

The SHA-256 checksum identifies the exact dataset archive used in the experiments and supports reproducibility.

### Dataset Redistribution Permission

The original HARD dataset is publicly accessible and properly cited.

On December 6, 2026, written permission was obtained from Prof. Ashraf Elnagar to publicly redistribute the requested subset of 7,000 reviews, including preprocessed data, training, validation and test splits, and associated experimental result files containing review text, through this GitHub repository for academic and non-commercial purposes.

**Restriction:** The dataset must not be used in commercial products.

This permission applies to the requested project materials and does not constitute a general open-source license for the entire HARD dataset.

**Source:** Written permission received via email from Prof. Ashraf Elnagar on December 6, 2026.

## 4. Experimental Methodology

### Text Representations

- Word-level TF-IDF: n-gram range (1, 2)
- Character-level TF-IDF: char_wb, n-gram range (2, 5)
  
The observed vocabulary sizes were:

- Word-level TF-IDF: 99,761 features.
- Character-level TF-IDF: 111,324 features.

Although the original proposal planned a shared vocabulary cap, no vocabulary cap was applied in the final experiments. Both models used identical classifier settings and fixed data splits, but their feature dimensions differed. Therefore, the comparison evaluates the two text representations under identical classifier settings rather than equal feature dimensions.

### Classification Model

Both representations use Logistic Regression with:

- C = 1.0
- L2 regularization
- Solver: lbfgs
- Maximum iterations: 1,000
- Random state: 42

The vectorizers and classifiers are fitted using the training set.

### Confidence-Based Abstention

Confidence is defined as the maximum predicted class probability.

A prediction is accepted when its confidence is greater than or equal to the selected threshold. Otherwise, the system abstains.

Thresholds are selected using the validation set with a target coverage of 80% and are frozen before test evaluation.

| Model | Confidence Threshold |
|---|---:|
| Word TF-IDF | 0.6186775065190778 |
| Character TF-IDF | 0.6758445937924511 |

## 5. Evaluation Metrics

- Baseline Accuracy
- Coverage
- Selective Risk
- Selective Accuracy
- Macro F1-score
- Area Under the Risk-Coverage Curve (AURC)
- Expected Calibration Error (ECE)
- Brier Score
- Log Loss
- Paired Bootstrap Confidence Intervals

## 6. Main Test Results

| Metric | Word TF-IDF | Character TF-IDF |
|---|---:|---:|
| Baseline Accuracy | 92.40% | 93.70% |
| Coverage | 82.40% | 80.40% |
| Selective Risk | 2.31% | 2.36% |
| Selective Accuracy | 97.69% | 97.64% |
| AURC | 0.02195 | 0.01578 |
| ECE | 0.1514 | 0.1245 |
| Brier Score | 0.0849 | 0.0713 |
| Log Loss | 0.3114 | 0.2642 |

Confidence-based abstention reduced the observed error rate among accepted predictions for both models.

Character-level TF-IDF achieved a lower observed AURC. However, the paired bootstrap confidence intervals did not establish statistically significant superiority.

## 7. Negation and Manual Error Analysis

A rule-based Arabic negation detector was developed using 31 negation markers.

The finalized detector achieved 91% accuracy on an independent annotation sample drawn from the training data.

A manual error analysis was conducted on 40 selected test reviews misclassified by at least one model.

Mixed sentiment was the most frequent primary error category in the selected sample.

AI-assisted annotations were manually reviewed. Error categories represent possible explanations rather than confirmed causal mechanisms.

The findings are descriptive and should not be generalized beyond the evaluated samples without further evidence.

## 8. Project Structure

    P14-Arabic-Sentiment-Abstention/
    ├── 01_Data/
    ├── 02_Notebooks/
    ├── 03_Results/
    ├── 04_Figures/
    ├── 05_Report/
    │   └── P14_Final_Report.pdf
    ├── 06_Presentation/
    │   └── P14_Final_Presentation.pptx
    ├── 07_Models/
    │   ├── model_settings.json
    │   └── environment_versions.json
    ├── README.md
    ├── requirements.txt
    └── .gitignore

### Final Project Deliverables

- [Final Project Report (PDF)](05_Report/P14_Final_Report.pdf)
- [Final Presentation (PowerPoint)](06_Presentation/P14_Final_Presentation.pptx)

Data, model files, and other artifacts may be provided separately when redistribution or repository size restrictions apply.

## 9. Notebooks

Run the notebooks in the following order:

| Notebook | Purpose |
|---|---|
| P14_01_Data_Preparation.ipynb | Dataset cleaning, sampling, and splitting |
| P14_02_Model_Training.ipynb | TF-IDF feature extraction and model training |
| P14_03_Abstention.ipynb | Confidence analysis and threshold selection |
| P14_04_Evaluation.ipynb | Test evaluation, calibration, and bootstrap analysis |
| P14_05_Error_Analysis.ipynb | Negation analysis and manual error analysis |
| P14_06_Computational_Cost.ipynb | Computational cost and efficiency evaluation |

## 10. Installation and Execution

### Step 1: Clone the repository

    git clone https://github.com/MasterInAI2/P14-Arabic-Sentiment-Abstention.git

### Step 2: Enter the project directory

    cd P14-Arabic-Sentiment-Abstention

### Step 3: Install dependencies

    pip install -r requirements.txt

### Step 4: Prepare the dataset

The repository includes the prepared balanced sample of 7,000 reviews and the fixed training, validation, and test splits.

The original HARD dataset archive is not included in the repository. To reproduce the complete data preparation pipeline from the original source, obtain the required archive separately from the authorized source and place it in the following location:

    01_Data/balanced-reviews.zip

The dataset must match the version used in the original experiments.

To verify the dataset archive, run the following command from the project root in Linux or Google Colab:

    sha256sum 01_Data/balanced-reviews.zip

Expected SHA-256 checksum:

    1939c1ca59ff50bd3887223b153c7fb5c9fd232b405320244c55791bc8b5d448

If the checksum differs, verify the dataset version before running the experiments.

### Step 5: Run the notebooks

Open the notebooks using Jupyter Notebook or Google Colab and execute them sequentially, using the project root as the working directory.

### Step 6: Reproduce the error analysis

The following saved annotation files are required for reproducing the annotation-dependent analyses:

    03_Results/negation_validation_final.csv
    03_Results/negation_independent_final.csv
    03_Results/manual_error_analysis_final.csv

These annotations are preserved experimental inputs and are not automatically regenerated.

## 11. Reproducibility Verification

The project was tested on December 4, 2026, in a fresh Google Colab environment using Python 3.13.18 and a ZIP snapshot downloaded directly from the GitHub repository, without mounting Google Drive.

- All nine required Python packages were successfully resolved and installed where necessary.
- The original dataset archive was supplied separately.
- The first five notebooks (P14_01 through P14_05) executed successfully in sequential order.
- All dataset row counts matched the original experiment.
- All four trained model and vectorizer artifacts were regenerated.
- All 58 result files matched the original saved files byte-for-byte.
- Of these, 55 files had newer modification timestamps, consistent with regeneration during execution.
- The remaining three files were preserved manual annotation inputs.
- No missing or differing result files were detected.

Original model settings and environment information are documented in:

```
07_Models/model_settings.json
07_Models/environment_versions.json
```

The notebooks have been adapted to use project-relative paths.
These findings support the computational reproducibility of the project under the tested environment and supplied inputs. Manual annotations were reused rather than independently recreated.
The original reproducibility verification covered the first five notebooks and 58 result files. The sixth notebook, P14_06_Computational_Cost.ipynb, was added subsequently and successfully tested separately in Google Colab. Its computational results and limitations are documented in Section 14.

## 12. Limitations

- Confidence does not guarantee prediction correctness, and high-confidence errors may remain after abstention.
- The findings are limited to Arabic hotel reviews and the selected experimental sample.
- The two TF-IDF representations have different feature dimensions.
- The negation detector does not explicitly resolve negation scope.
- Manual error analysis is based on a selected sample without independent double annotation.
- Model comparisons at different achieved coverages require careful interpretation.
- The task is limited to binary sentiment classification. Neutral reviews are excluded, and the findings may not generalize to neutral or ambiguous sentiment cases.
- The experiments use a single fixed data split (random seed 42). Variability across alternative data splits was not evaluated.
- Bootstrap confidence intervals quantify uncertainty conditional on the fixed test predictions and do not capture model retraining variability.
- Probability calibration was evaluated, but no post-hoc calibration method was applied.
- Transformer-based models, such as AraBERT, were not evaluated. The findings are limited to the investigated TF-IDF and Logistic Regression configurations.

## 13. AI Assistance and Code Attribution

All stages of the project were actively carried out by the team members, including data preparation, experimental design, code development, implementation, model training, evaluation, error analysis, reproducibility verification, and interpretation of results.

ChatGPT (OpenAI) and Claude (Anthropic) were used as supplementary tools to support learning, conceptual understanding, experimental planning, code development, debugging, documentation, and presentation preparation.

The team actively developed, reviewed, executed, and validated the project code. All experiments were conducted on the actual dataset, and all reported results were obtained from logged experimental outputs. AI-assisted linguistic annotations were manually reviewed by the team.

Generative AI served as a supporting resource rather than a substitute for the team's practical work, scientific reasoning, decision-making, or experimental responsibilities.

The team takes full responsibility for the methodology, code, experimental results, scientific interpretations, and final submitted materials.

External datasets, software libraries, and research publications are acknowledged through appropriate references.

## 14. Computational Cost and Efficiency

A supplementary computational evaluation was conducted to compare the efficiency of Word-level and Character-level TF-IDF representations combined with Logistic Regression.

Both models were evaluated using the original training and test splits, with five repetitions per model.

Timing results reported with ± represent the mean and sample standard deviation across five repetitions. Other computational measurements are reported as means, except for serialized artifact sizes.

### Computational Results

| Metric | Word TF-IDF | Character TF-IDF |
|---|---:|---:|
| Total training time (s) | 1.065 ± 0.346 | 3.859 ± 1.511 |
| Batch inference time (s) | 0.141 ± 0.047 | 0.394 ± 0.019 |
| Average latency (ms/review) | 0.141 | 0.394 |
| Throughput (reviews/s) | 7,554.51 | 2,540.75 |
| Sampled peak process memory (MiB) | 312.00 | 347.45 |
| Serialized artifact size (MiB) | 3.948 | 3.266 |

Word TF-IDF demonstrated lower training and inference times, while Character TF-IDF produced smaller serialized artifacts and achieved higher baseline test accuracy.

The computational evaluation notebook was successfully rerun in Google Colab. Classification accuracy, vocabulary sizes, and serialized artifact sizes matched the original experiment.

Execution times and memory measurements are environment-dependent. Inference measurements include TF-IDF transformation and probability prediction but exclude raw text preprocessing and the abstention decision. Memory measurements represent sampled process-level RSS rather than isolated model-specific memory consumption.

### Computational Evaluation Files

- [Computational Cost Notebook](02_Notebooks/P14_06_Computational_Cost.ipynb)
- [Individual Benchmark Runs](03_Results/computational_cost_runs.csv)
- [Benchmark Summary](03_Results/computational_cost_summary.csv)
- [Benchmark Settings](03_Results/computational_cost_settings.json)
- [Serialized Artifact Sizes](03_Results/computational_cost_artifact_sizes.csv)

The original benchmark results are preserved in the repository. Subsequent executions save their outputs in separate timestamped directories to prevent overwriting the original results.

## 15. References

1. Elnagar, A., Khalifa, Y. S., & Einea, A. (2018). Hotel Arabic-reviews dataset construction for sentiment analysis applications.
   https://doi.org/10.1007/978-3-319-67056-0_3

2. Geifman, Y., & El-Yaniv, R. (2017). Selective Classification for Deep Neural Networks.
   https://arxiv.org/abs/1705.08500

3. Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. Q. (2017). On Calibration of Modern Neural Networks.
   https://proceedings.mlr.press/v70/guo17a.html

4. Al-Harbi, O. (2020). Negation handling in machine learning-based sentiment classification for colloquial Arabic.
   https://doi.org/10.4018/IJORIS.2020100102

5. Duwairi, R. M., & Alshboul, M. A. (2015). Negation-aware framework for sentiment analysis in Arabic reviews.
   https://doi.org/10.1109/FiCloud.2015.115

6. Scikit-learn Documentation.
   https://scikit-learn.org/stable/

7. Efron, B., & Tibshirani, R. J. (1993). An Introduction to the Bootstrap.
   https://doi.org/10.1201/9780429246593

8. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825–2830.
   https://jmlr.org/papers/v12/pedregosa11a.html

## 16. Acknowledgments

This project was developed as part of the AI-6302 Natural Language Processing course at Al-Baha University.
