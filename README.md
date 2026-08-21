# Adult Salary Analysis

Exploratory data analysis of the **Adult / Census Income** dataset, examining how factors like age, education, workclass, and gender relate to whether a person earns more or less than $50K a year.

## Dataset

- **File:** `adult.csv`
- **Rows / Columns:** 48,842 rows × 15 columns
- **Columns:** `age`, `workclass`, `fnlwgt`, `education`, `educational-num`, `marital-status`, `occupation`, `relationship`, `race`, `gender`, `capital-gain`, `capital-loss`, `hours-per-week`, `native-country`, `income`

> Note: The `adult.csv` file itself is not included in this repo — download it from a source such as the [UCI Machine Learning Repository (Adult dataset)](https://archive.ics.uci.edu/dataset/2/adult) and place it in the project root before running the notebook.

## What the notebook does

**1. Data Inspection**
- Preview rows (`head`, `tail`), check shape, dtypes, and a random sample

**2. Data Cleaning**
- Replace `'?'` placeholder values with `NaN`
- Drop rows with missing values, and drop duplicate rows
- Drop low-value columns: `educational-num`, `capital-gain`, `capital-loss`
- Summary statistics via `describe()`

**3. Univariate Analysis**
- Distribution of `age` (histogram, count of people aged 17–48)
- Distribution of `workclass`
- Count of people holding a Bachelor's or Master's degree

**4. Bivariate Analysis**
- Relationship between `age` and `income` (boxplots)
- Encode `income` as binary (`<=50K` → 0, `>50K` → 1)
- Average income by `workclass` (which workclass earns the most)
- Average income by `gender` (who has a better chance of earning >$50K)
- Convert `workclass` to a categorical dtype

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:
```bash
pip install pandas numpy matplotlib seaborn
```

## Usage

1. Place `adult.csv` in the project root
2. Open `Adult_Salary_Analysis_Project_04.ipynb` in Jupyter
3. Run all cells

## License

Feel free to use and adapt this project for learning purposes.
