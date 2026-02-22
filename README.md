Music Recommender System
This is a content-based music recommendation engine built with Python and Streamlit.

Features

*   Select a Song: Choose a track from the loaded dataset.
*   Get Recommendations: Receive a list of songs similar to your selection.
*   Interactive Visualization: Explore the song landscape with a 2D scatter plot (using PCA/t-SNE).
*   Play Audio Previews: Listen to 30-second previews directly in the app (if data includes preview URLs).
*   Adjustable Parameters: Tune the number of recommendations or similarity threshold.

How It Works

The system calculates similarity between songs based on key audio features such as:
*   Danceability
*   Energy
*   Key
*   Loudness
*   Speechiness
*   Acousticness
*   Instrumentalness
*   Liveness
*   Valence
*   Tempo
*   Duration

It uses cosine similarity on a normalized feature matrix.


