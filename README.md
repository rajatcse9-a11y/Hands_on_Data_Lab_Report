# Hands-On Data Lab Implementation

Yuva Intern task: set up a working data analysis environment and complete practical exercises in **data manipulation, visualization and basic analysis**.

**Author:** Rajat ([GitHub](https://github.com/rajatmaurya) | [LinkedIn](https://linkedin.com/in/rajatmaurya) | [Kaggle](https://kaggle.com/rajatmaurya))

## Files

| File | Description |
|---|---|
| `Hands_On_Data_Lab.ipynb` | Notebook with setup check, cleaning, manipulation, charts and analysis |
| `Hands_On_Data_Lab_Report.docx` | Written report with code, outputs and charts |

## Environment setup

```bash
python -m venv ds-lab
source ds-lab/bin/activate          # Windows: ds-lab\Scripts\activate
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook Hands_On_Data_Lab.ipynb
```

Or upload the notebook to [Google Colab](https://colab.research.google.com) and use **Runtime > Run all**.

## What is covered

1. **Setup check**: library versions printed and verified
2. **Dataset**: reproducible synthetic retail data (500 orders + 100 customers, fixed seed), with missing values and duplicates added on purpose
3. **Cleaning**: duplicates removed, missing discounts filled with the mode, dtype conversion
4. **Manipulation**: feature engineering, filtering, sorting, `groupby`, `pivot_table`, `merge`, binning with `pd.cut`
5. **Visualization**: line chart, bar chart, histogram, boxplot, heatmap
6. **Analysis**: descriptive statistics, correlation, one-way ANOVA, simple linear regression

## Key findings

- Total revenue is about 200,179 across 500 orders (average order value about 400).
- Electronics is the top category and South is the top region.
- Revenue is right-skewed (mean 400 vs median 166), so the median is a better "typical order" measure.
- Unit price strongly drives revenue (r = 0.836, R² = 0.70).
- ANOVA shows a significant difference in average order value across regions (p = 0.025).

The dataset is synthetic, so the findings demonstrate the techniques and are not real-world conclusions.

## Tech stack

Python 3 | NumPy | Pandas | Matplotlib | SciPy | Jupyter
