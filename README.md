# 📊 Sports Player EDA

A beginner-friendly Exploratory Data Analysis project on a cricket player dataset.

---

## 📁 Folder Structure

```
sports-eda/
│
├── data/
│   └── players.csv       # Synthetic dataset (15 players)
│
├── eda.ipynb             # Jupyter notebook with full EDA
└── README.md
```

---

## ⚙️ Setup

### 1. Install dependencies

```bash
pip install pandas matplotlib seaborn notebook
```

### 2. Launch Jupyter

```bash
jupyter notebook
```

Then open `eda.ipynb` from the browser.

---

## 📊 What's Inside the Notebook

| Step | What it Does |
|---|---|
| Step 1 | Import libraries |
| Step 2 | Load the CSV |
| Step 3 | `.head()`, `.info()`, `.describe()`, null check |
| Graph 1 | Histogram — Distribution of Strike Rate |
| Graph 2 | Bar Chart — Runs scored per player |
| Graph 3 | Scatter Plot — Balls faced vs Strike Rate |
| Graph 4 | Heatmap — Correlation between all numeric columns |
| Step 5 | Key takeaways summary |

---

## 📋 Dataset Columns

| Column | Description |
|---|---|
| `player` | Player name |
| `runs` | Total runs scored |
| `balls` | Balls faced |
| `strike_rate` | Runs per 100 balls |
| `boundary_percentage` | % of runs from 4s and 6s |

---

*Built by Deepesh M — B.Tech CSE (AIML), PES University*
