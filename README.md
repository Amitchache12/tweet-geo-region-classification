# tweet-geo-region-classification
Classify tweet locations by geographical region using KNN, exploratory data analysis, and machine learning model comparison.
# Tweet Geographical Region Classification

This project uses latitude and longitude to predict a tweet’s geographical region. It focuses on K-Nearest Neighbors (KNN) and compares its performance with other classification models.

## Project workflow

- Clean the dataset by removing missing values and duplicates.
- Explore tweet locations using scatter plots, density plots, and region-wise charts.
- Scale coordinates and train a KNN classifier.
- Tune KNN with GridSearchCV and evaluate predictions using a confusion matrix and classification report.
- Save the trained model and scaler for reuse.

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, and Scikit-learn.

## Run locally

1. Install the dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn plotly scikit-learn jupyter
   ```
2. Place `twitter_geospatial_dataset.csv` in the project folder.
3. Open the notebook in Jupyter and run the cells in order.
