**Experiment 1: EDA in IPL Dataset**

**Aim:**

To perform Exploratory Data Analysis (EDA) on the IPL matches dataset and derive insights about matches per season, winning teams, toss decisions, and top venues.

**Algorithm / Procedure:**

**1.Import Libraries**

  Import pandas for data handling.
  Import matplotlib and seaborn for visualization.
  
**2.Load Dataset**

  Use pd.read_csv() to load the IPL matches dataset.
  Check dataset shape using .shape.
  View first 5 rows using .head().
  
**3.Matches per Season (Univariate Analysis)**

  Group data by season and count matches.
  Plot a bar chart to visualize growth/decline in matches.
  
**4.Top Winning Teams (Univariate Analysis)**

  Use value_counts() on the winner column.
  Plot top 5 winning teams in a bar chart.
  
**5.Toss Decisions (Univariate Analysis)**

  Count toss decision preferences (bat vs field).
  Plot results using a bar chart.
  
**6.Top Venues (Univariate Analysis)**

  Count matches per venue.
  Display top 5 venues with a horizontal bar chart.
  
**7.Draw Insights**

  Observe patterns in toss decisions.
  Identify teams with consistent winning trends.

**Program**

Q1. DATASET UNDERSTANDING
```
print("Rows:", df.shape[0])
print("Columns:", df.shape[1])
print(df.head())
```
Q2. COLUMNS AND DATA TYPES
```
print(df.dtypes)
```
Q4. DATA CLEANING
```
print("Missing values:")
print(df.isnull().sum()[df.isnull().sum() > 0])
print("Duplicate records before cleaning:", df.duplicated().sum())

df["city"] = df["city"].fillna("Unknown")
df = df.drop_duplicates().copy()

print("Missing city values after cleaning:", df["city"].isnull().sum())
print("Duplicate records after cleaning:", df.duplicated().sum())
```
Q5. SEASON ANALYSIS
```
season_matches = df.groupby("season").size()
print(season_matches)
print("Season with most matches:", season_matches.idxmax())
print("Highest number of matches:", season_matches.max())
```
Q6. TOP 5 WINNING TEAMS
```
team_wins = (
    df.dropna(subset=["winner"])
      .groupby("winner")
      .size()

      .sort_values(ascending=False)
)
print(team_wins.head(5))
```
Q7. CSK MATCHES
```
csk = df[df["winner"] == "Chennai Super Kings"]
print(csk[["season", "team1", "team2", "winner"]].head(10))
print("Total CSK wins:", len(csk))
```
Q8. TOSS DECISION ANALYSIS
```
toss_count = df["toss_decision"].value_counts()
toss_percent = df["toss_decision"].value_counts(normalize=True) * 100
print("Frequency:")
print(toss_count)
print("Percentage:")
print(toss_percent.round(2))
print("Most preferred:", toss_count.idxmax())
```
Q9. SEASON-WISE TOSS ANALYSIS
```
toss_season = pd.crosstab(df["season"], df["toss_decision"])
print(toss_season)
print("Most preferred decision by season:")
print(toss_season.idxmax(axis=1))
```
Q10. TOP 5 VENUES
```
venues = df.groupby("venue").size().sort_values(ascending=False)
print(venues.head(5))
```
Q11. WINNING MARGIN ANALYSIS
```
margin_df = df.dropna(subset=["result_margin"])
largest = margin_df.loc[margin_df["result_margin"].idxmax()]
print("Largest winning margin:", largest["result_margin"])
print(largest[[
    "season", "team1", "team2", "winner",
    "result", "result_margin"
]])

print("\nTop 10 winning margins:")
print(
    margin_df.sort_values("result_margin", ascending=False)
    [["season", "team1", "team2", "winner", "result_margin"]]
    .head(10).to_string(index=False)
)
```
Q12. MATCH RESULT ANALYSIS
```
print(df["result"].value_counts())
```
Q13. DATETIME CONVERSION
```
print("Before conversion:", df["date"].dtype)
df["date"] = pd.to_datetime(df["date"], errors="coerce")
print("After conversion:", df["date"].dtype)
```
Q14. YEAR EXTRACTION
```
df["year"] = df["date"].dt.year
print(df[["date", "year"]].head(10).to_string(index=False))
```

**Output**

<img width="610" height="656" alt="image" src="https://github.com/user-attachments/assets/69755569-436d-4545-ba11-16ebdc1d8b13" />

<img width="242" height="398" alt="image" src="https://github.com/user-attachments/assets/7b5d9c97-43ca-4b5e-ab2c-74edb3b30857" />

<img width="312" height="237" alt="image" src="https://github.com/user-attachments/assets/7b806ec4-cbe0-4e3a-bc8a-54656d0f6b33" />

<img width="273" height="412" alt="image" src="https://github.com/user-attachments/assets/7516c351-126b-4733-9fde-86ad9f81415e" />

<img width="306" height="155" alt="image" src="https://github.com/user-attachments/assets/68ce8b79-57d9-439e-aa71-3e2217a88160" />

<img width="583" height="447" alt="image" src="https://github.com/user-attachments/assets/e9ae2999-281d-4466-ac7c-6710b7ec48be" />

<img width="297" height="227" alt="image" src="https://github.com/user-attachments/assets/c7ce9b68-36f3-4c68-a578-ed937e6c2814" />

<img width="323" height="712" alt="image" src="https://github.com/user-attachments/assets/f071a75a-06b1-47d0-b939-1e328be772cb" />

<img width="435" height="162" alt="image" src="https://github.com/user-attachments/assets/473f9598-b35b-4231-bfdc-396a689b2e50" />

<img width="876" height="402" alt="image" src="https://github.com/user-attachments/assets/c6386563-c833-4232-825d-7096972da0ee" />

<img width="248" height="131" alt="image" src="https://github.com/user-attachments/assets/83d6b6a8-397c-469a-ae8e-b590619261ec" />

<img width="280" height="60" alt="image" src="https://github.com/user-attachments/assets/6031bd32-0446-4822-86e0-ef2203f3d4ca" />

<img width="205" height="232" alt="image" src="https://github.com/user-attachments/assets/07c65f07-4a77-4e2e-a259-4240e214f545" />

<img width="476" height="112" alt="image" src="https://github.com/user-attachments/assets/28c4da20-85ae-479c-a37e-70f167742965" />



** Result**
  This experiment is executed successfully
