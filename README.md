# Sylhet Tourist Spot Reviews — Dataset & EDA

A cleaned, English-only dataset of **2,457 visitor reviews** collected from Google Maps across **8 major tourist destinations** in Sylhet Division, Bangladesh, along with an Exploratory Data Analysis (EDA) and lexicon-based Sentiment Analysis notebook.

## Dataset Overview
- **File:** `sylhet_tourist_reviews_final.csv`
- **Rows:** 2,457 (zero missing values)
- **Columns:**
  - `spot_name`: Name of the tourist destination in Sylhet Division, Bangladesh.
  - `location`: Upazila and District of the tourist destination.
  - `review_date`: Relative date when the review was posted on Google Maps.
  - `review_text`: Cleaned, English-only visitor review text.

## Tourist Spots Covered
1. Bichnakandi
2. Sreemangal
3. Tanguar Haor
4. Madhabkunda Waterfall
5. Ratargul Swamp Forest
6. Lalakhal
7. Bholaganj Sada Pathor
8. Jaflong

## What's Inside the Notebook (`sylhet_reviews_eda.ipynb`)
- **Review distribution** across all 8 tourist spots
- **Review length distribution** (word counts)
- **Word Cloud** of the most frequent words
- **Sentiment Analysis** (Positive, Neutral, Negative breakdown by spot)

## Tools Used
- Python, Pandas, Matplotlib, Seaborn, WordCloud, Regex

## Kaggle Dataset
You can also explore and download this dataset on Kaggle! https://www.kaggle.com/datasets/paulsumi2016/sylhet-tourist-spot-reviews
