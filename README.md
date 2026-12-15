# InternCircle Project 02: Tips Data Visualization

This beginner-friendly project explores the Tips dataset with a histogram, box plot, bar chart, scatter plot, annotated correlation heatmap, and a 2x2 dashboard. It also calculates tip percentage to compare tip amounts with bill size.

## My Four Questions

1. How are bills distributed?
2. Do tips differ by day?
3. Does a bigger bill mean a bigger tip?
4. Which numbers move together?

## Dashboard

![2x2 dashboard of the Tips dataset charts](charts/tips_dashboard.png)

## Findings

- **Q1:** The middle half of bills is **$13.35 to $24.13**; the median bill is **$17.80**.
- **Q2:** Average tips range from **$2.73 on Friday (19 meals)** to **$3.26 on Sunday (76 meals)**. Mean tip rates range from **15.3% on Saturday** to **17.0% on Friday**.
- **Q3:** Total bill and tip have a positive correlation of **0.68**. The mean tip rate is **16.1%**, and bill versus tip-rate correlation is **-0.34**. This suggests larger bills tend to have larger tips, while tip percentage does not rise with bill size in this sample.
- **Q4:** The strongest numeric relationship is between `total_bill` and `tip`, with correlation **0.68**.

The dataset has 244 meals from one restaurant. Correlation describes a relationship and does not show causation.

## Tools Used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter, and nbconvert.

## How to Run

From this folder, install the listed packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook tips_visualization.ipynb
```

Seaborn loads the sample data with `sns.load_dataset("tips")`. An included local cache lets the notebook run in environments where the sample has already been downloaded.

## Files

- `tips_visualization.ipynb` — executed notebook with notes, code, and chart outputs.
- `tips_visualization.html` — HTML export of the notebook.
- `charts/tips_histogram.png` — total bill histogram.
- `charts/tips_by_day_boxplot.png` — tip by day box plot.
- `charts/tips_average_by_day.png` — average tip by day bar chart.
- `charts/tips_bill_scatter.png` — bill and tip scatter plot.
- `charts/tips_correlation_heatmap.png` — annotated correlation heatmap.
- `charts/tips_dashboard.png` — 2x2 chart dashboard.
- `charts/.seaborn-data/tips.csv` — local cache used by Seaborn's sample-data loader.
- `requirements.txt` — Python package list.
- `.gitignore` — common generated-file exclusions.
- `README.md` — project overview, results, and run instructions.
