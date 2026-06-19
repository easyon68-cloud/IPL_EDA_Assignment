# IPL_EDA_Assignment
# 🏏 IPL Exploratory Data Analysis (2008–2020)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> A comprehensive Exploratory Data Analysis of the Indian Premier League from its inaugural season (2008) to the 2020 UAE edition — uncovering patterns in batting, bowling, tossing, venues, and team dominance.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Description](#-dataset-description)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Key Questions Answered](#-key-questions-answered)
- [Data Preprocessing](#-data-preprocessing)
- [Key Findings](#-key-findings)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 🎯 Project Overview

This project performs a thorough EDA on **two IPL datasets** spanning **13 seasons (2008–2020)**:

- **Ball-by-Ball data** — Every delivery bowled (193,468 rows)
- **Match Summary data** — One row per match (816 rows)

We answer **35+ analytical questions** covering:
- Season statistics | Toss strategy | Team performance
- Batting & bowling records | Venue analysis | Phase-wise analysis

---

## 📂 Dataset Description

### Dataset 1 — Ball-by-Ball (df1)

| Column | Description |
|---|---|
| id | Unique match ID |
| inning | Innings number (1–2 regular, 3–5 Super Over) |
| batting_team | Team currently batting |
| bowling_team | Team currently bowling |
| over | Over number (0–19 index) |
| ball | Ball number within the over |
| batsman | Batsman on strike |
| bowler | Bowler of that delivery |
| batsman_runs | Runs scored by batsman on that ball |
| extra_runs | Extra runs (wide, no-ball, etc.) |
| total_runs | Total runs on that delivery |
| dismissal_kind | How batsman got out (NaN = survived) |
| player_dismissed | Dismissed player's name |
| fielder | Fielder involved in dismissal |

### Dataset 2 — Match Summary (df2)

| Column | Description |
|---|---|
| id | Unique match ID |
| date | Match date (YYYY-MM-DD) |
| city | City where match was played |
| venue | Stadium name |
| team1 / team2 | Competing teams |
| toss_winner | Team that won the toss |
| toss_decision | bat or field |
| winner | Match winner |
| result | Result type: runs / wickets |
| result_margin | Winning margin |
| player_of_match | Best performer |
| umpire1 / umpire2 | On-field umpires |

---

## 🛠️ Technologies Used

```
Python 3.8+
├── NumPy       — np.where() for conditional column filling
├── Pandas      — Data loading, cleaning, groupby, filtering, aggregation
├── Matplotlib  — Bar charts, grouped charts, line plots
└── Seaborn     — Statistical visualizations
```

---

## 📁 Project Structure

```
IPL-EDA-2008-2020/
│
├── 📓 IPL_EDA_Asif.ipynb               ← Main Jupyter Notebook
├── 📄 README.md                         ← This file
├── 📊 IPL Ball-by-Ball 2008-2020.csv   ← Ball-by-ball dataset
└── 📊 IPL Matches 2008-2020.csv        ← Match summary dataset
```

---

## ❓ Key Questions Answered

### 📅 Season Analysis
| Q# | Question |
|---|---|
| Q1 | What was the count of matches played in each season? |
| Q2 | How many runs were scored in each season? |
| Q3 | What were the runs scored per match in different seasons? |
| Q28 | What is the count of fours hit in each season? |
| Q29 | What is the count of sixes hit in each season? |
| Q30 | What is the count of runs scored from boundaries each season? |
| Q31 | What is the run contribution from boundaries in each season? |

### 🎯 Toss & Strategy
| Q# | Question |
|---|---|
| Q5 | Which team has won the most tosses? |
| Q6 | What does the team decide after winning the toss? |
| Q7 | How does the toss decision vary across seasons? |
| Q8 | Does winning the toss imply winning the game? |
| Q9 | How many times does the chasing team win? |

### 🏟️ Team Performance
| Q# | Question |
|---|---|
| Q10 | Which teams won the IPL tournament each season? |
| Q11 | Which team has played the most matches? |
| Q12 | Which team has won the most matches? |
| Q13 | Which team has the highest winning percentage? |
| Q14 | Is there a lucky venue for each team? |
| Q15 | Innings-wise comparison between teams |
| Q16 | Which team scored 200+ the most times? |
| Q17 | Which team conceded 200+ the most times? |
| Q19 | Which is the biggest win by run margin? |

### 🏏 Batting Records
| Q# | Question |
|---|---|
| Q18 | Highest score by a team in a single innings? |
| Q20 | Who scored the most runs in IPL history? |
| Q20b | Which batsman faced the most balls? |
| Q22 | Who hit the most fours? |
| Q23 | Who hit the most sixes? |
| Q24 | Who has the highest strike rate? (min 200 balls) |

### 🎳 Bowling Records
| Q# | Question |
|---|---|
| Q25 | Who is the leading wicket-taker? |
| Q_E | What is the most common dismissal type? |

### 🏟️ Venue & Officials
| Q# | Question |
|---|---|
| Q4 | Who has umpired the most matches? |
| Q26 | Which stadium hosted the most matches? |
| Q27 | Who won the most Man of the Match awards? |

### ⚡ Phase-wise Analysis
| Q# | Question |
|---|---|
| Q32 | Which team scored most runs in first 6 overs (Powerplay)? |
| Q33 | Which team scored most runs in last 4 overs (Death Overs)? |
| Q34 | Which team has best run rate in first 6 overs? |
| Q35 | Which team has best run rate in last 4 overs? |

---

## 🧹 Data Preprocessing

### df1 Missing Values

| Column | Treatment |
|---|---|
| dismissal_kind | fillna('no_dismissal') |
| player_dismissed | fillna('no_player_dismissed') |
| fielder | fillna('no_fielder') |
| extras_type | fillna('no_extras_type') |
| bowling_team | fillna('no_bowling_team') |

### df2 Missing Values

| Column | Treatment |
|---|---|
| city (UAE venues) | np.where() conditional fill based on venue name |
| player_of_match | fillna('no_player_of_match') |
| winner | fillna('no_winner') |
| result | fillna('no_result') |
| eliminator | fillna('no_eliminator') |
| result_margin | fillna('no_result_margin') |
| method | fillna('no_method') |

---

## 🔑 Key Findings

| Topic | Finding |
|---|---|
| 🏆 Most IPL Titles | Mumbai Indians — 5 titles in 13 seasons |
| 🏏 Top Run Scorer | Virat Kohli |
| 💥 Most Sixes | Chris Gayle |
| 🎳 Most Wickets | SL Malinga |
| 🎖️ Most MOM Awards | AB de Villiers / Chris Gayle |
| 🏟️ Most Hosted Stadium | Wankhede / Eden Gardens |
| 🎯 Toss = Win? | Only ~51% — barely better than a coin flip! |
| 📊 Boundary Contribution | ~50–60% of all runs come from 4s and 6s |
| ❌ Most Common Dismissal | Caught (~52%) |
| ⚡ Best Strike Rate | Andre Russell (min. 200 balls) |

---

## ▶️ How to Run

### Option 1 — Google Colab (Recommended)
1. Upload both CSV files to Google Drive
2. Open `IPL_EDA_Asif.ipynb` in Colab
3. Update the file paths to your Drive location:
```python
df1 = pd.read_csv('/content/drive/MyDrive/IPL Ball-by-Ball 2008-2020.csv')
df2 = pd.read_csv('/content/drive/MyDrive/IPL Matches 2008-2020.csv')
```
4. Run All → Runtime → Run all

### Option 2 — Local Jupyter
```bash
git clone https://github.com/YOUR_USERNAME/IPL-EDA-2008-2020.git
cd IPL-EDA-2008-2020
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook IPL_EDA_Asif.ipynb
```

---

## 👤 Author

**Asif**
- Academic EDA Project — Data Science / Python Analytics
- Dataset: IPL 2008–2020 (Kaggle)

---

> ⭐ If you found this helpful, please star the repository!
