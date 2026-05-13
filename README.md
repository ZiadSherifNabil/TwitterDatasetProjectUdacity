# 🐶 Twitter Dataset Wrangling & Analysis

## 📌 Overview

This project is part of the **Udacity Data Analyst Nanodegree – Wrangle and Analyze Data Project**. It focuses on gathering, assessing, cleaning, analyzing, and visualizing data from the famous **WeRateDogs Twitter account**.

The project combines data from multiple sources, including:

* Twitter archive data 🐦
* Tweet JSON data 📄
* Image prediction data 🤖

The main goal is to perform proper **data wrangling** and generate meaningful insights through **exploratory data analysis (EDA)** and visualizations.

---

## 📂 Table of Contents

* [Introduction](#introduction)
* [Dataset](#dataset)
* [Research Questions](#research-questions)
* [Data Wrangling Process](#data-wrangling-process)
* [Methods & Analysis](#methods--analysis)
* [Key Findings](#key-findings)
* [Requirements](#requirements)
* [Usage](#usage)
* [Conclusions](#conclusions)

---

## 📖 Introduction

The dataset is based on the **WeRateDogs** Twitter account, which rates dogs with humorous captions and ratings. The project demonstrates the complete data wrangling workflow:

1. **Gathering Data** from different sources.
2. **Assessing Data Quality and Tidiness**.
3. **Cleaning Data** to improve usability.
4. **Analyzing and Visualizing** the cleaned dataset.

This project highlights the importance of preparing messy real-world datasets before conducting analysis.

---

## 📊 Dataset

The analysis uses three main datasets:

### 1. Twitter Archive Enhanced Dataset

Contains tweet information such as:

* Tweet IDs
* Ratings
* Dog names
* Dog stages
* Timestamps

### 2. Tweet JSON Dataset

Contains additional Twitter API information such as:

* Favorite counts ❤️
* Retweet counts 🔁

### 3. Image Prediction Dataset

Generated using a neural network model that predicts dog breeds from tweet images.

---

## 🔍 Research Questions

This project aims to answer the following questions:

1. **What is the relationship between dog ratings and favorite counts?**

   * Investigating whether higher-rated dogs receive more likes.

2. **Which tweet sources are most commonly used?**

   * Analyzing the distribution of posting platforms.

3. **What are the most common dog stages?**

   * Comparing categories such as doggo, floofer, pupper, and puppo.

4. **How are dog ratings distributed across the dataset?**

   * Understanding rating trends and outliers.

---

## 🧹 Data Wrangling Process

### Quality Issues Addressed

* Missing values in retweet and reply-related columns.
* Incorrect data types for timestamp columns.
* Presence of retweets instead of original tweets.
* Tweets without images.
* Invalid or inconsistent dog names.
* Inconsistent rating values.
* Raw HTML values in the source column.
* Identifying highest-confidence image predictions.

### Tidiness Issues Addressed

* Dog stages stored in multiple columns.
* Data spread across multiple datasets requiring merging.

---

## 🛠 Methods & Analysis

* **Data Cleaning & Wrangling** using `Pandas`.
* **Exploratory Data Analysis (EDA)**.
* **Data Visualization** using `Matplotlib` and `Seaborn`.
* **Merging Multiple Datasets** for unified analysis.
* **Statistical Exploration** of tweet engagement and ratings.

---

## 📈 Key Findings

* Tweets with higher dog ratings generally received more favorite counts.
* Certain dog stages appeared more frequently than others.
* Most tweets were posted from a limited number of sources/platforms.
* Cleaning significantly improved the quality and reliability of the dataset.

More detailed analysis and visualizations are included in the Jupyter Notebook.

---

## 💻 Requirements

To run the notebook, install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn requests
```

---

## ▶️ Usage

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Open the Jupyter Notebook:

```bash
jupyter notebook
```

3. Run the notebook cells sequentially to reproduce the analysis and visualizations.

---

## 📌 Conclusions

This project demonstrates the full workflow of **real-world data wrangling** and analysis. By cleaning and organizing messy datasets, meaningful insights about tweet engagement, dog ratings, and posting behavior were successfully extracted.

The project also emphasizes the importance of:

* Data quality assessment 🔍
* Tidiness principles 📋
* Visualization and storytelling with data 📊

---

## 👨‍💻 Author

Developed as part of the **Udacity Data Analyst Nanodegree Program**.
