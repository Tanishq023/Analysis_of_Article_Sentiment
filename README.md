
# Article Sentiment Analysis Using NLP

A Python-based project that explores how Natural Language Processing can be used to understand the sentiment expressed in online articles. The project extracts content from web pages, processes the text, and applies **TextBlob** to evaluate the overall tone of the article.

## Overview

The project focuses on analyzing written content and identifying the sentiment conveyed through words and expressions. By combining web scraping with basic NLP techniques, it converts unstructured article text into measurable sentiment scores.

The analysis categorizes the extracted content into three sentiment classes: **Positive, Negative, and Neutral**.

## Key Features

- **Web Content Extraction:** Retrieves article text from specified URLs using web scraping techniques.
- **Text Preprocessing:** Cleans the extracted content and prepares it for further NLP analysis.
- **Sentiment Classification:** Determines the overall emotional tone of the article.
- **Polarity Analysis:** Calculates a polarity score to indicate whether the text expresses positive or negative sentiment.
- **Subjectivity Analysis:** Measures whether the content is more opinion-oriented or factual in nature.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| TextBlob | NLP-based sentiment evaluation |
| BeautifulSoup | Extracting text from web pages |
| Requests | Sending HTTP requests and retrieving webpage content |

## How It Works

The project follows a simple text-analysis pipeline:

1. **URL Input:** Takes the webpage link containing the article.
2. **Data Extraction:** Fetches the webpage and extracts its relevant textual content.
3. **Text Processing:** Removes unnecessary elements and prepares the text for analysis.
4. **Sentiment Evaluation:** Uses TextBlob to calculate polarity and subjectivity scores.
5. **Result Interpretation:** Classifies the article as positive, negative, or neutral based on its polarity.

## Understanding the Output

TextBlob provides two important measures:

- **Polarity (-1 to +1):** Indicates the sentiment orientation of the text, ranging from strongly negative to strongly positive.
- **Subjectivity (0 to 1):** Represents the extent to which the text expresses opinions rather than objective information.

These scores help interpret the general tone and nature of the analyzed article.

## Repository Structure

```text
Article-Sentiment-Analysis/
│
├── Website_SE.ipynb    # Python notebook containing the analysis
├── Input.xlsx          # Input dataset
└── README.md           # Project documentation
```

## Project Objective

To explore the practical application of NLP in extracting meaningful insights from online textual information and understanding the sentiment patterns present in web-based articles.

---

**Disclaimer:** Sentiment predictions are based on TextBlob's lexicon-based approach and may not fully capture sarcasm, contextual meaning, or complex linguistic expressions.
