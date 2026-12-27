# 🐾 Waiting List

**Sponsor the pets likely to wait longest.** Built for PetFinder.my AI Fur Good.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?logo=githubpages&logoColor=white)

### 👉 [Try the live demo](https://meghadeshmukh458-bot.github.io/waiting-list/)

> ⚠️ Demo pets are made up and payments are simulated.

## 🔄 How it works

```mermaid
flowchart LR
  A[📋 Pet profile] --> B[🤖 Model scores long wait] --> C[📊 Longest expected waits first] --> D[💝 Gift split across top 3] --> E[🧾 Sandbox ledger]
```

## 🎮 Explore

<details>
<summary><b>🕹️ How do I use the demo?</b></summary>

1. Open the live demo.
2. Enter a gift of RM 5 or more.
3. Click **Split** and watch the care goals fill up.
</details>

<details>
<summary><b>📈 How good is the model?</b></summary>

5-fold GroupKFold by rescuer, 14,993 profiles.

| Model | ROC AUC | Brier | Long-wait rate in top 20% |
|---|---|---|---|
| Gradient boosting (used) | 0.746 | 0.17 | 57% |
| Logistic regression | 0.658 | 0.19 | 46% |

The rate across all pets is 28%.
</details>

<details>
<summary><b>🚧 What are the limits?</b></summary>

- The data is historical and the score is not a cause.
- A long-wait score says nothing about medical need.
- Real payments and rescuer verification are not built yet.
</details>

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | Web demo |
| `model.json` | Trained model |
| `waiting_list_notebook.ipynb` | Training and validation |
| `WRITEUP.md` | Full writeup |
