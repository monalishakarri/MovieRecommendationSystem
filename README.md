# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built using Python and Streamlit. The application recommends the top 10 similar movies based on the movie selected by the user and displays their posters using the TMDb API.

## 🚀 Features

- Recommends top 10 similar movies
- Displays movie posters using TMDb API
- Interactive web application using Streamlit
- Content-based filtering with cosine similarity
- Simple and user-friendly interface

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- Scikit-learn
- Pickle
- Requests
- TMDb API

## 📂 Project Files

- `app.py` – Main Streamlit application
- `movie_data.pkl` – Serialized file containing the processed movie dataset and cosine similarity matrix
- `tmdb_5000_movies.csv` – Dataset containing movie information
- `tmdb_5000_credits.csv` – Dataset containing cast and crew details
- `movierecommendedsystem.ipynb` – Jupyter Notebook used for data preprocessing and model building

## 🧠 How It Works

1. Loads the preprocessed movie data and cosine similarity matrix from `movie_data.pkl`.
2. Allows the user to select a movie from a dropdown menu.
3. Computes similarity scores using cosine similarity.
4. Retrieves the top 10 most similar movies.
5. Fetches movie posters from the TMDb API.
6. Displays recommendations in a 2 × 5 grid layout.

