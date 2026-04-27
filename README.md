# 🚗 Uber Drives — Exploratory Data Analysis (EDA)

A Python-based exploratory data analysis of a real-world Uber drives dataset, covering data quality assessment, cleaning, feature engineering, and visual insights into trip patterns by category, purpose, distance, and time.

---

## 📁 Dataset

**File:** `Uber_drives.csv`  
**Raw shape:** 1,156 rows × 7 columns  
**Final clean shape:** 1,150 rows × 13 columns (after deduplication, filtering, and feature engineering)

### Original Columns

| Column | Description |
|---|---|
| `START_DATE*` | Trip start datetime |
| `END_DATE*` | Trip end datetime |
| `CATEGORY*` | Trip category (Business / Personal) |
| `START*` | Starting location |
| `STOP*` | Ending location |
| `MILES*` | Distance traveled (miles) |
| `PURPOSE*` | Trip purpose (e.g., Meeting, Errand, Customer Visit) |

---

## 🔧 Tools & Libraries

- **Python 3.8**
- `pandas` — data manipulation
- `numpy` — numerical operations
- `matplotlib` — plotting
- `seaborn` — statistical visualizations

---

## 📋 Notebook Structure

### Step 1 — Import & Initial Quality Check
- Loaded the dataset and inspected shape, dtypes, and null counts using `.info()`, `.describe()`, and `.shape`
- Checked for duplicate rows
- Identified null values (notably ~44% missing in `PURPOSE*`)
- Reviewed data types and column naming inconsistencies

### Step 2 — Data Cleaning & Wrangling
- Removed a spurious "Totals" summary row injected by the CSV export
- Dropped exact duplicate rows
- Renamed columns to clean, readable names (removed asterisks):
  - e.g., `MILES*` → `Miles`, `START_DATE*` → `Start_Date`
- Cast `Miles` to integer; parsed `Start_Date` and `End_Date` as datetime
- Extracted new time features: `Month`, `Day` (day name), `Start_Time`, `End_Time`
- Filled missing values in `Purpose` and `Category` with `'Unknown'`

### Step 3 — Outlier Identification
- Computed trip `Duration` (timedelta) and `Duration_Time` (seconds)
- Excluded zero-duration trips (likely data entry errors), reducing records from 1,154 → 1,150

### Step 4 — Exploratory Analysis & Visualizations

| Analysis | Chart Type |
|---|---|
| Miles vs. Duration correlation | Pearson coefficient + scatter plot |
| Miles distribution & skewness | Histogram |
| Outlier detection | Boxplots (Miles, Duration_Time) |
| Trip count by day of week | Bar chart |
| Trip count by month | Bar chart |
| Trip count by purpose | Bar chart |
| Total miles by category (Business vs Personal) | Bar chart |

---

## 📊 Key Findings

### Miles
- **Mean:** ~10.09 miles | **Median:** 6.00 miles
- **Range:** 0 – 310 miles | **Std Dev:** ~21.56 miles
- **IQR:** 2 – 10 miles (25th–75th percentile)
- Distribution is **right-skewed** — the mean exceeds the median, driven by a small number of long-distance trips

### Duration
- **Mean:** ~1,399 seconds (~23 min) | **Median:** 990 seconds (~16.5 min)
- **Range:** 60 s – 20,160 s (~5.6 hours) | **Std Dev:** ~1,641 seconds
- Also **right-skewed**, with a minority of very long trips pulling the mean up

### Miles ↔ Duration Relationship
- Pearson correlation: **~0.847** — strong positive relationship between distance and trip duration

---

## ⚠️ Notes
- The outlier capping cell (1st/99th percentile imputation with median replacement) was drafted but not fully executed in this version of the notebook — the `df=df.` line is incomplete.
- Column names `START*` and `STOP*` were not renamed in the final cleaned DataFrame (renaming was only applied to the five columns specified in the `rename()` call).

---

## 🚀 How to Run

1. Clone or download this repository
2. Place `Uber_drives.csv` in the expected path (or update the `pd.read_csv()` path in the notebook)
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
4. Launch the notebook:
   ```bash
   jupyter notebook UBER-EDA.ipynb
   ```

---

## 👤 Author

**Rana Ghazzi**  
[LinkedIn](https://www.linkedin.com/in/rana-ghazzi-2b0020197/) | [Portfolio](https://ranaghazzi.com) | [Tableau Public](https://public.tableau.com/app/profile/rana8424/vizzes)
