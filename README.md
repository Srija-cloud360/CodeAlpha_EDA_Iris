# CodeAlpha_EDA_Iris

Exploratory Data Analysis on the Iris dataset. CodeAlpha Data Science internship.

## Files

```
CodeAlpha_EDA_Iris/
├── EDA_Iris.ipynb          # analysis notebook
├── Iris.csv                # dataset, 150 rows, 5 columns
├── Project_Report.docx     # written report
├── README.md
├── screenshots/
│   ├── countplot.png
│   ├── pairplot.png
│   ├── heatmap.png
│   ├── boxplot.png
│   └── histogram.png
└── archive/
    └── Untitled2.ipynb - Colab.html
```

## About the data

150 rows, 5 columns: sepal_length, sepal_width, petal_length, petal_width and species. 50 rows each for setosa, versicolor and virginica. No missing values, no duplicates.

## What the analysis covers

- shape, data types, missing values and summary statistics
- species count plot, the classes are balanced
- histograms of the four measurements
- pair plot, setosa separates cleanly
- correlation heatmap, petal length and petal width sit at 0.96
- box plots, a few outliers in sepal width

## Key findings

Petal length and petal width are the features that separate the species. Iris-setosa is clearly distinguishable, versicolor and virginica overlap slightly, and sepal width is the weakest feature at -0.43 against petal length.

## Run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook EDA_Iris.ipynb
```

The notebook writes each figure to `screenshots/`. It reads `Iris.csv` from the same folder, so keep the two together.

## Note

`archive/Untitled2.ipynb - Colab.html` is the original Colab export of the first pass at this analysis, kept unchanged.
