# CineMatch: Movie Recommendation System

Pick movies you like and get recommendations, with posters, genre filter and an animated web interface built with Gradio.

![CineMatch](screenshot.png)

## Results (MovieLens latest-small)
| Model | Precision@10 | Recall@10 |
|---|---|---|
| Popularity (baseline) | 0.060 | 0.051 |
| Content-based | 0.004 | 0.006 |
| Item-item | 0.084 | 0.084 |
| SVD | 0.080 | 0.090 |
| **Tuned item-item (200 neighbours)** | **0.090** | **0.091** |

For each user, the newest 20% of ratings are held out for testing. Settings are tuned on a separate validation split.

## Run
1. Open the notebook in Google Colab.
2. Make sure the download cell can get the MovieLens data.
3. Optional, for posters: add a Colab secret named `TMDB_KEY`.
4. Click **Run all**.

## Credits
Data: MovieLens, GroupLens Research.

This product uses the TMDB API but is not endorsed or certified by TMDB.
