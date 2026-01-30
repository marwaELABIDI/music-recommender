# Music Recommendation System (Group Project)

A content-based music recommendation system built from track audio features, with multiple recommendation strategies (similarity, KNN, clustering, and a weighted hybrid “voting” model). Includes an end-to-end notebook (EDA → preprocessing → PCA → clustering → recommendations) and a reproducible demo.

## Highlights
- **Content-based** recommendations from normalized audio features (cold-start friendly)
- **Dimensionality reduction** with PCA to capture the latent structure
- **Clustering** with K-Means to group tracks by audio “signature”
- **Multiple recommenders**:
  - Cosine similarity (audio features)
  - KNN (Euclidean on PCA space)
  - KNN (Manhattan on audio features)
  - Audio + Genre similarity (one-hot encoded genres)
  - Cluster-based recommendation
  - **Hybrid weighted model** combining all signals
- Basic evaluation: recommendation diversity (unique genres/artists) + an exploratory popularity prediction baseline

## Dataset
The project uses a Spotify tracks dataset (`spotify_songs.csv`) with:
- Audio features (e.g., danceability, energy, loudness, acousticness, tempo, duration, etc.)
- Track metadata (artist, popularity, genre)

> Note: The dataset file may not be included in the repo depending on licensing/size. If it’s not present, add it locally as `data/spotify_songs.csv` (or update the path in the notebook).

## Methods (Short)
### 1) Preprocessing
- Missing value handling
- Feature scaling with **StandardScaler**

### 2) PCA (Latent space)
- PCA used to reduce dimensionality and denoise the feature space

### 3) K-Means Clustering
- K chosen using elbow + silhouette (subsampled for speed)

### 4) Recommendation Models
**A. Cosine Similarity (Audio)**
- Measures track similarity based on normalized audio features

**B. KNN (Euclidean on PCA)**
- Nearest neighbors in PCA space (more memory-efficient than full similarity matrices)

**C. KNN (Manhattan on Audio)**
- Manhattan distance on normalized audio features for a more “robust” distance behavior

**D. Audio + Genre Similarity**
- Concatenates audio features with one-hot genre encoding

**E. Cluster-based**
- Recommends within the same cluster + optional popularity weighting

**F. Hybrid Weighted Model (Voting)**
Combines multiple signals into one final score:
- Audio similarity
- PCA-based similarity
- Genre similarity
- Cluster bonus
- Popularity bonus

## Demo
The notebook contains a demo that prints **Top-N recommendations** for a given track name (example: “Dance Monkey”), plus diversity stats.

## Presentation
- Slides (Release): https://github.com/marwaELABIDI/music-recommender/releases



