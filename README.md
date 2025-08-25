# LSTM-RNN-Next-Word-Prediction

## Overview

This project implements and compares advanced sequence modeling architectures (LSTM & RNN) for next word prediction using a text corpus (Shakespeare's Hamlet). It includes a full data processing pipeline, modular code, and clear Jupyter notebook documentation.

---

## Project Structure

- `app.py`: Main application logic.
- `experiemnts.ipynb`: Jupyter Notebook (model training, evaluation, visualization, and architectural comparison).
- `hamlet.txt`: Raw dataset used for training and testing.

---

## Data Processing

- Text cleaning, tokenization, sequence generation for training input/output.
- Transformation of raw text into sequences of words for model input.
- One-hot encoding or embedding for word representation.

---

## Neural Network Architectures

- **RNN**: Baseline Recurrent Neural Network for sequential modeling.
- **LSTM**: Long Short-Term Memory used to handle long-term dependencies efficiently.
- (You can add GRU or variations as you expand!)

Both models are trained to predict the next word in a sequence from the input corpus.

---

## Usage

1. Clone the repo:
git clone https://github.com/Zaidzayn/LSTM-RNN-Next-Word-Prediction-.git
cd LSTM-RNN-Next-Word-Prediction-
2. Install dependencies (recommend using virtual env):
pip install -r requirements.txt
3. Run experiments in the notebook or execute the main app file.

---

## Results

- Model performance is compared through accuracy and loss curves.
- Sample predictions included in the notebook for demonstration.

---

## In-Depth Architecture Insights

- Detailed comparison between RNN and LSTM: strengths, weaknesses, and suitability for NLP tasks.
- Explanation of gates in LSTM and how they help overcome RNN limitations.
- Discussion of why certain preprocessing steps (like tokenization and padding) are critical for sequence models.

---

## Contact

**Mohammed Zaid**  
Email: mohammadzaid27478@gmail.com

