# 🎬 Movie Recommendation System

Content-based recommendation engine that
suggests similar movies — same technique
used by Netflix and YouTube.

## 📊 Project Stats
| Detail | Value |
|--------|-------|
| Dataset | 4,800+ TMDB movies |
| Algorithm | TF-IDF + Cosine Similarity |
| Features | Overview + Genre + Cast + Director |
| Total Comparisons | 23 million movie pairs |

## 📈 Analysis
![Analysis](recommender_analysis.png)

## 🎯 Example Output
**Input:** The Dark Knight

**Recommendations:**
1. Batman Forever — 72.4% similar
2. Batman Returns — 68.9% similar
3. Batman Begins — 65.3% similar

## 🔍 How It Works
1. Extract movie overview, genre,
   keywords, cast, director
2. Combine into one tags string
3. TF-IDF converts to number vectors
4. Cosine similarity compares all movies
5. Return top 5 most similar

## 🛠️ Tools Used
Python · Pandas · scikit-learn
TF-IDF · Cosine Similarity · Matplotlib

## 💡 Same technique used by Netflix
