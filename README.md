# NYC Public School SAT Performance Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.4%2B-yellowgreen.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An exploratory data analysis project investigating SAT performance across New York City public high schools. This analysis answers three key questions about NYC public school SAT performance using pandas for data manipulation and statistical analysis.

## 📋 Project Overview

Every year, American high school students take SATs—standardized tests measuring literacy, numeracy, and writing skills across three sections (reading, math, and writing), each with a maximum score of 800 points. These tests play a pivotal role in college admissions.

This project analyzes the `schools.csv` dataset containing SAT performance data for NYC public high schools to answer:

1. **Best Math Schools**: Which NYC schools have the best math results (≥80% of max 800)?
2. **Top 10 Combined SAT**: What are the top 10 performing schools based on combined SAT scores?
3. **Borough Variability**: Which single borough has the largest standard deviation in combined SAT scores?

## 📁 Repository Structure

```
Exploring NYC Public School Test Result Scores/
├── schools.csv          # Raw dataset with SAT scores by school
├── schoolbus.jpg        # Project banner image (Unsplash)
├── notebook.ipynb       # Jupyter notebook with complete analysis
└── README.md            # This file
```

## 📊 Dataset Description

**Source**: `schools.csv`  
**Records**: ~365 NYC public high schools  
**Columns**:

| Column | Type | Description |
|--------|------|-------------|
| `school_name` | string | Name of the high school |
| `borough` | string | NYC borough (Manhattan, Bronx, Brooklyn, Queens, Staten Island) |
| `building_code` | string | Building identifier code |
| `average_math` | integer | Average SAT Math score (max 800) |
| `average_reading` | integer | Average SAT Reading score (max 800) |
| `average_writing` | integer | Average SAT Writing score (max 800) |
| `percent_tested` | float | Percentage of students who took the SAT (some missing values) |

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- pandas 1.4+

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd "Exploring NYC Public School Test Result Scores"

# Install dependencies
pip install pandas jupyter

# Launch Jupyter
jupyter notebook notebook.ipynb
```

### Quick Start (Python Script)

```python
import pandas as pd

# Load data
schools = pd.read_csv("schools.csv")

# View first 5 rows
print(schools.head())
```

## 🔍 Key Findings

### 1. Best Math Schools (≥640/800)
Top schools achieving at least 80% of the maximum math score (640+):

| Rank | School | Average Math |
|------|--------|--------------|
| 1 | Stuyvesant High School | 754 |
| 2 | Bronx High School of Science | 714 |
| 3 | Staten Island Technical High School | 711 |
| 4 | Queens High School for the Sciences at York College | 701 |
| 5 | High School for Mathematics, Science, and Engineering at City College | 683 |
| ... | ... | ... |

**Total**: 10 schools meet the 80% threshold.

### 2. Top 10 Schools by Combined SAT Score

| Rank | School | Total SAT (Math + Reading + Writing) |
|------|--------|--------------------------------------|
| 1 | Stuyvesant High School | 2144 |
| 2 | Bronx High School of Science | 2041 |
| 3 | Staten Island Technical High School | 2041 |
| 4 | High School of American Studies at Lehman College | 2013 |
| 5 | Townsend Harris High School | 1981 |
| 6 | Queens High School for the Sciences at York College | 1947 |
| 7 | Bard High School Early College | 1914 |
| 8 | Brooklyn Technical High School | 1896 |
| 9 | Eleanor Roosevelt High School | 1889 |
| 10 | High School for Mathematics, Science, and Engineering at City College | 1889 |

*Note: Specialized high schools dominate the top rankings.*

### 3. Borough with Largest SAT Score Variability

| Borough | Number of Schools | Average SAT | Std Deviation |
|---------|-------------------|-------------|---------------|
| **Manhattan** | 89 | 1340.13 | **230.29** |

**Manhattan** has the largest standard deviation (230.29), indicating the widest disparity in SAT performance across its schools. This reflects Manhattan's mix of elite specialized schools and lower-performing schools.

## 📈 Visualizations

The notebook includes analysis outputs displayed as formatted pandas DataFrames. To add visualizations, consider:

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Example: Borough SAT distribution
sns.boxplot(data=schools, x="borough", y="total_SAT")
plt.title("SAT Score Distribution by Borough")
plt.show()
```

## 🛠️ Technical Details

### Analysis Steps

1. **Data Loading**: Read CSV with pandas
2. **Data Cleaning**: Handle missing `percent_tested` values
3. **Feature Engineering**: Create `total_SAT` column (sum of three sections)
4. **Analysis**:
   - Filter schools with math ≥ 640 (80% of 800)
   - Rank by combined SAT score
   - Group by borough, compute statistics (count, mean, std)
5. **Output**: Formatted DataFrames for each question

### Code Snippets

**Question 1: Best Math Schools**
```python
math_threshold = 0.8 * 800  # 640
best_math_schools = (
    schools.loc[schools["average_math"] >= math_threshold, ["school_name", "average_math"]]
    .sort_values("average_math", ascending=False)
)
```

**Question 2: Top 10 Combined SAT**
```python
schools["total_SAT"] = schools["average_math"] + schools["average_reading"] + schools["average_writing"]
top_10_schools = schools[["school_name", "total_SAT"]].sort_values("total_SAT", ascending=False).head(10)
```

**Question 3: Borough Variability**
```python
borough_stats = schools.groupby("borough")["total_SAT"].agg(
    num_schools="count",
    average_SAT="mean",
    std_SAT="std"
).reset_index()

largest_std_dev = borough_stats.loc[[borough_stats["std_SAT"].idxmax()]].round(2)
```

## 📝 Requirements

```
pandas>=1.4.0
jupyter>=1.0.0
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/analysis-enhancement`)
3. Commit changes (`git commit -am 'Add visualization for borough comparison'`)
4. Push to branch (`git push origin feature/analysis-enhancement`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Data Source**: NYC Open Data / Educational datasets
- **Image**: Photo by [Jannis Lucas](https://unsplash.com/@jannis_lucas) on [Unsplash](https://unsplash.com)
- **Inspiration**: DataCamp "Exploring NYC Public School Test Result Scores" project

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

*Last updated: December 2026*