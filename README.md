## How to run

This project is designed to be run on Google Colab.

- Open code.ipynb in Colab
- Load train and test datasets
- Run all cells from top to bottom
- Save your submission CSV
- Upload to https://www.kaggle.com/competitions/dsba-m-2-challenge-purchase-prediction.
- No local installation required

# Prediction_Purchase_Kaggle_Challenge (team Pizza & Falafel #1st place)
In this project we work on the DSBA M2 Kaggle challenge “Purchase Prediction”. The goal is to predict whether a user will make a purchase during an online shopping session. The target column “Purchase” is 1 if the user buys and 0 otherwise. The competition is evaluated with the F1-score on a hidden test set, which balances precision and recall. This fits the business problem: we want to identify as many true buyers as possible while avoiding too many false positives that waste marketing budget. We use “train dataset M2 with id.csv” with 13,731 rows and 22 columns (including“id” and “Purchase”) and “test dataset M2 with id.csv” with 6,269 rows and the same features except the target. The positive class is about 35% of the training data, so the dataset is moderately unbalanced. The features describe user profile (“Age”, “Gender”, “Socioeconomic Status Score”), behaviour (“Reviews Read”, “Items In Cart”, “Engagement Score”), product and offer (“Price”, “Discount”, “Category”), and context (“Time of Day”, “Device Type”, “Payment Method”, “Referral Source”, “Session ID”, “Day”, “Campaign Period”), as well as some pre-computed attributes (“AB Bucket”, “Price Sine”, “PM RS Combo”).
I build simple, intuitive features, compare several models from the lectures (logistic regression, k-nearest neighbours, decision trees, random forests, boosting, SVMs), and then tune a gradient-boosted tree model (LightGBM) with class-imbalance handling and threshold optimisation. My best Kaggle submission reaches an F1-score of 0.75881
