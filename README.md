# 🛒 Online Shopper Purchase Prediction

**Which website visits end in a purchase, and what can a marketing team learn from them?**

**Short answer:** a Random Forest reaches 90.4% accuracy and finds 54% of buying sessions. `PageValues` is by far the strongest signal.

## 📊 Results (2,441 test sessions)

| Model | Accuracy | Precision (buyers) | Recall (buyers) | F1 (buyers) |
|---|---:|---:|---:|---:|
| **Random Forest** | **90.4%** | **0.74** | **0.54** | **0.63** |
| Logistic Regression | 88.7% | 0.74 | 0.36 | 0.48 |

*Only about 15% of test sessions ended in a purchase, so always predicting "no purchase" would already score 85.2%. Recall on buyers is the more useful measure.*

<img src="https://github.com/user-attachments/assets/106e2b88-adfd-48af-a007-bdb8793809a4" width="400" alt="Random Forest confusion matrix">

## 🔍 What mattered most

<img src="https://github.com/user-attachments/assets/223c89c0-7607-4700-ac5d-d4869c41c84e" width="550" alt="Top 10 important features">

## 💡 Insights for marketing

- **New visitors converted at a higher rate** (about 25%) than returning visitors (about 14%), although returning visitors made more purchases in total
- **Buying sessions** tended to spend longer on product pages
- **Next action to test:** target engaged visitors who have not bought yet, and measure the effect with an A/B test

## 🗂️ Data

[Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) (UCI): 12,330 sessions, 18 columns. 125 duplicate rows were removed.

## ⚙️ Method

1. Checked missing values and removed duplicates
2. Explored purchase distribution, bounce rates, visitor types and correlations
3. Label-encoded categorical variables, then split 80/20
4. Compared Logistic Regression and Random Forest

## ⚠️ Limitations

- `PageValues` is linked to completed transactions, so it may not be available early enough to predict a purchase in real time
- Classes are imbalanced, and nearly half of buyers are missed
- Features were not scaled, and Logistic Regression did not fully converge

## 🚀 Next steps

- Test the model without `PageValues`
- Scale features and use class weights
- Try gradient boosting

## ▶️ Run it

Open the notebook in Google Colab, upload `online_shoppers_intention.csv` and run all cells.

**Tools:** Python · pandas · scikit-learn · Matplotlib · Seaborn

---
*Marketing analytics course project, Bahçeşehir University, by Nawres Ben Miled.*
