# Smart Personal Expense Analyzer

## Overview of the project
The Smart Personal Expense Analyzer is a Python-based data analysis project that analyzes personal expenses to identify spending patterns, compare categories, and understand daily spending behavior.

This project was built to practice data analysis and visualization using Python libraries.

## Objectives
- Calculate total, average, and median expenses.
- Analyze spending across different categories.
- Compare spending by payment method.
- Identify the largest transactions and potential unusual expenses.
- Visualize spending patterns using charts.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structures

```text
smart-personal-expense-analyzer/
├── data/
│   └── expenses.csv
├── notebooks/
│   └── expense_analysis.ipynb
├── visuals/
├── README.md
└── requirements.txt
```

## Analysis Performed
- Dataset inspection and data quality checks
- Summary statistics
- Category-wise expense analysis
- Payment method analysis
- Daily expense trends
- Histograms and box plots
- Identification of potential unusual expenses

## Visualizations
The project uses Matplotlib and Seaborn to create charts that help explain expense distributions, category-wise spending, and spending patterns.

## Dataset
The project uses a sample CSV dataset containing transaction dates, categories, descriptions, amounts, and payment methods.

The sample data is illustrative and should not be interpreted as actual personal financial records.

## How to Run

1. Clone this repository.
2. Open the project folder in VS Code.
3. Install the required libraries:

   ```bash
   python3 -m pip install -r requirements.txt
   ```

4. Open `notebooks/expense_analysis.ipynb` in Jupyter Notebook.
5. Run the notebook cells in order.

## Limitations
- The dataset contains only a limited number of sample transactions.
- The data covers a short period and may not represent long-term spending behavior.
- Unusual expenses are statistical flags, not necessarily errors or unnecessary purchases.

## Future Improvements
- Add monthly and yearly spending comparisons.
- Introduce user-defined budgets and budget alerts.
- Build an interactive dashboard using Streamlit.
- Analyze larger, more realistic expense datasets.

## Learning Outcomes
This project demonstrates practical use of Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, exploratory data analysis, statistical summaries, and visualization.
