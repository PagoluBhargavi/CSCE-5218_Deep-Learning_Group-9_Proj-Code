# CSCE-5218_Deep-Learning_Group-9_Proj-Code


# Social Media Sentiment Analysis Using Machine Learning and Deep Learning Algorithms

**Course:** CSCE 5218 – Deep Learning  
**University:** University of North Texas  
**Department:** Computer Science and Engineering

## Team Members
- Abhinay Peeta
- Bhargavi Pagolu

---

## 1. Project Overview

This project focuses on automated sentiment analysis of social media posts using traditional machine learning and deep learning techniques.

The objective is to classify tweets into two sentiment categories:

- Positive
- Negative

We compare five different algorithms to evaluate classification performance, computational efficiency, and the ability to understand contextual relationships in text.

## 2. Models Implemented

| Category | Model |
|---|---|
| Machine Learning | Logistic Regression |
| Machine Learning | Linear Support Vector Machine (SVM) |
| Deep Learning | LSTM |
| Deep Learning | BiLSTM |
| Transformer | DistilBERT |

## 3. Dataset

**Dataset:** Sentiment140  
**Source:** Kaggle

**Dataset link: https://www.kaggle.com/datasets/kazanova/sentiment140

Google Drive: https://drive.google.com/drive/folders/1jPeNHE1-Fj5DCAFEtFnmulh4I0L4xPOR?usp=sharing

Demonstration Link: https://www.youtube.com/watch?v=gKH6-awtMXI**

### Dataset Information

- Original dataset: 1.6 million tweets
- Experimental sample: 200,000 tweets
- Negative samples: 100,000
- Positive samples: 100,000
- Training set: 140,000
- Validation set: 30,000
- Testing set: 30,000

### Preprocessing

- Removed duplicate tweets.
- Converted text to lowercase.
- Normalized URLs and user mentions.
- Preserved punctuation and negation words.
- Converted sentiment labels into binary classes.
- Applied stratified training, validation, and testing splits.
- Checked for duplicate tweets across the splits.

**Dataset access:** Download the dataset from Kaggle. The dataset is not required to be included in this repository.

## 4. Experimental Methodology

The project follows these steps:

1. Dataset collection and preparation.
2. Text cleaning and preprocessing.
3. Feature extraction and tokenization.
4. Traditional machine learning model training.
5. Deep learning model implementation and training.
6. DistilBERT fine-tuning.
7. Model evaluation using a common unseen test dataset.
8. Performance comparison and error analysis.

## 5. Experimental Results

The following results were obtained on the common 30,000-tweet test dataset.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 79.9% | 79.9% |
| Linear SVM | 78.8% | 78.8% |
| LSTM | 80.2% | 80.2% |
| BiLSTM | 80.3% | 80.3% |
| **DistilBERT** | **82.2%** | **82.2%** |

DistilBERT achieved the highest test macro F1 score, improving approximately 2.38 percentage points over Logistic Regression.

## 6. Technologies Used

- Python
- PyTorch
- Scikit-learn
- Hugging Face Transformers
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Kaggle

## 7. Repository Contents

| File | Description |
|---|---|
| `Proj_Code_Group-9.ipynb` | Project implementation and experiments |
| `README.md` | Project documentation |
| `CSCE-5218_Deep_Learning_Proje...` | Existing project report file |

## 8. Installation and Execution

Clone the repository:

```bash
git clone https://github.com/PagoluBhargavi/CSCE-5218_Deep-Learning_Group-9_Proj-Code.git
```

Navigate to the project directory:

```bash
cd CSCE-5218_Deep-Learning_Group-9_Proj-Code
```

Install the dependencies required by the notebook:

```bash
pip install torch transformers scikit-learn pandas numpy matplotlib kagglehub
```

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Execute `Proj_Code_Group-9.ipynb` sequentially.

Download the Sentiment140 dataset from Kaggle before running the dataset preparation steps.

## 9. Project Demonstration

A practical demonstration of the sentiment classification system is available below.

**YouTube Demonstration Video:**

https://youtu.be/gKH6-awtMXI

The demonstration illustrates the system's ability to process text inputs and generate sentiment predictions.

## 10. Team Contributions

### Abhinay Peeta
- Dataset preparation and preprocessing.
- Traditional machine learning baseline implementation.
- Experimental evaluation and performance analysis.

### Bhargavi Pagolu
- Deep learning model implementation.
- LSTM, BiLSTM, and DistilBERT training.
- Model optimization and experimental analysis.

### Joint Contributions
- Experimental comparisons.
- Documentation.
- Results interpretation.
- Final presentation and demonstration.

## 11. Limitations and Future Work

- Sentiment140 uses historical tweets with automatically generated labels.
- The current task focuses on positive and negative sentiment.
- DistilBERT was fine-tuned using a smaller training subset in the main experiment.
- Additional experiments using multiple random seeds and hyperparameter configurations could improve robustness.

Future improvements include:
- Adding neutral sentiment classification.
- Evaluating on human-annotated datasets.
- Fine-tuning DistilBERT on the full training dataset.
- Developing an interactive web application.

## 12. References

1. Go, A., Bhayani, R., and Huang, L. (2009). Twitter Sentiment Classification Using Distant Supervision.
2. Hochreiter, S., and Schmidhuber, J. (1997). Long Short-Term Memory.
3. Schuster, M., and Paliwal, K. (1997). Bidirectional Recurrent Neural Networks.
4. Sanh, V. et al. (2019). DistilBERT: A Distilled Version of BERT.
5. Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python.

---

**University of North Texas | CSCE 5218 – Deep Learning**
