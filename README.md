# Spam Email Detection using Machine Learning

## Project Overview

This project implements a Spam Email Detection System using Machine
Learning. It classifies an email or message as Spam or Not Spam (Ham)
using the Multinomial Naive Bayes algorithm with TF-IDF text
vectorization.

## Objectives

-   Load and preprocess text data
-   Convert text into numerical form using TF-IDF
-   Train a machine learning classification model
-   Predict whether an email is Spam or Not Spam

## Technologies Used

-   Programming Language: Python
-   Libraries: Pandas, Scikit-learn
-   Platform: VS Code, Jupyter Notebook, Google Colab

## Dataset

-   Name: SMS Spam Collection Dataset
-   Source: UCI Machine Learning Repository / Kaggle
-   File Used: spam.csv

### Columns

-   v1: Label (spam / ham)
-   v2: Message text

## Algorithm

Multinomial Naive Bayes is used for classification because it is
efficient for text classification and works well with TF-IDF features.

## Workflow

1.  Import libraries
2.  Load dataset
3.  Preprocess and encode labels
4.  Split data
5.  Apply TF-IDF Vectorizer
6.  Train model
7.  Evaluate model
8.  Predict new emails

## How to Run

Install dependencies: pip install pandas numpy scikit-learn

Run: python spam_detection.py
