# 📘 Exam Score Prediction
**An end-to-end machine learning workflow for predicting student exam performance**

This repository demonstrates a complete data science pipeline for predicting student exam scores using classical statistical models and machine learning techniques. It is built using the public **UCI Student Performance** dataset and showcases the kind of modeling, analysis, and visualization workflows typically used in educational analytics and applied data science projects.

The project includes:

- Exploratory Data Analysis (EDA)
- Preprocessing (numerical scaling + categorical encoding)
- Baseline regression
- Linear Regression
- Random Forest Regression
- Model comparison using MAE, RMSE, and R²
- Feature importance interpretation
- A “what-if” scenario analysis for a single student
- Automatically generated PDF report summarizing all visuals and key results

---

## 🚀 Project Overview

This repository is intended as a clean, professional example of how to:

- Build a reproducible ML pipeline in Python  
- Compare multiple predictive models  
- Create interpretable visualizations for stakeholders  
- Package outputs into a shareable **PDF report**

It can serve as a starting point for:

- Educational analytics platforms  
- Student performance insights  
- Predictive dashboards  
- Research or coursework  
- ML portfolio demonstration  

---

## 📂 Repository Structure

```
.
├── exam_score_prediction.ipynb    # Main notebook (EDA + modeling + PDF generation)
├── exam_score_report.pdf          # Automatically generated report with all plots
├── student-mat.csv                # Public dataset (optional; see note below)
└── README.md                      # Project documentation
```

> **Note:** Depending on licensing or space limitations, the dataset may not be included in the repo.  
> Instructions to download it are provided below.

---

## 📊 Key Results

On the held-out test set:

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
|-------|--------|---------|--------|
| Baseline (mean predictor) | 3.79 | 4.80 | ~0.00 |
| **Linear Regression** | 1.48 | 2.25 | 0.78 |
| **Random Forest (best)** | **1.09** | **1.78** | **0.86** |

The Random Forest model explains **86% of the variance** in exam scores — strong performance for behavioral educational data.

The PDF report includes:

- Score distribution  
- Correlation heatmap  
- Studytime & absences scatterplots  
- Model comparison charts  
- True vs. predicted visualization  
- Error distribution  
- Feature importance  
- What-if analysis for a sample student  

---

## 📥 Dataset

This project uses the **Student Performance** dataset (Math course) from the UCI Machine Learning Repository:

🔗 https://archive.ics.uci.edu/ml/datasets/Student+Performance

Download the file:

```
student-mat.csv
```

and place it in the root folder of this repository.

---

## 🧠 Techniques Used

- **Python** (pandas, NumPy)
- **scikit-learn** (ColumnTransformer, Pipelines, Regression models)
- **matplotlib** (visualizations)
- **PdfPages** (automated PDF report generation)
- Categorical encoding & numerical standardization  
- Model evaluation:  
  - Mean Absolute Error (MAE)  
  - Root Mean Squared Error (RMSE)  
  - R² score

---

## 📬 What This Project Demonstrates

This repository illustrates the workflow commonly used in consulting projects involving:

- Educational data modeling  
- Predictive student outcomes  
- Insight generation for instructors or product teams  
- End-to-end ML pipelines with clean and interpretable outputs  

It shows how predictive models can be built, evaluated, and explained using visuals suitable for both technical and non-technical audiences.

---

## 📝 License

The code in this repository is released under the MIT License.

The dataset belongs to the UCI Machine Learning Repository and may be subject to their terms of use.

---

## 🙋‍♀️ Contact

If you're interested in extending this project—integrating new datasets, improving accuracy, building dashboards, or deploying the model—feel free to reach out.
