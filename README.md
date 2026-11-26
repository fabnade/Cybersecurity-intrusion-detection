# 🛡️ Cybersecurity Intrusion Detection using Machine Learning

**Student:** Abhashya Shukla     
**Roll No.:** UU252010337  
**Course:** BCA (AI Analyst), in collaboration with IBM  
**Guide:** Hritik Nayak  
**University:** United University, Prayagraj  
**Session:** 2026–27

## 📌 Project Overview
A college project for the AI Analyst that predicts whether a network session is **normal** or an **attack**.
The project cleans and analyses session data, then compares a Logistic Regression baseline with a Random Forest classifier.

## 📂 Dataset
- **File:** `cybersecurity_intrusion_data.csv` (included in this repository)
- **Source:** [Kaggle: Cybersecurity Intrusion Detection Dataset](https://www.kaggle.com/datasets/dnkumars/cybersecurity-intrusion-detection-dataset)
- **Size:** 9,537 records, 11 columns
- **Target:** `attack_detected` (0 = normal, 1 = attack)

| Feature | Description |
|---|---|
| `session_id` | Session identifier (removed before training) |
| `network_packet_size` | Size of network packets |
| `protocol_type` | TCP, UDP or ICMP |
| `login_attempts` | Number of login attempts |
| `session_duration` | Length of the session in seconds |
| `encryption_used` | AES, DES or None |
| `ip_reputation_score` | 0 to 1, higher is more suspicious |
| `failed_logins` | Number of failed logins |
| `browser_type` | Browser used |
| `unusual_time_access` | Access at an unusual time (0 or 1) |

## ⚙️ Workflow
1. Handle missing values and check for duplicates
2. Analyse correlations and outliers
3. Split the data into 80% training and 20% testing (stratified)
4. Impute, scale and one-hot encode in a pipeline
5. Train and cross-validate both models
6. Evaluate on the test set

## Why these models?

- **Logistic Regression:** a simple baseline for binary classification.
- **Random Forest:** combines decision trees and can capture non-linear patterns.

## Why Random Forest suits this data:

* It's a small table with both numbers and categories, so deep learning isn't a good first choice.
* It can learn combinations of signals, such as many failed logins together with a suspicious IP.
* It shows which features mattered, which helps when you explain your results.

## 📊 Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC AUC |
|---|---|---|---|---|---|
| Logistic Regression | 72.9% | 71.7% | 64.8% | 68.1% | 0.788 |
| **Random Forest** | **88.6%** | **99.8%** | **74.6%** | **85.4%** | **0.875** |

## 🔍 Key Findings
- Failed logins, login attempts and IP reputation score were the most important features.
- Random Forest raised only 1 false alarm on the test set.
- It missed 217 of 853 attacks, so there is room to improve recall.

## 🛠️ Tools Used
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## 🚀 How to Run
1. Download or clone this repository.
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `intrusion_detection.ipynb` in VS Code or Jupyter.
4. Run all cells.

## 📁 Project Structure
```
├── README.md
├── cybersecurity_intrusion_data.csv
├── intrusion_detection.ipynb
└── requirements.txt
```

## 👤 Author
**Abhashya Shukla**
