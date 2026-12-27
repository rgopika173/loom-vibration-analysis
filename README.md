# Loom Vibration Analysis

## Project Overview
This project focuses on analyzing loom vibration conditions using sound recordings and machine learning techniques. It uses audio recordings collected from looms to identify different operating conditions.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Librosa
- Scikit-learn
- Random Forest Classifier

## Dataset
The project uses `loom_recordings_sep2026.csv` and WAV audio recordings.

## Feature Extraction
Three audio features are extracted from each recording:

1. **RMS (Root Mean Square):** Measures the average strength of the audio signal.
2. **Peak:** Measures the maximum amplitude of the audio signal.
3. **Peak/RMS:** Represents the ratio between peak amplitude and RMS.

## Machine Learning Model
A Random Forest Classifier from Scikit-learn is used to classify loom operating conditions based on the extracted audio features.

The dataset is divided into:
- 80% Training Data
- 20% Testing Data

## Model Evaluation
The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Files
- `loom_vibration_starter.ipynb` – Python notebook containing the analysis.
- `loom_recordings_sep2026.csv` – Original recording information and labels.
- `sound_features.csv` – Extracted audio features (if generated).

## Conclusion
This project demonstrates the use of audio signal processing and machine learning for analyzing loom operating conditions. It explores how sound-based features can help distinguish different loom conditions.