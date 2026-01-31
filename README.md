# FocusStateEstimator

A project for estimating focus state using computer vision.

## Project Structure

- `data/`: Dataset directories
  - `raw/`: Raw images
  - `processed/`: Preprocessed images

- `notebooks/`: Jupyter notebooks for exploration and prototyping

- `src/`: Source code
  - `data_loader.py`: Data loading utilities
  - `preprocessing.py`: Image preprocessing
  - `model.py`: Model definition
  - `train.py`: Training script
  - `evaluate.py`: Evaluation script
  - `utils.py`: Utility functions

- `outputs/`: Output directories
  - `models/`: Saved models
  - `logs/`: Training logs
  - `visualizations/`: Plots and matrices

## Requirements

See `requirements.txt` for dependencies.

## Usage

1. Preprocess data: Run preprocessing scripts
2. Train model: Execute `train.py`
3. Evaluate: Use `evaluate.py`