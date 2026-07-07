# Airbnb Review Summarization using BERT, T5 and TF-IDF

## 📌 Project Overview

This project presents an end-to-end **Natural Language Processing (NLP)** pipeline for analyzing Airbnb customer reviews. It preprocesses review text, generates contextual embeddings using **BERT**, performs **sentiment analysis**, summarizes long reviews using the **T5 Transformer model**, extracts important keywords using **TF-IDF**, and visualizes insights through sentiment distribution plots and word clouds.

The project demonstrates how Transformer-based models and traditional NLP techniques can be combined to extract meaningful information from customer reviews.

---

## 🚀 Features

* Load Airbnb review dataset
* Text preprocessing and cleaning
* HTML tag removal using BeautifulSoup
* Lowercase text conversion
* Tokenization using NLTK
* Stopword removal
* BERT embedding generation
* BERT-based sentiment analysis
* Text summarization using T5
* Keyword extraction using TF-IDF
* Sentiment distribution visualization
* Word Cloud generation
* Display summarized reviews with extracted keywords

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* BeautifulSoup4
* Hugging Face Transformers
* BERT (bert-base-uncased)
* T5-small
* PyTorch
* Scikit-learn
* Matplotlib
* Seaborn
* WordCloud
* spaCy

---

## 📂 Project Structure

```text
Airbnb-Review-Summarization/
│
├── Airbnb_Review_Summarization.ipynb
├── reviews.csv
├── requirements.txt
├── README.md
├── .gitignore
└── images/
    ├── sentiment_distribution.png
    └── wordcloud.png
```

---

# 📊 Dataset

**Source:** Airbnb Reviews Dataset

### Features Used

* Date
* Comments

### Available Dataset Columns

* Listing ID
* Review ID
* Date
* Reviewer ID
* Reviewer Name
* Comments

> **Note:** Although the dataset contains multiple columns, this project primarily uses the **Comments** column for text preprocessing, BERT embedding generation, sentiment analysis, review summarization, keyword extraction, and visualization. The **Date** column is converted into datetime format for preprocessing.

---

# ⚙️ Data Preprocessing

The following preprocessing steps are performed before NLP analysis:

* Convert review dates into datetime format
* Handle missing review text
* Remove HTML tags using BeautifulSoup
* Convert text to lowercase
* Tokenize text using NLTK
* Remove English stopwords
* Remove punctuation
* Remove non-alphabetic words
* Generate cleaned review text

---

# 🤖 BERT Embeddings

The project uses Google's pretrained **bert-base-uncased** model from Hugging Face Transformers.

Each cleaned review is converted into a **768-dimensional contextual embedding**, allowing the model to capture the semantic meaning of the review.

---

# 😊 Sentiment Analysis

A pretrained Hugging Face sentiment analysis pipeline is used to classify each review as:

* POSITIVE
* NEGATIVE

Each prediction also includes a confidence score.

### Example

| Review                               | Sentiment | Confidence |
| ------------------------------------ | --------- | ---------- |
| Amazing apartment with friendly host | POSITIVE  | 0.999      |
| Room was dirty and noisy             | NEGATIVE  | 0.998      |

---

# 📝 Text Summarization

Long reviews are summarized using the **T5-small Transformer model**.

Reviews containing more than **50 words** are summarized into concise versions while preserving the overall meaning.

### Example

**Original Review**

> The apartment was spacious, clean, located near the city center, and the host was extremely helpful throughout the stay. Check-in was smooth and communication was excellent.

**Generated Summary**

> Spacious and clean apartment with a helpful host near the city center.

---

# 🔑 Keyword Extraction

The project uses **TF-IDF (Term Frequency–Inverse Document Frequency)** to identify the most important keywords from each review.

Example:

```text
['clean', 'host', 'location', 'friendly', 'room']
```

---

# 📈 Data Visualization

The project generates the following visualizations:

### 📊 Sentiment Distribution

Displays the number of Positive and Negative reviews using Seaborn.

<p align="center">
  <img src="images/sentiment_distribution.png" alt="Sentiment Distribution" width="700"/>
</p>

### ☁️ Word Cloud

Displays the most frequently occurring words in the Airbnb reviews.

<p align="center">
  <img src="images/wordcloud.png" alt="Word Cloud" width="700"/>
</p>

---

# 🔄 Project Workflow

```text
                 Airbnb Reviews Dataset
                          │
                          ▼
                Select Comments Column
                          │
                          ▼
                 Data Preprocessing
      (HTML Removal, Lowercase Conversion,
       Tokenization, Stopword Removal)
                          │
                          ▼
                 Clean Review Text
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
  BERT Embeddings   Sentiment Analysis   T5 Summarization
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
              TF-IDF Keyword Extraction
                          │
                          ▼
                 Data Visualization
      (Sentiment Distribution & Word Cloud)
                          │
                          ▼
                    Final NLP Results
```

---

# 📊 Sample Output

| Feature    | Output                                                    |
| ---------- | --------------------------------------------------------- |
| Sentiment  | **POSITIVE**                                              |
| Confidence | **98.76%**                                                |
| Summary    | Studio apartment with a great location and friendly host. |
| Keywords   | huge, bed, partition, location, map                       |

---

# 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Airbnb-Review-Summarization.git
```

Navigate to the project directory:

```bash
cd Airbnb-Review-Summarization
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Airbnb_Review_Summarization.ipynb
```

Run all notebook cells sequentially.

---

# 📚 Requirements

```text
pandas==2.2.2
numpy==2.0.2
nltk==3.9.1
scikit-learn==1.6.1
beautifulsoup4==4.13.5
transformers==4.45.2
torch==2.11.0
matplotlib==3.10.0
seaborn==0.13.2
wordcloud==1.9.6
spacy==3.8.14
```

---

# 🎯 Future Improvements

* Develop a Streamlit web application
* Deploy on Hugging Face Spaces
* Fine-tune BERT specifically for Airbnb reviews
* Support multilingual review analysis
* Add aspect-based sentiment analysis
* Build an interactive dashboard
* Support batch review uploads

---

# 👨‍💻 Author

**James Alwin**

Artificial Intelligence & Data Science

⭐ If you found this project useful, consider giving the repository a star.
