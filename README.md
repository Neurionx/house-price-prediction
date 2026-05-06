# House Price Prediction

This project predicts house prices using property features such as area, bedrooms, bathrooms, stories, parking, furnishing status, and housing amenities.

## Dataset

This project uses the Housing Price Data dataset, which contains 545 housing records with features such as area, bedrooms, bathrooms, stories, main road access, guest room, basement, hot water heating, air conditioning, parking, preferred area, furnishing status, and price.

Dataset source: "Housing Price Data" by Saurabh Badole on Kaggle.

Dataset license: Creative Commons Attribution-NonCommercial-ShareAlike 3.0 IGO (CC BY-NC-SA 3.0 IGO)

License link: https://creativecommons.org/licenses/by-nc-sa/3.0/igo/

I used this dataset for educational and non-commercial purposes as part of an intro data science project. I cleaned and processed the dataset for modeling, but I did not create the original dataset.

## Models Used

- Dummy Baseline
- Linear Regression
- Ridge Regression
- Random Forest Regressor

## Metrics Used

- MAE
- RMSE
- R²

## Results

Linear Regression performed the best in this run, with an R² score of about 0.653. Ridge Regression performed similarly, while Random Forest performed slightly worse. All real models performed much better than the dummy baseline.

## Project Files

- `housing-price-prediction.ipynb`: Main notebook with data cleaning, EDA, preprocessing, model training, evaluation, feature importance, and error analysis.
- `Housing_Price_Data.csv`: Dataset used for the project.
- `figures/`: Saved charts from the notebook.
- `results/`: Saved model results, feature importance, and prediction errors.
- `requirements.txt`: Python packages needed to run the notebook.

## How to Run

1. Install the required packages:

```bash
pip install -r requirements.txt