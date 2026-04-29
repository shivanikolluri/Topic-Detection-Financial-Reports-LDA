Topic Detection in Quarterly Financial Reports Using LDA
Predicting Stock Price Direction from Earnings Call Transcripts (ECT)
MBA Capstone Project | Christ University, Bengaluru | 2021
Author: Revathi Sai Shivani Kolluri
Tools: Python, R, SPSS, Advanced Excel, NLTK, Scikit-learn, VADER
Techniques: LDA Topic Modeling, Sentiment Analysis, Chi-Square, Granger Causality, Kendall Tau-b
Companies Analyzed: NIIT | CYIENT | MPHASIS
Time Period: Q1 2010-11 to Q4 2019-20 (10 years of quarterly data)

Project Overview
This project investigates whether Earnings Call Transcripts (ECT) — quarterly recordings of company executives discussing performance and outlook — can be used to predict the direction of stock price movement (up or down) in subsequent quarters.
Rather than relying on traditional quantitative indicators (price, volume, volatility), this study applies Natural Language Processing to extract sentiment and topics from unstructured text data, testing the "Reverse Efficient Market Hypothesis."
Key Question: Does the sentiment and topic content of an Earnings Call Transcript correlate with or predict subsequent stock price movement?

Companies Studied
CompanySectorExchangePeriodNIIT LimitedIT Training & Talent DevelopmentNSE/BSE2010–2020CYIENT (formerly Infotech Enterprises)Engineering & IT ServicesNSE/BSE2010–2020MPHASISIT Services & ConsultingNSE/BSE2010–2020

Methodology
This study follows the CRISP-DM (Cross Industry Standard Process for Data Mining) methodology:
1. Data Collection

Extracted Earnings Call Transcripts (ECT) from company websites (quarterly, 10 years)
Collected corresponding historical stock prices from financial data sources
Integrated ECT text data with stock price movement labels

2. Text Preprocessing

Tokenization, stopword removal, lemmatization using NLTK
Part-of-speech tagging for feature extraction
Text cleaning and normalization

3. Sentiment Analysis (VADER)

Applied VADER (Valence Aware Dictionary and sEntiment Reasoner) lexicon approach
Extracted compound sentiment scores per quarter per company
Classified each ECT as Positive, Negative, or Neutral

4. Topic Modeling (LDA)

Applied Latent Dirichlet Allocation (LDA) using Scikit-learn
Identified dominant topics discussed in each quarterly ECT
Generated word clouds and Zipf's Law visualizations to identify frequent themes

5. Statistical Testing

Chi-Square Test — tested significance of relationship between ECT sentiment and stock direction
Granger Causality Test — tested whether ECT sentiment "Granger-causes" stock price movement
Kendall Tau-b — measured strength and direction of association between sentiment and stock movement

6. Model Building & Evaluation
Compared three classification models:

Logistic Regression
Decision Tree
Random Forest


Key Results
ModelAccuracyPrecisionRecallLogistic Regression~73.4%GoodModerateDecision TreeModerateModerateGoodRandom ForestBest OverallHighHigh
LDA Topic Modeling: Successfully categorized ECT content into distinct quarterly topics with 73.4% classification accuracy, identifying key themes such as revenue outlook, cost management, client acquisition, and macroeconomic commentary.
Sentiment Findings:

Each company showed distinct sentiment patterns by year
VADER sentiment scores showed varying correlation with subsequent stock price direction
Results suggest ECT sentiment alone is insufficient but adds predictive value when combined with quantitative indicators


Project Structure
Topic-Detection-Financial-Reports-LDA/
│
├── data/
│   ├── ECT_transcripts/          # Earnings Call Transcripts (text)
│   ├── stock_prices/             # Historical quarterly stock data
│   └── EXCEL_OF_ALL_3_COMPANIES.xlsx  # Consolidated dataset
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_sentiment_analysis_vader.ipynb
│   ├── 03_lda_topic_modeling.ipynb
│   ├── 04_statistical_testing.ipynb
│   └── 05_model_building_evaluation.ipynb
│
├── outputs/
│   ├── word_clouds/              # Word clouds per company per quarter
│   ├── topic_visualizations/     # LDA topic distributions
│   └── model_results/            # Classification reports
│
├── reports/
│   ├── Capstone_Report.pdf       # Full MBA capstone report
│   └── Presentation.pptx         # Project presentation slides
│
└── README.md

Tools & Technologies
CategoryToolsProgrammingPython, R, SPSSNLP & Text MiningNLTK, Scikit-learn, VADER, PandasTopic ModelingLDA (Latent Dirichlet Allocation)VisualizationMatplotlib, Seaborn, WordCloud, ExcelStatistical TestingChi-Square, Granger Causality, Kendall Tau-bMethodologyCRISP-DM

Key Concepts
Latent Dirichlet Allocation (LDA): A generative probabilistic model that treats each document as a mixture of topics, and each topic as a mixture of words. Applied here to identify recurring themes in quarterly ECT reports.
VADER Sentiment Analysis: A lexicon and rule-based sentiment analysis tool specifically designed for social media and financial text, returning compound scores ranging from -1 (most negative) to +1 (most positive).
Granger Causality: A statistical hypothesis test to determine whether one time series is useful in forecasting another — used here to test if ECT sentiment "predicts" subsequent stock price direction.

Business Impact
This research provides practical value for:

Retail investors — using publicly available ECT data to inform quarterly trading decisions
Financial analysts — automating sentiment extraction from large volumes of earnings transcripts
Quant traders — incorporating NLP-based sentiment signals into algorithmic trading strategies
Corporate strategists — understanding how executive communication styles correlate with market reaction


Academic Context
This project was submitted in partial fulfillment of the Master of Business Administration (MBA) in Business Analytics at Christ University, Bengaluru, under the guidance of Prof. Nagendra BV, School of Business and Management.
Research Papers Referenced:

Costantino et al. (1995) — NLP in Finance: Automatic Extraction from Financial News
Fan Sun et al. (2014) — Pre-processing Online Financial Text for Sentiment Classification
Batra & Daudpota (2018) — Integrating StockTwits with Sentiment Analysis
Mohan et al. (2019) — Stock Price Prediction Using News Sentiment Analysis


Connect
LinkedIn: linkedin.com/in/shivanikolluri
Email: shivanikolluri04@gmail.com
