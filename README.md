# 🐦 Twitter Sentiment Analysis (TF-IDF + Logistic Regression)

This project analyzes tweets to classify their sentiment as **Positive** or **Negative** using a TF-IDF representation and Logistic Regression model.

---

## 🧠 Overview
- Dataset: Twitter Sentiment Data (custom CSV)
- Algorithm: Logistic Regression
- Features: TF-IDF Vectorization
- Accuracy: ~85–90%
- Tools: Scikit-learn, Pandas, Matplotlib, Seaborn

---

## ⚙️ Steps
1. Clean the tweets (remove URLs, mentions, hashtags)
2. Convert text to numerical features using **TF-IDF**
3. Train a **Logistic Regression** model
4. Evaluate using accuracy and confusion matrix
5. Predict sentiment of new tweets

---

## 🧩 Example Predictions
| Tweet | Sentiment |
|-------|------------|
| "I love this product!" | 😀 Positive |
| "Worst experience ever" | 😞 Negative |

---

## 💾 Saved Files
- `tfidf_sentiment_model.pkl` → Trained model  
- `tfidf_vectorizer.pkl` → TF-IDF vectorizer

---

## 🧰 Requirements
Install dependencies:
```bash
pip install -r requirements.txt
```

Run the project:
```bash
python twitter_sentiment_analysis.py
```

---

## 🧠 Future Improvements
- Use Deep Learning (LSTM / BERT)
- Add Neutral sentiment
- Use live Twitter API for streaming tweets

---

## 📎 Author
Developed by Muhammad Babar Ayyaz 🚀
