# NLP-Final-Project-Predicting-Clinical-Trial-Dosing-Error-Risk
Comparing TF-IDF and pretrained MiniLM embeddings with logistic regression to predict clinical trial dosing-error risk and identify the most informative text fields using the CT-DEB’26 benchmark.



# Predicting Clinical Trial Dosing-Error Risk from Protocol Text

## Project Overview

This project was conducted as part of the Fall 2026 Natural Language Processing (CS 6120) course at Northeastern University.

We explore whether clinical trial protocol text can help identify studies with elevated rates of reported dosing errors. We compare TF-IDF and pretrained MiniLM embeddings using logistic regression.

## Research Questions

1. Do pretrained MiniLM embeddings outperform TF-IDF when paired with the same logistic regression classifier?
2. Which clinical trial text fields (brief summaries, intervention descriptions, or their combination) are most predictive of dosing-error risk?

## Dataset

We use the Clinical Trial Dosing Error Benchmark (CT-DEB'26), which contains 42,112 clinical trial records from ClinicalTrials.gov. Approximately 4.62% of the trials are labeled as positive.

| Dataset Split | Number of Trials |
|---|---:|
| Training | 29,478 |
| Validation | 6,316 |
| Test | 6,318 |
| Total | 42,112 |

Dataset: [CT-DEB'26 on Hugging Face](https://huggingface.co/datasets/sssohrab/ct-dosing-errors-benchmark)

## Methodology

### Text Representations

- TF-IDF
- Pretrained MiniLM embeddings (all-MiniLM-L6-v2)

### Text Inputs

- Brief summaries
- Intervention descriptions
- Brief summaries and intervention descriptions combined

Both text representations were evaluated using logistic regression with the same dataset splits and text inputs. We also evaluated MiniLM with and without chunking to investigate whether preserving longer text inputs improved predictive performance.

### Evaluation Metrics

- ROC-AUC
- Average Precision (AP)
- Precision
- Recall
- F1-score

## Key Findings

- TF-IDF generally outperformed pretrained MiniLM embeddings.
- TF-IDF with brief summaries achieved the highest ROC-AUC (0.7924) and F1-score (0.2236).
- TF-IDF with combined text achieved the highest recall (0.4839).
- Combining text fields and preserving longer text inputs through chunking did not consistently improve predictive performance.
- Brief summaries may contain more information relevant to predicting dosing-error risk than intervention descriptions.

## Repository Contents

- [TF-IDF Notebook](NLP_Project_TFIDF_code.ipynb): Implements TF-IDF feature extraction and logistic regression.
- [MiniLM Notebook (Without Chunking)](NLP_Final_Project_MiniLM_code_Non_chunking.ipynb): Generates pretrained MiniLM embeddings using truncation for text exceeding the model's token limit.
- [MiniLM Notebook (With Chunking)](NLP_Final_Project_MiniLM_code.ipynb): Preserves longer text inputs through chunking and token-count-weighted averaging.

Both MiniLM notebooks contain the same code, including functions for encoding text with and without chunking. The only difference is which encoding function is called during feature extraction. Users can switch between the two approaches by commenting out one line and uncommenting the other. Separate notebooks are provided to preserve the experimental outputs for each approach.

## Running the Notebooks

1. Open the desired notebook in Google Colab.
2. Install the required dependencies using the provided setup cells.
3. Run the notebook cells in order to load the dataset, generate text representations, train the models, and evaluate their performance.

## Technologies Used

- Python
- Google Colab
- NumPy
- pandas
- scikit-learn
- Sentence Transformers
- Hugging Face

## Future Work

Future work could explore pretrained biomedical embeddings and incorporate additional clinical trial features, such as trial phase and medical conditions, to improve dosing-error risk prediction.

## Ethics Statement

This project uses publicly available clinical trial records for research purposes. Model predictions should not replace clinical judgment or established safety monitoring procedures.
