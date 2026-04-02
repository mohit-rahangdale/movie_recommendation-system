# 🎬 Movie Recommender System (AI + TMDB)

A full-stack **Movie Recommendation System** that combines **machine learning (TF-IDF + Cosine Similarity)** with real-time data from the **TMDB API** to deliver personalized and visually rich movie suggestions.

---

## 🚀 Features

* 🔍 **Smart Search with Autocomplete** – Get instant movie suggestions as you type
* 🎥 **Detailed Movie View** – Poster, overview, genres, and release date
* 🤖 **AI-Based Recommendations** – Content-based filtering using TF-IDF
* 🎭 **Genre-Based Suggestions** – Recommendations using TMDB API
* 🏠 **Dynamic Home Feed** – Trending, popular, top-rated, upcoming movies
* ⚡ **FastAPI Backend + Streamlit Frontend**
* 🌐 **Real-time API Integration (TMDB)**

---

## 🧠 Tech Stack

* **Frontend:** Streamlit
* **Backend:** FastAPI
* **Machine Learning:** TF-IDF Vectorization + Cosine Similarity
* **Data Processing:** Pandas, NumPy
* **Model Storage:** Pickle
* **API Integration:** TMDB API
* **Async Requests:** HTTPX

---

## 🏗️ System Architecture

```
User → Streamlit UI → FastAPI Backend → ML Model + TMDB API
```

---

## 📊 Machine Learning Approach

### 1. Dataset Preparation

* Movie metadata (title, overview, genres, etc.) is stored in a dataset
* Cleaned and preprocessed for text analysis

### 2. TF-IDF Vectorization

* Converts movie descriptions into numerical vectors
* Captures importance of words in each movie

### 3. Cosine Similarity

* Measures similarity between movies based on vector distance
* Higher cosine score = more similar movies

### 4. Recommendation Pipeline

1. User selects/searches a movie
2. System finds its vector representation
3. Computes similarity with all movies
4. Returns top-N most similar movies

---

## 🗂️ Project Structure

```
├── app.py                # Streamlit frontend
├── main.py               # FastAPI backend
├── df.pkl                # Movie dataset
├── tfidf.pkl             # TF-IDF vectorizer
├── tfidf_matrix.pkl      # Vectorized dataset
├── indices.pkl           # Mapping of movie titles to indices
├── requirements.txt      # Dependencies
└── README.md             # Project documentation
```

---

## 🔌 API Endpoints

### 🔹 Home Feed

```
GET /home?category=popular
```

### 🔹 Search Movies (TMDB)

```
GET /tmdb/search?query=batman
```

### 🔹 Movie Details

```
GET /movie/id/{tmdb_id}
```

### 🔹 TF-IDF Recommendations

```
GET /recommend/tfidf?title=batman
```

### 🔹 Genre-Based Recommendations

```
GET /recommend/genre?tmdb_id=123
```

### 🔹 Combined Recommendation Bundle

```
GET /movie/search?query=batman
```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/your-username/movie-recommender.git
cd movie-recommender
```

### 2. Create Virtual Environment

```
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate    # Windows
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

### 4. Add Environment Variables

Create a `.env` file:

```
TMDB_API_KEY=your_api_key_here
```

### 5. Run Backend (FastAPI)

```
uvicorn main:app --reload
```

### 6. Run Frontend (Streamlit)

```
streamlit run app.py
```

---

## 📌 How It Works

1. User searches for a movie
2. Backend fetches movie data from TMDB
3. TF-IDF model computes similarity with local dataset
4. Genre-based recommendations are fetched
5. Results displayed in a clean UI

---

## 📈 Future Improvements

* 🔥 Add collaborative filtering
* 🎯 Personalized recommendations using user history
* 🧠 Deep learning-based embeddings (BERT/Transformers)
* 📱 Deploy as a full web/mobile app

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
