# Movie Recommendation System

## Overview

An academic project that develops a content-based
movie recommendation system using Natural Language
Processing and Machine Learning.

The system recommends relevant movies based on
movie titles, genres, descriptions, directors,
actors, and countries of origin.

## Dataset

The original dataset contains over 63,000 movie
records collected from IMDb, covering the period
2020–2025.

## Key Features

- Movie data cleaning and preprocessing.
- Semantic text embeddings using Sentence-BERT.
- Content-based recommendation using KNN and
  Cosine Similarity.
- Retrieval and reranking based on content
  similarity and weighted ratings.
- Movie recommendations based on titles,
  attributes, and natural language descriptions.
- Interactive web application built with Streamlit.

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Sentence-Transformers (SBERT)
- SciPy
- Streamlit
- Joblib

## System Workflow

1. Data preprocessing
2. Feature extraction and encoding
3. Semantic embedding with Sentence-BERT
4. Feature fusion and normalization
5. Candidate retrieval using KNN
6. Reranking with weighted ratings
7. Movie recommendation via Streamlit

## Project Structure

| File | Description |
|------|-------------|
| movie_recommender.ipynb | Data preprocessing and recommendation model development |
| build_assets.py | Generates prebuilt recommendation assets |
| app_movie_recommender.py | Streamlit web application |
| requirements.txt | Project dependencies |

## Installation and Usage

Install the required libraries:

```bash
pip install -r requirements.txt
```

Prepare the movie dataset and generate the
recommendation assets:

```bash
python build_assets.py --data data/movies_recommender_Co_Quoc_Gia.csv
```

Run the Streamlit application:

```bash
streamlit run app_movie_recommender.py
```

Note: The dataset and prebuilt assets are not
included in this repository.

## Project Outcome

The system generates relevant movie
recommendations by combining semantic similarity
with movie quality ratings, providing an
interactive and user-friendly search experience.

University of Economics – The University of Danang

Academic team project – May 2026
