# Zomato Review Sentiment Analysis and Restaurant Clustering

## 📌 Project Overview
This project focuses on analyzing Zomato restaurant reviews to understand customer sentiment and segment restaurants into meaningful clusters. By combining **sentiment analysis**, **ratings**, and **cost information**, the project aims to derive actionable insights for restaurants.

---

## 🎯 Objective
- To analyze customer reviews and extract sentiment scores
- To study the relationship between sentiment, ratings, and pricing
- To cluster restaurants into meaningful groups based on customer ratins, review sentiment and cost
- To provide actionable insights for different types of restaurants

---

## 📂 Project Structure

### 📁 Notebooks
The repository contains four Jupyter notebooks, executed in sequence:

#### **1. 01_Analysing_data.ipynb**
- Initial exploration of Zomato review and restaurant metadata
- Understanding data distribution, missing values, and key columns

#### **2. 02_Data_Preprocessing.ipynb**
- Cleaning and preprocessing review and restaurant-level data
- Handling missing values, text cleaning, and feature preparation

#### **3. 03_Sentiment_Analysis.ipynb**
- Performed sentiment analysis on cleaned review text using TextBlob
- Generated sentiment polarity scores for each review
- Analyzed sentiment score distribution and its relation with ratings
- Included a **conclusion section** summarizing sentiment-related findings

#### **4. 04_Clustering.ipynb**
- Aggregated rating and sentiment scores at the restaurant (hotel) level
- Used the Elbow Method to identify optimal number of clusters
- Applied K-Means clustering using rating, sentiment, and cost features
- Visualized clusters and interpreted each cluster’s characteristics
- Included a **final conclusion** and **actionable insights** for restaurants

---

## Data Folder Structure

The `Data` folder contains all datasets used in this project.

- **Original Data**  
  This folder contains the raw Zomato datasets before any cleaning or processing.

- **Cleaned Data**  
  This folder contains preprocessed restaurant-level and review-level datasets after data cleaning.

- **With Sentiment Score**  
  Inside the Cleaned Data folder, this subfolder contains the cleaned review dataset along with an additional `Sentiment_score` column generated using sentiment analysis.



---

## 📊 Key Techniques Used
- Exploratory Data Analysis (EDA)
- Text preprocessing
- Sentiment Analysis (TextBlob)
- Feature aggregation
- K-Means Clustering
- Data visualization using Matplotlib

---

## 🧠 Key Outcomes
- Identified how sentiment aligns with ratings at review level
- Segmented restaurants into meaningful clusters such as:
  - Premium restaurants delivering quality
  - Possible overpricing restaurants
  - Value-for-money restaurants
  - Budget restaurants with quality concerns
- Derived actionable insights to help restaurants improve pricing, quality, and customer satisfaction

---

## 🚀 Conclusion
This project demonstrates how combining **NLP techniques** with **unsupervised learning** can generate real-world business insights from customer reviews. The approach can be extended to other platforms and cities for broader analysis.

---

Feel free to explore, fork, or contribute to this repository 🙂


