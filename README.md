# House price prediction

Linear regression on 545 houses with 12 features (area, rooms, storeys, parking, furnishing and so on).

| Check | Result |
| --- | --- |
| 164 held-out houses | R² 0.644, mean error 925,544, about 19 % of the average price |
| 5-fold cross-validation | R² 0.632 (folds from 0.494 to 0.712) |

The model explains about two thirds of the price differences. It has no location data, so it is an exercise and not a valuation tool.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook House_Price_Predictor.ipynb
```

The notebook also opens in Colab without uploading the data.
