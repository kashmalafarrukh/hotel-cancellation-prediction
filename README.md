README.md

# Hotel Booking Cancellation Prediction (MGT388 Deep Learning)

## Problem
Predict whether a hotel booking will be cancelled, so the hotel can manage overbooking and target risky bookings.

## Dataset
Hotel Booking Demand (119,390 bookings, two hotels in Portugal).
Source: Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41-49.
Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

## Method
- Removed leaking columns (reservation_status, reservation_status_date)
- Train/validation/test split (70/15/15), stratified
- One-hot encoding and scaling (fit on training data only)
- Baselines: Logistic Regression, Random Forest
- Neural network (Keras MLP) with dropout, L2, early stopping, class weights
- Experiments: Adam vs SGD, L2, Swish activation, learning rate schedule
- Hyperparameter tuning with Keras Tuner

## Results (test set)
| Model | Accuracy | F1 (Cancelled) |
|---|---|---|
| Logistic Regression | 0.828 | 0.781 |
| Random Forest | 0.890 | 0.844 |
| Tuned Neural Network | 0.878 | 0.840 |

## How to run
1. Download the dataset from the Kaggle link and put hotel_bookings.csv in a folder called data
2. pip install -r requirements.txt
3. Open the notebook and run all cells in order

## Files
- Final project.ipynb: full code
- hotel_cancellation_model.keras: trained model
- requirements.txt: libraries

## Team
[Kashmala farrukh  SP24-BBD-072
Iqra Mubeen   FA23-BBD-060
Mahnoor Riasat  SP24-BBD-078]
