# MSCS_634_Lab_2

## Purpose

This lab explores K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) classifiers using the Wine Dataset from `sklearn`. The goal is to evaluate how different `k` and radius values affect classification accuracy and to compare the behavior of the two nearest-neighbor methods.

## Key Insights

- KNN was tested with `k` values of 1, 5, 11, 15, and 21.
- Radius Neighbors was tested with radius values of 350, 400, 450, 500, 550, and 600.
- The best KNN result occurred at `k = 1`, with an accuracy of 0.7778.
- The best RNN result occurred at radius 350, with an accuracy of 0.7222.
- KNN performed better overall for this train/test split because using a fixed number of close neighbors produced more accurate local classifications.
- RNN accuracy stayed mostly flat as the radius increased, suggesting that larger radius values created broad neighborhoods that were less useful for separating the wine classes.

## Challenges and Decisions

One important decision was to use a stratified 80/20 train-test split with `random_state=42`. Stratification helps preserve the class distribution in both training and testing sets, while the fixed random state makes the results reproducible. The Radius Neighbors model used `outlier_label="most_frequent"` to avoid errors if a test sample had no neighbors within a selected radius.
