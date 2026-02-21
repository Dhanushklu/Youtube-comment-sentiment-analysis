# YouTube Comments Sentiment Analysis

## Project Overview
This project analyzes sentiment and toxicity in YouTube comments for trending videos. It collects comments via YouTube Data API, processes them for sentiment analysis using NLP models, and stores results in MongoDB for visualization with Atlas Charts.

## Features
- Collect YouTube comments using YouTube Data API
- Perform sentiment analysis on comments
- Detect toxicity in comments using Detoxify
- Store data in MongoDB with indexing
- Visualize trends and insights using Atlas Charts

## Project Structure
```
youtube-sentiment-analysis/
│
├── data/
│   ├── raw_comments.csv
│   ├── processed_comments.csv
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_sentiment_analysis.ipynb
│   ├── 05_toxicity_analysis.ipynb
│   ├── 06_time_trend_analysis.ipynb
│
├── src/
│   ├── youtube_api.py
│   ├── sentiment.py
│   ├── toxicity.py
│
├── requirements.txt
└── README.md
```

## Setup
1. Install dependencies: `pip install -r requirements.txt`
2. Set up YouTube Data API credentials
3. Set up MongoDB Atlas connection
4. Run the notebooks in order

## Usage
Run the Jupyter notebooks in the `notebooks/` directory to perform data collection, cleaning, analysis, and visualization."# Youtube-comment-sentiment-analysis" 
"# Youtube-comment-sentiment-analysis" 
