<div align="center">

# NLP Basics

**Your hands-on introduction to Natural Language Processing fundamentals**

[![Python](https://img.shields.io/badge/python-3.8%2B-blue?logo=python&logoColor=white)]()
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter&logoColor=white)]()
[![NLTK](https://img.shields.io/badge/NLTK-3.8-green)]()
[![spaCy](https://img.shields.io/badge/spaCy-3.7-09a3d5)]()
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E)]()
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

---

<p align="center">
  <img src="https://raw.githubusercontent.com/your-username/nlp-basics/main/assets/banner.png" alt="NLP Basics Banner" width="100%">
</p>

</div>

---

## Overview

NLP Basics is a curated collection of six Jupyter notebooks that walk you through the core building blocks of Natural Language Processing. No fluff, no filler — just practical, hands-on examples you can run and experiment with.

**What you'll learn:**
- Word counting & frequency distributions
- String tokenization (words, sentences, n-grams)
- Regular expressions for text pattern matching
- Text normalization (lowercasing, stemming, lemmatization, spell-checking)
- Building a complete text processing pipeline

---

## Notebooks

| # | Notebook | Topics Covered |
|---|----------|---------------|
| 01 | [`01_word_count.ipynb`](01_word_count.ipynb) | Python built-in counting, `re`, NLTK tokenization, spaCy |
| 02 | [`02_frequency_distribution.ipynb`](02_frequency_distribution.ipynb) | `Counter`, `CountVectorizer`, `TfidfVectorizer` |
| 03 | [`03_tokenization.ipynb`](03_tokenization.ipynb) | Word/sentence tokenization, n-grams, stopwords, TF-IDF |
| 04 | [`04_regex.ipynb`](04_regex.ipynb) | Regex patterns, matching, substitution, text extraction |
| 05 | [`05_text_normalization.ipynb`](05_text_normalization.ipynb) | Case folding, handling contractions, spell-checking |
| 06 | [`06_text_processing.ipynb`](06_text_processing.ipynb) | Full pipeline — tokenization → stopword removal → stemming → POS tagging |

---

## Quick Start

### Prerequisites
- Python 3.8 or later
- pip

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/nlp-basics.git
cd nlp-basics

# Install dependencies
pip install -r requirements.txt

# Download required NLTK data
python -m nltk.downloader punkt_tab stopwords averaged_perceptron_tagger_eng
```

### Usage

```bash
jupyter notebook
```

Open any notebook in the list above, run the cells, and follow along.

---

## Tech Stack

| Library | Purpose |
|---------|---------|
| [NLTK](https://www.nltk.org/) | Tokenization, stemming, POS tagging, corpora |
| [spaCy](https://spacy.io/) | Industrial-strength NLP pipelines |
| [scikit-learn](https://scikit-learn.org/) | `CountVectorizer`, `TfidfVectorizer` |
| [pyspellchecker](https://pypi.org/project/pyspellchecker/) | Spell-checking & correction |
| [contractions](https://pypi.org/project/contractions/) | Expanding English contractions |
| [Jupyter](https://jupyter.org/) | Interactive notebook environment |

---

## Project Structure

```
nlp-basics/
├── 01_word_count.ipynb
├── 02_frequency_distribution.ipynb
├── 03_tokenization.ipynb
├── 04_regex.ipynb
├── 05_text_normalization.ipynb
├── 06_text_processing.ipynb
├── requirements.txt
├── .gitignore
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── CODE_OF_CONDUCT.md
```

---

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

<div align="center">

**Made with Python**

</div>
