# Twitter Data Clustering

A machine learning project for clustering Twitter health-related tweets using TF-IDF vectorization, UMAP dimensionality reduction, and KMeans clustering.

## Overview

This project processes Twitter data from multiple health news sources, preprocesses the text data, and performs clustering analysis to group similar tweets together(6 cluster find). The project uses natural language processing techniques to clean and vectorize the text data before applying dimensionality reduction and clustering algorithms.

## Features

- **Data Loading**: Reads tweet data from multiple text files
- **Text Preprocessing**: Removes stopwords, URLs, punctuation, and numbers
- **Feature Extraction**: Uses TF-IDF vectorization to convert text to numerical features
- **Dimensionality Reduction**: Applies UMAP to reduce feature dimensions
- **Clustering**: Uses KMeans algorithm to group similar tweets
- **Evaluation**: Calculates silhouette score to evaluate clustering quality

## Requirements

- Python 3.7 or higher
- Jupyter Notebook
- Required Python libraries (see Installation section)

## Installation

### 1. Install Python

Make sure you have Python 3.7 or higher installed on your system. You can download it from [python.org](https://www.python.org/downloads/).

### 2. Install Jupyter Notebook

You can install Jupyter Notebook using one of the following methods:

**Using pip:**
```bash
pip install jupyter
```

**Using conda:**
```bash
conda install jupyter
```

**Using Anaconda:**
If you prefer a complete data science environment, you can install [Anaconda](https://www.anaconda.com/products/distribution), which includes Jupyter Notebook and many other useful packages.

### 3. Install Required Libraries

**Option 1: Install from requirements.txt (Recommended)**

Navigate to the project directory and run:

```bash
pip install -r requirements.txt
```

**Option 2: Install individually**

Install all required Python libraries using pip:

```bash
pip install pandas numpy scikit-learn nltk umap-learn jupyter
```

Or if you prefer to install them one by one:

```bash
pip install pandas
pip install numpy
pip install scikit-learn
pip install nltk
pip install umap-learn
pip install jupyter
```

### 4. Download NLTK Data

After installing NLTK, you need to download the required tokenizer data. Run the following in Python or Jupyter:

```python
import nltk
nltk.download('punkt')
```

Alternatively, the notebook will automatically download it when you run the first cell that uses it.

## Project Structure

```
ClusteringTwitterData/
│
├── TweetClustering.ipynb    # Main Jupyter notebook
├── stopwords.txt            # Stopwords list for text preprocessing
├── README.md                # This file
│
└── Tweets/                  # Directory containing tweet data files
    ├── bbchealth.txt
    ├── cbchealth.txt
    ├── cnnhealth.txt
    ├── everydayhealth.txt
    ├── foxnewshealth.txt
    ├── gdnhealthcare.txt
    ├── goodhealth.txt
    ├── KaiserHealthNews.txt
    ├── latimeshealth.txt
    ├── msnhealthnews.txt
    ├── NBChealth.txt
    ├── nprhealth.txt
    ├── nytimeshealth.txt
    ├── reuters_health.txt
    ├── usnewshealth.txt
    └── wsjhealth.txt
```

## Usage

### 1. Start Jupyter Notebook

Open your terminal/command prompt, navigate to the project directory, and run:

```bash
jupyter notebook
```

This will open Jupyter Notebook in your default web browser.

### 2. Open the Notebook

In the Jupyter interface, click on `TweetClustering.ipynb` to open the main notebook.

### 3. Run the Cells

Execute the cells in order by:
- Clicking on a cell and pressing `Shift + Enter` to run it
- Or using the "Run" button in the toolbar
- Or using `Cell > Run All` to run all cells at once

### 4. Expected Workflow

The notebook performs the following steps:

1. **Import Libraries**: Loads required Python libraries
2. **Load Data**: Reads all tweet files from the `Tweets` directory
3. **Data Preprocessing**: 
   - Tokenizes tweets
   - Removes stopwords
   - Removes URLs, punctuation, and numbers
4. **Feature Extraction**: Converts text to TF-IDF vectors
5. **Dimensionality Reduction**: Reduces features using UMAP
6. **Clustering**: Applies KMeans clustering (6 clusters)
7. **Evaluation**: Calculates silhouette score
8. **Analysis**: Displays cluster statistics and common words in clusters

## Data Format

The tweet files should be in the following format:
- Delimited by pipe (`|`) character
- Three columns: `ID`, `Date`, `Tweet`
- No header row

Example:
```
12345|2023-01-01|This is a sample tweet about health
```

## Libraries Used

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **scikit-learn**: Machine learning algorithms (TF-IDF, KMeans, silhouette_score)
- **nltk**: Natural language processing (tokenization)
- **umap-learn**: Dimensionality reduction
- **glob**: File path pattern matching
- **re**: Regular expressions for text cleaning

## Notes

- The project uses 6 clusters by default (can be modified in the KMeans initialization)
- UMAP reduces dimensions to 1000 components (can be adjusted)
- The stopwords file contains English stopwords for text preprocessing
- Processing time may vary depending on the size of your dataset

## Troubleshooting

### Issue: ModuleNotFoundError
**Solution**: Make sure all required libraries are installed using `pip install <library_name>`

### Issue: NLTK punkt not found
**Solution**: Run `nltk.download('punkt')` in a Python cell or terminal

### Issue: FileNotFoundError for tweet files
**Solution**: Ensure the `Tweets` directory exists and contains the tweet text files

### Issue: Jupyter not found
**Solution**: Install Jupyter using `pip install jupyter` or use Anaconda

This project is open source and available for educational purposes.

