# NLP Project  

## Case 1 – Text Mining & Classification  
This case uses a dataset called **`threads_reviews.csv`**, which contains text reviews and ratings.  
- Reviews are preprocessed (tokenization, stopword removal, lemmatization, POS tagging, frequency distribution).  
- Ratings are converted into labels:  
  - `pos` → rating > 3  
  - `neg` → rating ≤ 3  
- Features extracted with **TF-IDF**.  
- Classification with **Naïve Bayes** (accuracy ≥ 80%).  
- Model can be saved and loaded with **pickle**.  
- Includes a simple menu interface for testing different NLP functions.  

## Case 2 – Grammar Parsing (CFG)  
This case demonstrates grammar parsing using **NLTK Context-Free Grammar (CFG)**.  
- A small grammar is defined with rules for nouns, verbs, determiners, and prepositions.  
- Six example sentences (e.g., *The farmer loaded the cart with sand*) are parsed.  
- Parse trees are generated to show the sentence structure.  

## Requirements  
- Python 3  
- nltk  
- scikit-learn  
- pandas  