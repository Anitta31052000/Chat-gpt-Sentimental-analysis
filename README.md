# Chat-gpt-Sentimental-analysis
# ChatGPT Reviews Analysis

## 📌 Project Overview

This project analyzes user reviews of ChatGPT to understand customer sentiment, rating trends, and common feedback. By applying sentiment analysis and exploratory data analysis (EDA), the project identifies what users appreciate, the issues they encounter, and areas where the ChatGPT experience can be improved.

The analysis was performed using Python in Google Colab.

---

## 🎯 Objectives

- Analyze the distribution of user ratings.
- Calculate summary statistics such as mean, median, and mode of ratings.
- Perform sentiment analysis on user reviews.
- Identify common positive and negative feedback.
- Analyze review trends over time.
- Visualize insights using charts and a word cloud.
- Generate recommendations based on user feedback.

---

## 📂 Dataset

The dataset contains ChatGPT user reviews with the following columns:

- **Review Id** – Unique identifier for each review
- **Review** – User review text
- **Ratings** – Rating given by the user (1–5)
- **Review Date** – Date when the review was posted

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- WordCloud

---

## 📊 Project Workflow

### 1. Data Loading
- Imported the dataset into Google Colab.
- Examined the dataset structure and data types.

### 2. Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Converted the review date to datetime format.
- Converted ratings to numeric values.

### 3. Exploratory Data Analysis (EDA)
- Distribution of ratings
- Mean, median, and mode of ratings
- Number of reviews over time
- Average rating by month

### 4. Sentiment Analysis
- Used TextBlob to classify reviews into:
  - Positive
  - Neutral
  - Negative

### 5. Data Visualization
- Ratings distribution
- Sentiment distribution
- Monthly review trends
- Average ratings over time
- Word cloud of frequently used words
- Heatmap of ratings vs sentiment

### 6. Insights
- Identified overall user sentiment.
- Highlighted common positive feedback.
- Identified recurring complaints from negative reviews.
- Suggested improvements based on findings.

---

## 📈 Sample Visualizations

- Ratings Distribution
- Sentiment Distribution
- Reviews Over Time
- Average Rating Over Time
- Word Cloud
- Ratings vs Sentiment Heatmap

---

## 🚀 Key Findings

- Most users gave high ratings, indicating a generally positive experience.
- Positive reviews commonly praised ChatGPT's helpfulness, speed, and ease of use.
- Negative reviews frequently mentioned issues such as inaccurate responses, occasional errors, and subscription-related concerns.
- Sentiment analysis showed that positive reviews significantly outnumbered negative reviews.

---

## 💡 Recommendations

- Improve factual accuracy and consistency of responses.
- Enhance handling of complex or ambiguous questions.
- Reduce response errors and hallucinations.
- Continue improving performance based on recurring user feedback.
- Monitor review trends regularly to identify emerging issues.

--

---

## 📌 Future Enhancements

- Use advanced NLP models such as VADER or BERT for sentiment analysis.
- Perform topic modeling using LDA.
- Build an interactive dashboard using Power BI or Tableau.
- Develop a Streamlit application for real-time review analysis.

---
