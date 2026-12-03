# CodeAlpha_EDA_Iris

CodeAlpha Data Science internship, Task 1. Exploratory data analysis on the Iris dataset.

## Files

```
CodeAlpha_EDA_Iris/
├── Untitled2.ipynb - Colab.html   # the Colab notebook, exported as HTML
├── iris.csv                       # dataset, 150 rows, 5 columns
├── README.md
└── screenshots/
    ├── pairplot.png
    ├── heatmap.png
    ├── histogram.png
    └── species_count.png
```

The html file is the notebook export, unchanged. Open it in a browser and the code plus outputs are all there.

## About the data

iris.csv has 150 rows and 5 columns: sepal_length, sepal_width, petal_length, petal_width and species. 50 rows each for setosa, versicolor and virginica. No missing values, no duplicates.

## What the plots show

- histogram.png: petal length and petal width are the features that split the species. Setosa sits on its own at the low end.
- pairplot.png: petal length vs petal width separates setosa cleanly from the other two.
- heatmap.png: petal length and petal width correlate at 0.96. Sepal width is the weak one, -0.43 against petal length.
- species_count.png: 50 samples per species, so the classes are balanced.

## Note

The notebook reads `iris.csv` from the same folder, so keep both together if you re run it in Colab.
