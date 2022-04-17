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

`import numpy as np              # linear algebra
import pandas as pd              # data manipulation and analysis
import matplotlib.pyplot as plt  # data visualization
import seaborn as sns            # data visualization
sns.set_style('whitegrid')       # set style for visualization
import warnings                  # ignore warnings
warnings.filterwarnings('ignore')`

After importing our libraries, we named our dataset ‘df ’


`df = pd.read_csv('insurance.csv')`

`# Get the first 3 rows of the dataset.`
`df.head(3)`
0	19	female	27.90	0	yes	southwest	16884.9240
1	18	male	33.77	1	no	southeast	1725.5523
2	28	male	33.00	3	no	southeast	4449.4620


`df.info()`

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1338 entries, 0 to 1337
Data columns (total 7 columns):
 #   Column    Non-Null Count  Dtype  
---  ------    --------------  -----  
 0   age       1338 non-null   int64  
 1   sex       1338 non-null   object 
 2   bmi       1338 non-null   float64
 3   children  1338 non-null   int64  
 4   smoker    1338 non-null   object 
 5   region    1338 non-null   object 
 6   charges   1338 non-null   float64
dtypes: float64(2), int64(2), object(3)
memory usage: 73.3+ KB

We see that we have 7 variables and 1338 observations for the dataset. Seems like there are no missing values in the data frame. We can also see the data types and their count by using df.info()