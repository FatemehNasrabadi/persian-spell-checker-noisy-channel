# Persian Spell Checker using the Noisy Channel Model

A Persian spelling correction system implemented in Python using the **Noisy Channel Model**, Unigram Language Model, and Bigram Language Model.

## Project Overview

This project aims to detect and correct misspelled Persian words using statistical Natural Language Processing (NLP) techniques.

The system generates candidate corrections based on single-character edit operations and ranks them using language probabilities and error probabilities.

## Features

- Persian text normalization and tokenization
- Vocabulary construction from a Persian text corpus
- Unigram Language Model
- Bigram Language Model with interpolation
- Candidate generation using four edit operations:
  - Insertion
  - Deletion
  - Substitution
  - Adjacent transposition
- Error model estimation using FAspell data
- Add-k smoothing
- Noisy Channel candidate ranking
- Sentence-level spelling correction using context
- Top-3 correction suggestions
- Evaluation and comparison of Unigram and Bigram models


## Models

### 1. Unigram Language Model

The Unigram model estimates the probability of a word based on its frequency in the training corpus.

### 2. Bigram Language Model

The Bigram model uses neighboring words to estimate contextual probabilities and improve correction decisions.

### 3. Noisy Channel Model

Candidate words are ranked by combining:

- Language Model probability: P(w)
- Error Model probability: P(x | w)

The system selects the candidate with the highest combined score.

## Dataset

This project uses two external datasets:

1. **Persian Text Corpus (`corpus_fa_500k.txt`)**  
   Used to build the vocabulary and train the Unigram and Bigram language models.

2. **FAspell Dataset (`faspell_main.csv`)**  
   Used to estimate spelling error probabilities and train the error model.

### Dataset Setup

The original dataset files are not included in this repository.

To run the project:

1. Obtain the datasets from their original sources, subject to their usage and redistribution licenses.
2. Create a folder named `data` in the project directory.
3. Place both dataset files inside the `data` folder.

The project directory should look like this:

```text
persian-spell-checker-noisy-channel/
│
├── data/
│   ├── corpus_fa_500k.txt
│   └── faspell_main.csv
│
├── spell_checker.ipynb
├── README.md
├── requirements.txt
└── results/
    ├── test_part1.csv
    ├── part1_predictions.csv
    ├── part1_bigram_predictions.csv
    ├── test_part2.csv
    ├── part2_predictions.csv
    └── test_predictions.csv
```

**Important:** The dataset files must be placed in the `data` folder before running the notebook. Make sure the file paths in the notebook match this folder structure.

The project uses:

- A Persian text corpus for language modeling.
- FAspell data for estimating spelling error probabilities.

Dataset redistribution depends on the original dataset licenses.

## Evaluation

The models were evaluated on Persian misspelled-word examples.

| Evaluation Set | Model   | Top-1 Accuracy | Top-3 Accuracy |
| -------------- | ------- | -------------: | -------------: |
| Part 1         | Unigram |            96% |           100% |
| Part 1         | Bigram  |            96% |           100% |
| Part 2         | Unigram |            98% |           100% |
| Part 2         | Bigram  |           100% |           100% |
| Main Test Set  | Unigram |         89.74% |         97.76% |
| Main Test Set  | Bigram  |         98.08% |         99.68% |

*Note: The main test set contains 312 usable sentence examples. The Part 1 and Part 2 results are reported separately.*

## Project Structure

```text
persian-spell-checker-noisy-channel/
│
├── spell_checker.ipynb
├── test_part1.csv
├── part1_predictions.csv
├── part1_bigram_predictions.csv
├── test_part2.csv
├── part2_predictions.csv
├── test_predictions.csv
├── README.md
└── requirements.txt
```

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- numpy

## How to Run

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:

   ```bash
   jupyter notebook spell_checker.ipynb
   ```

4. Run the notebook cells sequentially.

## Technologies

- Python
- Pandas
- Jupyter Notebook
- Natural Language Processing
- Statistical Language Models

## Future Improvements

- Supporting edit distance greater than one.
- Improving correction of rare and out-of-vocabulary words.
- Expanding the training corpus.
- Evaluating on independent and larger Persian test datasets.
- Improving contextual correction.

---

**Project:** Persian Spell Checker using the Noisy Channel Model
**Language:** Python
**Domain:** Natural Language Processing (NLP)
