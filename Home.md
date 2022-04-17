# Welcome to the Complete-Visualization-and-Exploratory-Data-Analysis-Using-Python wiki!

![](https://github.com/irfanaliguarulhos/Complete-Visualization-and-Exploratory-Data-Analysis-Using-Python/blob/main/data.jpg)

### What is Exploratory Data Analysis?
Exploratory Data Analysis(EDA) is an approach to analyzing datasets to summarize their main characteristics.

By using EDA, we can understand the dataset easily, find patterns, identify outliers and explore the relationship between variables by using non-graphical and graphical techniques.

EDA also helps us to choose which feature should be considered to use for our machine learning model. (aka feature selection)

Now, we know that Exploratory Data Analysis (EDA) is a very important part of a data science project to understand data and get the intuition behind each variable.

In this post, I will be focusing on step-by-step exploratory data analysis to explain EDA smoothly and concisely.

let's get started!

***

**Table of Contents**
1. Understanding Business Case
2. Variable Description
3. Data Understanding
4. Data Cleaning
5. Data Visualization

***
## 1. Understanding Business Problem
Our business case is to predict customer charges for an insurance company based on given variables. So that the company can decide how much they charge people correctly.

## 2. Variable Description
After understanding the business case, we need to know our variables before analyzing them. Thus we have a clear understanding as we go further. I passed the gathering data step since we already have ready to use data from Kaggle :)

**Age:** Age of the primary beneficiary Sex: Insurance contractor gender, female, male

**BMI:** Body mass index, providing an understanding of the body, weights that are relatively high or low relative to height, an objective index of body weight (kg / m ^ 2) using the ratio of height to weight, ideally 18.5 to 24.9

**Children:** Number of children covered by health insurance / Number of dependents

**Smoker:** Smoking

**Region:** the beneficiary’s residential area in the US, northeast, southeast, southwest, and northwest.

**Charges:** Individual medical costs billed by health insurance

***

## 3. Data Understanding
Now we understood our business case and imported the data we need in CSV format. The next step is importing the necessary libraries. I almost every time use Jupyter Notebook for my analysis.
