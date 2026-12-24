# Persian Sentiment Analysis Using FastText and LSTM

## Project Overview

This project explores binary sentiment classification for Persian text using pre-trained FastText word embeddings and an LSTM (Long Short-Term Memory) neural network.

The model predicts one of two labels:

- **HAPPY (0):** Positive sentiment
- **SAD (1):** Negative sentiment

## Dataset

The experiment uses a Persian text-comment dataset containing the labels `HAPPY` and `SAD`.

For the reported experiment, 10,000 samples were selected from the dataset and split into:

- 75% training data
- 25% validation data

The dataset and pre-trained FastText vectors are not included in this repository. Please obtain them separately and update the file paths in the notebook before running it.

## Method

The notebook performs the following steps:

1. Loads and prepares the Persian text data.
2. Tokenizes the comments and converts them into padded sequences.
3. Loads pre-trained 300-dimensional Persian FastText word vectors.
4. Builds an embedding matrix for the tokenizer vocabulary.
5. Trains an LSTM-based binary classification model.
6. Evaluates the model and predicts sentiment for test samples and new user-provided text.

## Model Architecture

The network includes:

- An embedding layer initialized with pre-trained FastText vectors
- An LSTM layer with 64 units
- A dense layer with 32 units and ReLU activation
- A sigmoid output layer for binary classification

The FastText embedding layer is configured as non-trainable in the original experiment.

## Results

The initial notebook run reported approximately **82.84% accuracy** on the evaluation split.

**Evaluation note:** The same split was used as validation data during training and then passed to `model.evaluate()`. Therefore, this score is an initial validation result, not an independent final test score. Further evaluation on a separate held-out test set is recommended.

## Requirements

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Install the dependencies listed in `requirements.txt`.
3. Obtain the Persian dataset and the pre-trained FastText vectors separately.
4. Update the dataset and FastText file paths in the notebook to match your computer.
5. Open `persian_sentiment_analysis.ipynb` in Jupyter Notebook or Visual Studio Code.
6. Run the notebook cells in order.

The dataset and FastText vector files are intentionally excluded because of their size and separate distribution requirements.

## Future Improvements

- Add consistent Persian text normalization and preprocessing.
- Evaluate the model on an independent test set.
- Analyze misclassified examples and improve coverage of informal Persian expressions.
- Experiment with alternative model architectures and training settings.

## Author

GitHub: [Gitco23](https://github.com/Gitco23)
