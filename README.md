<div align="center">

# 🧠 Mining Stroke Risk

**Patterns, classifiers and an external check on a public stroke dataset**

*CSC 6740 Data Mining · Georgia State University · Fall 2026 · Máté Dort*

[![Report](https://img.shields.io/badge/📄_Report-PDF-blue)](stroke_report.pdf)
[![Live demo](https://img.shields.io/badge/🌐_Live_demo-Vercel-black)](https://strokedetection-2xn9urlry-mate-dorts-projects.vercel.app/)
[![Code](https://img.shields.io/badge/📓_Code-Jupyter-orange)](stroke_code.ipynb)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

</div>

---

## 📌 What this project is

Stroke is the second leading cause of death worldwide, and most of its burden is linked to risk factors that can be changed. This project asks two questions about a public dataset of **5,110 patients (249 strokes, 4.87%)**:

1. **Which routine patient features go together with stroke, and by how much?**
2. **How well can a classifier find stroke patients from those features alone?**

The project has four parts:

| Part | What | Methods |
|---|---|---|
| **A · Understand** | What goes together with stroke | Inspection (Q1–Q8), Apriori, K-means, outlier detection (distance + LOF), χ² tests |
| **B · Predict** | Find stroke patients | 7 classifiers, stratified 5-fold CV, PR-AUC, paired t-tests, tuning (simple + nested CV), one final test |
| **C · Compare** | Where it stands | Published work + test on **38,280 patients the model never saw** |
| **D · Demo** | See it work | The final logistic regression running in the browser |

---

## 🏆 Key results

| | Result |
|---|---|
| Strongest risk factor | **Age** (Cramér's V 0.265; stroke patients average 68 vs 42 years) |
| Risk beyond age | **High glucose** and a **missing BMI record** stay significant inside age bands |
| Not real risk factors | **Marriage, work type, smoking**: their effect disappears once age is held fixed |
| Best model | **Logistic regression**, first under nested CV (PR-AUC 0.223); no tuned model significantly better |
| Final test (1,022 patients) | **PR-AUC 0.218** (random 0.049) · **ROC-AUC 0.84** · **40 / 50 strokes caught** |
| Unseen patients (38,280) | **85% of strokes caught** · ROC-AUC 0.86 · retraining on them did **not** help |

> **Take-away:** with these ten features, the *features* limit performance, not the model or the amount of data.

---

## 📊 Figures

<table>
<tr>
<td width="50%"><img src="figures/kmeans_clusters.png" alt="K-means clusters"><br><sub><b>K-means (k = 3):</b> an older, high-glucose group has 2.5× the average stroke rate.</sub></td>
<td width="50%"><img src="figures/chi2_cramers_v.png" alt="Chi-square Cramér's V"><br><sub><b>χ² tests:</b> 9 of 11 features are linked to stroke; age is by far the strongest.</sub></td>
</tr>
<tr>
<td width="50%"><img src="figures/tuning_fixed_simple_nested.png" alt="Tuning comparison"><br><sub><b>Tuning:</b> the simple search over-rates SVM; nested CV keeps logistic regression first.</sub></td>
<td width="50%"><img src="figures/precision_recall_test.png" alt="Precision-recall curve"><br><sub><b>Test set:</b> precision–recall curve of logistic regression vs random (0.049).</sub></td>
</tr>
</table>

More figures are in [`figures/`](figures/).

---

## 🗂️ Repository structure

```
Stroke_Detection/
├── README.md                     ← you are here
├── stroke_report.pdf             ← final report (IEEE format)
├── stroke_code.ipynb             ← clean code: only the code and the runs that matter
├── stroke_code_with_logs.ipynb   ← full notebook with my reasoning after every run
├── data/
│   ├── healthcare-dataset-stroke-data.csv   ← main dataset (Kaggle, 5,110 patients)
│   └── cerebral-stroke-43400.csv            ← external check (Liu et al. 2019, 43,400 patients)
├── documents/
│   ├── stroke_report.docx                   ← editable report
│   └── Mining_Stroke_Risk_Final.pptx        ← presentation
├── figures/                      ← figures exported from the notebook
└── web_app/
    ├── index.html                ← browser demo (deployed on Vercel)
    └── model_params.json         ← the final model's weights, exported by the notebook
```

### Two notebooks, same code

- **`stroke_code.ipynb`**: the clean version, with just the code and the important runs, in order. Start here.
- **`stroke_code_with_logs.ipynb`**: the full working notebook. After each important run there is an **Answer** (what the output shows) and a **Decision** (what I did next because of it). It records my thought process and every choice I made, including extra checks that are not in the clean version.

---

## ▶️ How to run

```bash
git clone https://github.com/mataladar/Stroke_Detection.git
cd Stroke_Detection
pip install pandas numpy scikit-learn scipy matplotlib seaborn mlxtend jupyter
jupyter notebook stroke_code.ipynb
```

Run the notebook from the repository root so the `data/` paths work. The nested cross-validation in Part B2 takes a few minutes. The last section rewrites `web_app/model_params.json`.

---

## 🌐 Web app

[`web_app/index.html`](web_app/index.html) re-implements the final logistic regression in JavaScript. It uses the same weights and preprocessing constants as the notebook, and needs no server. Move the sliders, try the presets, and see which features push the score up or down.

**Live:** https://strokedetection-2xn9urlry-mate-dorts-projects.vercel.app/

*Educational demo only, not medical advice. The output is a ranking score, not a probability.*

---

## 📚 Data and credits

- **Main data:** fedesoriano, [*Stroke Prediction Dataset*](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset), Kaggle, 2021.
- **External check:** T. Liu, W. Fan, C. Wu, [*Data for: A hybrid machine learning approach to cerebral stroke prediction…*](https://data.mendeley.com/datasets/x8ygrw87jw/1), Mendeley Data, 2019. The Kaggle dataset turned out to be a sample of this one, so its 5,110 patients were removed before testing.
- Full references are in the [report](stroke_report.pdf).

<div align="center"><sub>Máté Dort · Georgia State University · CSC 6740 Data Mining</sub></div>
