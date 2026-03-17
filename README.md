# BBC News Classification — Deep Learning

**File:** `bbc_deep.ipynb`

## Overview
5-class text classification on the BBC News dataset using a Keras deep learning model with a trainable embedding layer.

## Key Details
- **Dataset:** BBC News — 2,225 articles, 5 categories
- **Tokenizer:** Keras `Tokenizer` (vocabulary size: 1,000 words)
- **Architecture:** `Embedding → Dense(512, ReLU) → Dense(5, Softmax)`
- **Test Accuracy:** 96.4%

## Approach
1. Tokenize and pad text sequences
2. Train Sequential model with Dense hidden layer
3. Hyperparameter search loop over learning rate and hidden units

## Results
| Metric | Value |
|--------|-------|
| Test Accuracy | **96.4%** |
