# 🎬 Movie Recommender System

A content-based movie recommendation system that helps users discover movies similar to their favorites. This project uses machine learning and natural language processing (NLP) techniques to recommend movies based on user input.

## 📌 Features

- Recommend similar movies using content-based filtering
- Preprocessed data with combined features like genre, keywords, cast, and director
- Built using Python, Pandas, Scikit-learn, and Streamlit
- Clean and interactive user interface

## 🧠 How It Works

- **Data**: Extracted from a dataset containing movie metadata
- **Processing**: Key features are merged into a single string and vectorized
- **Similarity**: Cosine similarity is calculated between movie vectors
- **Prediction**: Based on similarity scores, top 5 similar movies are recommended

## 🛠 Tech Stack

- Python
- Pandas
- Scikit-learn
- Streamlit
- Pickle (for model serialization)

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Dnish123/Movie_Recommender_SystemDA.git
   cd Movie_Recommender_SystemDA
2. Install dependencies :
   ```bash
   pip install -r requirements.txt
3.Run the app:
  ```bash
  streamlit app.py
```
File Structure:
```bash
Movie_Recommender_SystemDA/
├── app.py
├── data/
│   └── movies.csv
├── similarity.pkl
├── README.md
└── requirements.txt
```
