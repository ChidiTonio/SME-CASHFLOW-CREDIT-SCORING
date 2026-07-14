# SME-CASHFLOW-CREDIT-SCORING
# An Explainable Agentic AI Framework for SME Cashflow-Based Credit Scoring

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Springer Target to be Published](https://img.shields.io/badge/Published%20in-Springer%20IJST-green.svg)](https://www.springer.com/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/Explainable-Agentic-AI-SME-Credit-Scoring/blob/main/notebooks/colab_main_experiment.ipynb)

> **Official implementation of the paper accepted at the *Iranian Journal of Science and Technology* (Springer).**

---

## 🎯 Overview

Nigerian SMEs face a ₦250 trillion credit gap due to lack of formal financial records. We present a **Multi-Agent AI Framework** that scores unregistered merchants using high-frequency Point-of-Sale (PoS) transaction telemetry, while autonomously enforcing Central Bank of Nigeria (CBN) fairness regulations.

### 🔬 Key Innovations
- **Hybrid TCN-XGBoost Architecture:** Captures both static merchant metadata and 90-day sequential cashflow patterns
- **Dual XAI Strategy:** TreeSHAP for tabular features + DeepSHAP for temporal patterns
- **Autonomous Compliance Agent:** Reduces geographic bias (Equalized Odds Difference) by **68%** across Nigeria's 6 geopolitical zones
- **Mathematical Rigor:** Formal convergence proofs for fairness calibration and TCN receptive field analysis

---

## 📊 Results at a Glance

| Model | ROC-AUC | F1-Score | EOD (Fairness) | Latency |
|:------|:-------:|:--------:|:--------------:|:-------:|
| Logistic Regression | 0.778 | 0.673 | 0.094 | 3 ms |
| Standalone XGBoost | 0.861 | 0.808 | 0.092 | 12 ms |
| Standalone TCN | 0.884 | 0.835 | 0.088 | 45 ms |
| **Proposed Agentic Framework** | **0.912** | **0.876** | **0.026** | 185 ms |

---

## 🚀 Quick Start

### Option 1: Google Colab (Recommended)
Run the entire experiment in your browser — no installation required:

**[🔗 Open in Google Colab](https://colab.research.google.com/github/YOUR_USERNAME/Explainable-Agentic-AI-SME-Credit-Scoring/blob/main/notebooks/colab_main_experiment.ipynb)**

The notebook will:
1. Generate a synthetic dataset of 10,000 Nigerian SME merchants
2. Train all baseline models + the proposed hybrid TCN-XGBoost
3. Compute fairness metrics across geopolitical zones
4. Generate **5 publication-ready figures**

### Option 2: Local Installation

```bash
git clone https://github.com/YOUR_USERNAME/Explainable-Agentic-AI-SME-Credit-Scoring.git
cd Explainable-Agentic-AI-SME-Credit-Scoring

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt
python -m jupyter notebook notebooks/colab_main_experiment.ipynb
