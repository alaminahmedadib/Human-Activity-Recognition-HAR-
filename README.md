# Human Activity Recognition (HAR) Using Smartphone Sensors

## Project Overview
This project implements **Human Activity Recognition (HAR)** using data collected from smartphone sensors (accelerometer and gyroscope). The goal is to classify six physical activities:  

- Walking  
- Walking Upstairs  
- Walking Downstairs  
- Sitting  
- Standing  
- Laying  

We applied **data pre-processing, feature scaling, exploratory data analysis (EDA), and machine learning models** including Random Forest and a simple Neural Network (MLP). The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## Dataset
The dataset used in this project is publicly available on Kaggle:  
Dataset link:https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones/data

- `train.csv` → Training dataset with features and activity labels  
- `test.csv` → Testing dataset with features and activity labels  

## Project Structure
- `QL1_Data_Preparation_EDA.ipynb` → Data loading, pre-processing, and exploratory analysis  
- `QL2_Model_Training_Evaluation.ipynb` → Random Forest and Neural Network training, performance evaluation  
- `QL3_Viva_Voce_Presentation.pdf` → Script/notes for demonstration  
- `README.md` → Project overview and dataset link

## Requirements
- Python 3.x  
- Libraries: pandas, numpy, scikit-learn, tensorflow/keras, matplotlib, seaborn  

## Instructions
1. Download the dataset from Kaggle using the link above.  
2. Place `train.csv` and `test.csv` in the project folder.  
3. Open the Jupyter notebooks to run the analysis and model training steps.  
4. Follow QL3 script for demonstration or viva preparation.
