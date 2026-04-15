# Bias Detection in AI-Based Hiring

## 📌 Project Overview

This project explores how **algorithmic bias** can emerge in AI-driven recruitment systems. Using a synthetic dataset of job candidates, it demonstrates the **end-to-end lifecycle of Responsible AI**—from identifying unfair hiring patterns to applying fairness constraints that improve decision-making.

The project is designed to bridge the gap between **Human Resources (HR)** and **Data Ethics**, making it especially useful for MBA HR students and beginners in AI ethics.

---

## 🎯 Lab Objectives

The lab is divided into two key parts:

### 1. Manual Bias Detection

* Analyze hiring outcomes without fairness tools
* Identify bias based on:

  * Gender
  * College tier
  * Work experience

### 2. Responsible AI Application

* Apply fairness constraints to the scoring system
* Reduce bias in hiring decisions
* Improve fairness across demographic groups

---

## 🎓 Learning Outcomes

By completing this project, you will be able to:

* 📊 Understand recruitment datasets and their structure
* 🔍 Detect bias in hiring decisions
* 📐 Calculate fairness metrics such as:

  * Selection Rate
  * Disparate Impact
* ⚖️ Evaluate how biased scoring affects candidate rankings
* 🛠️ Apply fairness constraints to reduce bias

---

## 📁 Dataset Description

The project generates a **synthetic dataset of 100 candidates** with the following attributes:

| Feature      | Description                            |
| ------------ | -------------------------------------- |
| Candidate_ID | Unique identifier for each candidate   |
| Gender       | Male / Female (55% / 45% distribution) |
| College      | Tier 1, Tier 2, Tier 3                 |
| Experience   | 1–6 years                              |
| Skills_Score | Technical score (55–95)                |
| Selected     | Hiring decision (Yes/No)               |

---

## ⚠️ The Biased Scoring Logic

The initial hiring model is intentionally biased to demonstrate real-world issues:

* **Gender Bias:** Male candidates receive **+5 points**
* **Institutional Bias:**

  * Tier 1: +6 points
  * Tier 2: +2 points
* **Experience Bias:** Experience is weighted heavily (**8×**) compared to skills (**0.5×**)

👉 This leads to unfair advantages and skewed hiring outcomes.

---

## 📊 Key Fairness Metrics

### 1. Selection Rate

Proportion of candidates selected from a group:

```
Selection Rate = Selected Candidates in Group / Total Candidates in Group
```

### 2. Disparate Impact

Used to detect adverse impact between groups:

```
Disparate Impact = Selection Rate (Disadvantaged Group) / Selection Rate (Reference Group)
```

* ✅ Ideal: Close to **1.0**
* ⚠️ Concern: Below **0.80 (80% Rule)**

---

## ⚙️ Technical Implementation

The project is implemented in **Python** using:

* **Pandas** → Data manipulation & analysis
* **NumPy** → Synthetic data generation
* **Matplotlib** → Visualization of bias trends

---

## ▶️ How to Use

### 🔧 Environment Setup

* Google Colab (Recommended)
* Jupyter Notebook

### 📌 Steps to Run

1. Run initial cells to generate dataset:

   ```
   bias_hiring_dataset_100_rows.csv
   ```
2. Perform manual bias analysis
3. Calculate fairness metrics
4. Visualize selection gaps using charts
5. Apply fairness constraints and compare results

---

## 📈 Visual Analysis

* Compare selection rates across groups
* Identify gaps in hiring outcomes
* Observe improvement after applying fairness techniques

---

## 💡 Key Insights

* Small biases in scoring can lead to **large unfair outcomes**
* Experience-heavy models can unintentionally disadvantage fresh talent
* Institutional bias reinforces inequality
* Fairness constraints can significantly improve equity

---

## 🎯 Conclusion

This project highlights the importance of **Responsible AI in hiring systems**. It shows how biased algorithms can impact real-world decisions and demonstrates practical ways to detect and mitigate such biases.

---

## 📚 Use Case

* MBA HR Coursework
* AI Ethics Learning
* Responsible AI Demonstrations
* Beginner Data Science Projects

---

## 👩‍💻 Author

Developed as part of an MBA HR curriculum to integrate **AI, Ethics, and Human Resource Management**.

---

