# Persian Spell Checker using the Noisy Channel Model

A Persian spelling correction system implemented in Python using the **Noisy Channel Model**, **Unigram Language Model**, and **Bigram Language Model**.

## Project Overview

This project aims to detect and correct misspelled Persian words using statistical language modeling and character-level edit operations.

The system generates candidate corrections and ranks them based on language model probabilities and spelling error probabilities.

## Features

- Persian text normalization and tokenization
- Vocabulary construction from a Persian text corpus
- Unigram Language Model
- Bigram Language Model with interpolation
- Candidate generation using four edit operations:
  - Insertion
  - Deletion
  - Substitution
  - Transposition
- Noisy Channel scoring
- Top-3 correction suggestions
- Evaluation on Persian sentences containing spelling errors

## Models

### Unigram Language Model

Estimates word probabilities based on their frequencies in the training corpus.

### Bigram Language Model

Uses the previous and next words to improve correction decisions through contextual information.

### Noisy Channel Model

Combines language model probabilities and spelling error probabilities to rank candidate corrections.

## Evaluation Results

The following table shows the correction accuracy of the implemented models.

| Evaluation Set               | Model   | Top-1 Accuracy | Top-3 Accuracy |
| ---------------------------- | ------- | -------------: | -------------: |
| Part 1                       | Unigram |            96% |           100% |
| Part 1                       | Bigram  |            96% |           100% |
| Part 2                       | Unigram |            98% |           100% |
| Part 2                       | Bigram  |           100% |           100% |
| Main Test Set (312 examples) | Unigram |         89.74% |         97.76% |
| Main Test Set (312 examples) | Bigram  |         98.08% |         99.68% |

## Dataset

This project uses two external datasets:

- `corpus_fa_500k.txt`: Persian text corpus used to build the language models.
- `faspell_main.csv`: FAspell dataset used to estimate spelling error probabilities.

**The original dataset files are not included in this repository.**

To run the notebook, obtain the datasets from their original sources, subject to their usage and redistribution licenses, and place them in a folder named `data`:

```text
data/
├── corpus_fa_500k.txt
└── faspell_main.csv
```

Make sure the file paths in the notebook match this folder structure.

## Project Structure

```text
persian-spell-checker-noisy-channel/
│
├── spell_checker.ipynb
├── README.md
├── requirements.txt
│
└── results/
    ├── test_predictions.csv
    ├── test_part1.csv
    ├── part1_predictions.csv
    ├── part1_bigram_predictions.csv
    ├── test_part2.csv
    └── part2_predictions.csv
```

## Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/FatemehNasrabadi/persian-spell-checker-noisy-channel.git
```

2. Open the project directory.
3. Obtain and place the required datasets in the `data` folder.
4. Install the dependencies.
5. Open the notebook:

```bash
jupyter notebook spell_checker.ipynb
```

6. Run the notebook cells.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Regular Expressions
- Natural Language Processing

## Future Improvements

- Expanding the vocabulary
- Improving contextual correction
- Supporting words with multiple spelling errors
- Evaluating on larger and more diverse datasets
