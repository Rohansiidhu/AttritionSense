# 🔮 AttritionSense- User Churn Prediction — ML Project
### *Because losing a customer silently is the most expensive mistake a business can make.*

---

## 👋 Why I Built This

Every day, telecom companies lose customers without knowing *why* — or worse, *who's next*.

This project was my attempt to solve that. I wanted to go beyond just writing code and I wanted to build something that a real business could actually use to take action. So I built an end-to-end ML pipeline that doesn't just predict churn, it tells you **who will leave, how confident we are, and what to do about it.**

This is one of the first projects in my Data Science journey that made me feel like the skills I'm learning are genuinely useful in the real world.

---

## 📁 What's Inside

```
churn_prediction/
│
├── churn_prediction.py     ← The full ML pipeline — start here
├── dashboard.py            ← Executive visual dashboard
├── requirements.txt        ← All dependencies in one file
├── README.md               ← You're reading it :)
│
└── outputs/                ← Auto-generated when you run the code
    ├── eda_analysis.png         ← Who churns? When? Why?
    ├── model_evaluation.png     ← How well did each model do?
    ├── feature_importance.png   ← What actually drives churn?
    └── churn_dashboard.png      ← The full executive dashboard
```

---

## 🚀 How to Run It

**Step 1 — Install everything you need:**
```bash
pip install -r requirements.txt
```

**Step 2 — Run the ML pipeline:**
```bash
python churn_prediction.py
```

**Step 3 — Generate the dashboard:**
```bash
python dashboard.py
```

All charts and outputs will appear in the `/outputs` folder automatically.

> 💡 Using the real Kaggle dataset? Download it from [here](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the project folder.

---

## 🧠 What the Pipeline Actually Does

I broke the project into 12 clear steps — each one building on the last:

| Step | What Happens | Why It Matters |
|------|-------------|----------------|
| 1 | Import libraries | Gather all tools before starting |
| 2 | Load & clean data | Fix real dataset quirks (TotalCharges column) |
| 3 | Exploratory Analysis | Understand *who* churns before predicting |
| 4 | Preprocessing & encoding | Convert text to numbers for ML |
| 5 | Feature-Target split | Separate inputs from what we're predicting |
| 6 | Train-Test split (80/20) | Study on 80%, exam on 20% |
| 7 | Feature scaling | Level the playing field across all features |
| 8 | Train 3 ML models | Compare Logistic Regression, Decision Tree, Random Forest |
| 9 | Evaluate performance | Accuracy, AUC, Cross-validation scores |
| 10 | Confusion matrices & ROC | Visualize *where* models succeed and fail |
| 11 | Feature importance | Which factors drive churn the most? |
| 12 | Predict a new customer | Real-world use case demo |

---

## 🤖 The 3 Models I Compared

I didn't just pick one model and call it done. I trained three, evaluated all of them, and chose the best based on evidence — not assumption.

| Model | How I Think About It | Best For |
|-------|---------------------|----------|
| Logistic Regression | Draws a straight line to separate churners from non-churners | Baseline & interpretability |
| Decision Tree | A flowchart of yes/no questions leading to a decision | Explainable, visual logic |
| Random Forest | 100 decision trees voting together — wisdom of the crowd | Best accuracy & feature insight |

**Winner: Random Forest** — highest AUC score, most robust across cross-validation folds.

---

## 📊 Metrics I Used (and Why)

Accuracy alone is a lie when data is imbalanced. Here's what I actually cared about:

- **Accuracy** — Overall % of correct predictions (good starting point)
- **ROC-AUC** — How well the model separates churners from non-churners (0.5 = coin flip, 1.0 = perfect)
- **Recall** ⭐ — *Of all actual churners, how many did we catch?* This is the most critical metric — a missed churner = a lost customer
- **Precision** — Of everyone we flagged as churners, how many actually were?
- **F1-Score** — The honest balance between Precision and Recall

---

## 🛠️ Tools & Libraries Used

| Tool | Role in this project |
|------|---------------------|
| **Python** | Core language |
| **Pandas** | Data loading, cleaning, manipulation |
| **NumPy** | Numerical calculations |
| **Matplotlib + Seaborn** | All charts and visualizations |
| **Scikit-learn** | ML models, evaluation metrics, preprocessing |

---

## 💡 What I Learned Building This

- Real datasets are messy — the Kaggle version had silent spaces in `TotalCharges` that caused crashes until I caught it
- Accuracy is not the right metric when classes are imbalanced — Recall tells a more honest story
- Feature importance is where data science becomes *business insight* — knowing that Contract type is the #1 churn driver is something a sales team can actually act on
- Presenting results visually (dashboard) is just as important as building the model itself

---

## 👤 About Me

Rohan Siddhu — Aspiring Data Scientist

This project is part of my personal Data Science portfolio, built from scratch as I work toward breaking into the industry. Every line of code here is something I understood, questioned, and wrote intentionally.

*Dataset: Telco Customer Churn — IBM Sample Dataset via Kaggle*
