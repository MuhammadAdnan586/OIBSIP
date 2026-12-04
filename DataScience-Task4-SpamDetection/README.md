# Email / SMS Spam Detection with Machine Learning

**Oasis Infobyte SIP | Data Science Track | Task 4**

## Objective
Build an NLP classifier that separates spam from legitimate (ham) messages.

## Dataset
SMS Spam Collection (`spam.csv`): 5,574 messages, 403 exact duplicates removed, leaving 5,171 (about 87% ham, 13% spam).

## What the notebook covers
- Class distribution check and message-length analysis
- Preprocessing: lowercase, remove punctuation and digits, remove stopwords
- TF-IDF features (unigrams and bigrams), with an explanation of what TF-IDF measures
- Stratified 80/20 split; duplicates removed first to avoid leakage
- Models: Multinomial Naive Bayes, Logistic Regression, Linear SVM
- Accuracy, precision, recall, F1, confusion matrices, classification reports
- Discussion of why recall matters for spam detection
- Bonus: WordClouds for spam and ham, top spam-indicating words
- Error analysis and a quick prediction function for new messages

## Results
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Multinomial Naive Bayes | 0.9836 | 0.9672 | 0.9008 | 0.9328 |
| Logistic Regression | 0.9749 | 0.9008 | 0.9008 | 0.9008 |
| Linear SVM | 0.9816 | 0.9444 | 0.9084 | 0.9261 |

**Best model:** Multinomial Naive Bayes.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn wordcloud jupyter
jupyter notebook spam_detection.ipynb
```

## Files
- `spam_detection.ipynb`: full analysis with outputs
- `spam.csv`: dataset
- `README.md`: this file
