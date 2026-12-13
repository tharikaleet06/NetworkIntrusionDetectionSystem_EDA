# Network Intrusion Detection System – EDA & Machine Learning

## Overview

This project focuses on analyzing network traffic and identifying different types of cyberattacks using Exploratory Data Analysis (EDA) and Machine Learning.

The project uses the **CIC-IDS2017 dataset** published by the Canadian Institute for Cybersecurity. It contains benign network traffic as well as multiple attack categories.

The workflow includes combining multiple network traffic datasets, data cleaning, exploratory analysis, visualization, training machine learning classification models, evaluating their performance, and identifying important network traffic features.

## Dataset

**CIC-IDS2017 – Canadian Institute for Cybersecurity**

The CIC-IDS2017 dataset contains labeled network traffic records representing normal activities and different types of cyberattacks.

**Download the dataset:**  
[Official CIC-IDS2017 Dataset – University of New Brunswick](https://www.unb.ca/cic/datasets/ids-2017.html)

### Dataset Details

- Original CSV files used: 8
- Total records after merging: 2,830,743
- Total features: 79 (including the target label)
- Features used for classification: 78
- Target column: `Label`
- Records after duplicate removal: 2,522,362

### Attack Categories

The analysis covers the following traffic labels:

- BENIGN
- Bot
- DDoS
- DoS GoldenEye
- DoS Hulk
- DoS Slowhttptest
- DoS slowloris
- FTP-Patator
- SSH-Patator
- PortScan
- Infiltration
- Heartbleed
- Web Attack – Brute Force
- Web Attack – XSS
- Web Attack – SQL Injection

## Project Workflow

### 1. Data Loading and Integration

- Loaded 8 CIC-IDS2017 CSV files.
- Combined the individual datasets into one DataFrame.
- Standardized column names by removing unwanted whitespace.
- Inspected dataset dimensions, data types, and sample records.

### 2. Data Cleaning and Preprocessing

- Identified missing values.
- Detected positive and negative infinity values.
- Replaced infinity values with NaN.
- Identified and removed duplicate records.
- Applied median imputation to handle missing numerical values.
- Encoded attack labels using LabelEncoder.

### 3. Exploratory Data Analysis

Performed statistical analysis and visual exploration to understand network traffic characteristics.

Analysis includes:

- Attack class distribution.
- Descriptive statistical analysis.
- Feature distributions using histograms.
- Outlier exploration using boxplots.
- Correlation analysis using a heatmap.
- Analysis of network traffic features such as flow duration, packet counts, and packet rates.

### 4. Machine Learning

Prepared the dataset for multiclass classification.

- Separated features and target labels.
- Performed an 80:20 stratified train-test split.
- Applied StandardScaler for feature scaling.
- Trained and evaluated six classification algorithms.

**Algorithms used:**

1. Decision Tree
2. Random Forest
3. Logistic Regression
4. K-Nearest Neighbors (KNN)
5. Linear Support Vector Machine (SVM)
6. Gaussian Naive Bayes

### 5. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report
- Confusion matrix

Also compared model accuracy and error rates through visualizations.

### 6. Feature Importance Analysis

Used Random Forest feature importance to identify the network traffic characteristics that contributed most to classification.

Some of the top-ranked features include:

- Packet Length Std
- Avg Bwd Segment Size
- Packet Length Variance
- Max Packet Length
- Bwd Packet Length Max
- Bwd Packet Length Std
- Average Packet Size
- Subflow Fwd Bytes

## Model Performance

The following results were obtained during model evaluation.

| Model | Accuracy |
|---|---:|
| Random Forest | 99.82% |
| Decision Tree | 99.81% |
| K-Nearest Neighbors | 97.66% |
| Linear SVM | 96.97% |
| Logistic Regression | 91.94% |
| Gaussian Naive Bayes | 70.29% |

**Best-performing model:** Random Forest, with an accuracy of approximately 99.82%.

*Note: KNN and Linear SVM were evaluated on sampled test sets, while the other models were evaluated on the full test set. Therefore, their accuracy values are not directly comparable. The dataset also has substantial class imbalance, so per-class precision, recall, F1-score, and macro averages should be considered alongside accuracy.*

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Interactive analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing, machine learning, and evaluation |

## Repository Structure

```text
IntrusionDetectionSystem_EDA/
│
├── data/
│   └── CIC-IDS2017 CSV files (download separately)
│
├── Jupyter Notebook
│   └── EDA and Machine Learning workflow
│
├── Python source files
│
├── README.md
└── .gitignore
```

*Dataset files and the virtual environment are excluded from this repository because of their large size.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/tharikaleet06/IntrusionDetectionSystem_EDA.git
cd IntrusionDetectionSystem_EDA
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Download the Dataset

Download the CIC-IDS2017 dataset from:

[https://www.unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html)

Extract the eight required CSV files into a folder named `data` in the project directory.

### 5. Run the Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells to reproduce the analysis and model evaluation.

## Key Findings

- The merged dataset initially contained 2.83 million network traffic records.
- Duplicate removal reduced the dataset to approximately 2.52 million records.
- Benign traffic represents approximately 83.12% of the cleaned dataset.
- The dataset exhibits significant class imbalance, particularly among rare attack categories.
- Random Forest achieved the highest observed accuracy among the evaluated models.
- Packet length and backward traffic characteristics were among the most important features in the Random Forest model.

## Future Improvements

- Address class imbalance using suitable resampling techniques.
- Improve detection performance for rare attack categories.
- Perform hyperparameter tuning.
- Investigate feature selection and dimensionality reduction.
- Evaluate models using cross-validation and additional metrics.
- Explore more robust evaluation strategies to assess generalization.

## Reference
**Dataset:** [CIC-IDS2017 – Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html)

---

*Developed as a machine learning and network security project for educational and research purposes.*
