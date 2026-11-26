# Movie Recommendation System

## Project objective

Recommend movies with content similarity: a user selects a title and the application returns five movies with similar metadata. This project demonstrates a simple, interpretable recommendation workflow rather than personalized recommendations based on an individual user's history.

## How it works

The notebook combines the TMDB movie and credits datasets, creates text features, vectorizes them with scikit-learn's `CountVectorizer`, and calculates cosine similarity. The Streamlit app loads the saved movie list and similarity matrix and displays recommendations for the selected title.

## Run the application

Install the Python dependencies for the app and notebook, then run from the repository root:

```bash
python -m pip install streamlit pandas scikit-learn nltk
streamlit run app.py
```

The app expects the checked-in `movie_list.pkl` and `similarity.pkl` artifacts. To rebuild the recommendation data, open and run `code.ipynb` with the included `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` files.

## Project files

- `app.py` - Streamlit selection and recommendation interface
- `code.ipynb` - data preparation and similarity experiments
- `movie_list.pkl`, `similarity.pkl` - artifacts loaded by the application
- `tmdb_5000_movies.csv`, `tmdb_5000_credits.csv` - source datasets

## Scope and limitations

Recommendations are based on content similarity in the available metadata. The project does not model user preferences, viewing history, or feedback, and no recommendation-quality benchmark is reported.
