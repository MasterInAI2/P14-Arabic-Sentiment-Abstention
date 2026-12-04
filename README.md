
# P14 — Confidence-Based Abstention in Arabic Hotel Review Sentiment Classification

## Project Information

- **Course:** AI-6302 — Natural Language Processing
- **Program:** MSc in Artificial Intelligence
- **University:** Al-Baha University
- **Instructor:** Dr. Mohammed A. Alliheedi
- **Team Members:** Najla Alzhrani and Rawan Saeed

## 1. Project Overview

This project investigates confidence-based abstention in Arabic hotel review sentiment classification. Instead of forcing a classifier to predict the sentiment of every review, the system abstains when its prediction confidence falls below a predefined threshold.

Two Logistic Regression classifiers using word-level and character-level TF-IDF representations are compared to investigate the trade-off between coverage and selective risk.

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

The repository documentation describes a balanced subset of 93,700 reviews. The experimental counts reported in this project refer to the downloaded dataset used in the experiments.

### Dataset Splits

| Split | Reviews |
|---|---:|
| Training | 5,000 |
| Validation | 1,000 |
| Test | 1,000 |
| Total | 7,000 |

Dataset source:
https://github.com/elnagara/HARD-Arabic-Dataset

Dataset redistribution is subject to the applicable source terms.

## 4. Experimental Methodology

### Text Representations

- Word-level TF-IDF: n-gram range (1, 2)
- Character-level TF-IDF: char_wb, n-gram range (2, 5)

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
    ├── 06_Presentation/
    ├── 07_Models/
    ├── 08_Documents/
    ├── 09_References/
    ├── README.md
    ├── requirements.txt
    └── .gitignore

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

Obtain the required HARD dataset archive from the authorized source and place the following file in the data directory:

    01_Data/balanced-reviews.zip

The dataset must match the version used in the original experiments.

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
- All five notebooks executed successfully in sequential order.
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

- Confidence does not guarantee prediction correctness.
- High-confidence errors may remain after abstention.
- The dataset focuses on Arabic hotel reviews.
- The negation detector does not explicitly resolve negation scope.
- Manual error categories are based on a selected sample.
- Independent double annotation was not performed.
- Model comparisons at different achieved coverages require careful interpretation.

## 13. AI Assistance and Code Attribution

Generative AI tools were used as supporting resources throughout the project to assist the team with conceptual understanding, experimental planning, code development, debugging, documentation, and presentation preparation.

The project team actively participated in all stages of the project, including data preparation, experimental design, implementation, model training, evaluation, error analysis, interpretation of results, and validation of the experimental findings. Generative AI served as a supplementary resource to support learning, problem-solving, and technical development rather than replacing the team's active involvement and scientific judgment.

All experiments were executed on the actual dataset, and the resulting predictions, evaluation metrics, and experimental outputs were systematically saved. Computational reproducibility was successfully verified in a fresh Google Colab environment, supporting the transparency and credibility of the experimental findings.

AI-assisted linguistic annotations were reviewed by the project team.

The project team takes full responsibility for the methodology, implementation, experimental results, scientific interpretations, and final submitted materials.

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

Execution times and memory measurements are environment-dependent. Inference measurements exclude the abstention decision, and memory measurements represent sampled process-level RSS rather than isolated model-specific memory consumption.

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

## 16. Acknowledgments

This project was developed as part of the AI-6302 Natural Language Processing course at Al-Baha University.
