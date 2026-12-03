# Principles in ML Workshop

Materials for an introductory machine learning workshop.

The exercise is a small linear regression problem: predict Walmart's stock price from the number of cars in its parking lot, then use the prediction to decide whether to buy or short. It is a teaching exercise, not trading advice.

## Files

| File | What it is |
|---|---|
| `Starter_Code.ipynb` | The starting point, with four TODOs to fill in during the workshop |
| `Final_Code.ipynb` | The finished solution, with a comment on every line |
| `Basic_Data.csv` | 15 days of example data, used first |
| `Larger_Data.csv` | 100 days of example data, used later in the workshop |
| `Clustered_Data.csv` | A second 100-day dataset, also used later in the workshop |

Every CSV has the same three columns: `Date`, `Car_Count` and `Stock_Price`.

## The four TODOs

1. Fit a `LinearRegression` model with `Car_Count` as the input and `Stock_Price` as the target.
2. Predict the next day's stock price from an estimated car count. The solution uses the average car count.
3. Get the latest stock price from the data.
4. Compare the two and print a decision: buy if the predicted price is higher, short if it is lower.

## How to run it

You need Python with these packages:

```bash
pip install gdown pandas matplotlib scikit-learn numpy
```

A few things to know before you start:

- The two code files are saved as plain Python text, so they will not open as notebooks on GitHub or in Jupyter. Copy the code into a new notebook, for example on Google Colab, one block per cell.
- The code downloads its dataset from Google Drive with `gdown`. The same CSV files are in this repository, so you can skip the download and point `path` at a local file instead.
- In `Final_Code.ipynb` all three datasets are commented out. Uncomment one `url` and `path` pair in the "Load dataset" block before running.
