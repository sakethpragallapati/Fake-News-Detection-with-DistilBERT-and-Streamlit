# 🧠 Fake News Detection Dashboard

A **DistilBERT-based Fake News Detection System** built using **PyTorch** and **Streamlit**.  
This project can identify whether a news article is *Real* or *Fake* and also summarizes real news automatically.

---

## 📁 Project Structure

```
Fake News Dashboard/
│
├── dataset/
│   ├── Fake.csv
│   ├── True.csv
│   └── news_dataset.csv
│
├── DistilBERT_fake_news_model/
│   ├── config.json
│   ├── model.safetensors
│   ├── tokenizer_config.json
│   ├── special_tokens_map.json
│   └── vocab.txt
│
├── model.py          # Script to train the DistilBERT model
├── predict.py        # Streamlit dashboard for prediction
├── test_model.py     # (Optional) Testing script
├── requirements.txt  # Python dependencies
├── .gitignore        # Ignored files
└── README.md         # Project documentation
```

---

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/fake-news-dashboard.git
   cd fake-news-dashboard
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/Mac
   venv\Scripts\activate    # On Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Train your model:
   ```bash
   python model.py
   ```

5. Run the Streamlit app:
   ```bash
   streamlit run predict.py
   ```

---

## 🧩 Features

- Uses **DistilBERT** for fake news detection.
- Provides **confidence scores** for predictions.
- Generates **summaries** for real news using **BART summarizer**.
- Clean UI built with **Streamlit**.
- Modular and easy to extend.

---

## 🧠 Model Info

- **Base model:** `distilbert-base-uncased`
- **Summarizer:** `JordiAb/BART_news_summarizer`
- Trained with ~2000 random samples from dataset.

---

## 🛠️ Requirements

```
torch
transformers
streamlit
pandas
tqdm
```
Install using:
```bash
pip install -r requirements.txt
```