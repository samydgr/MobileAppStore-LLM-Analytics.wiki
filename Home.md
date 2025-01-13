# MobileAppStore-LLM-Analytics Wiki

## Overview
**MobileAppStore-LLM-Analytics** is a robust analytical tool designed for extracting insights from mobile app store data using state-of-the-art Large Language Models (LLMs). This project fine-tunes **BERT** to classify whether an app is successful or not and employs **Gemma-2-9B**, a powerful LLM, to provide in-depth analysis on why an app might fail.

## Table of Contents
1. [[Project Purpose](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#project-purpose)](#project-purpose)
2. [[Features](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#features)](#features)
3. [[System Architecture](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#system-architecture)](#system-architecture)
4. [[Installation Guide](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#installation-guide)](#installation-guide)
5. [[Usage Instructions](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#usage-instructions)](#usage-instructions)
6. [[Model Details](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#model-details)](#model-details)
7. [[Datasets](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#datasets)](#datasets)
8. [[Contribution Guidelines](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#contribution-guidelines)](#contribution-guidelines)
9. [[License](https://chatgpt.com/c/678538dc-be40-800c-9d74-bb6cac4e0222#license)](#license)

## Project Purpose
The purpose of this project is to leverage AI models for analyzing mobile app store data, providing app developers and researchers with:
- Predictive insights into app success.
- AI-driven explanations for app failure.
- User engagement analysis through advanced NLP techniques.

## Features
- **Predictive Analysis**: Fine-tunes BERT to predict app success based on metadata.
- **Failure Analysis**: Uses **Gemma-2-9B** to explain why an app might underperform.
- **Data Filtering & Exploration**: Interactive filters to analyze app metadata.
- **Visualizations**: Various data visualizations, including app pricing, ratings, and genre distribution.
- **Streamlit Dashboard**: A user-friendly interface for seamless interaction with the models.

## System Architecture
The system is structured as follows:
1. **Data Processing Layer**:
   - Extracts and preprocesses app store metadata.
   - Stores structured data for further analysis.
2. **Machine Learning Layer**:
   - Fine-tuned BERT for classification of app success.
   - Gemma-2-9B for failure explanation and insights.
3. **Frontend Layer**:
   - Streamlit UI for visualization and interaction.
4. **Storage & Deployment**:
   - CSV-based dataset handling.
   - Local or cloud-based model deployment.

## Installation Guide
### Prerequisites
Ensure that you have the following installed:
- Python 3.8+
- pip
- PyTorch
- Streamlit
- Hugging Face Transformers
- Pandas

### Setup Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/team/MobileAppStore-LLM-Analytics.git
   cd MobileAppStore-LLM-Analytics
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit application:
   ```bash
   streamlit run model.py
   ```

## Usage Instructions
1. **Navigate to Home Page**: Explore and filter app store data interactively.
2. **Data Exploration**: View statistical summaries and visualizations.
3. **App Analysis**:
   - Select an app from the dataset.
   - Generate AI-powered insights.
   - Predict success probability using fine-tuned **BERT**.
   - Receive a detailed failure analysis from **Gemma-2-9B**.

## Model Details
### Fine-Tuned BERT for Classification
- Tokenizer: `BertTokenizer`
- Model: `BertForSequenceClassification`
- Training Data: Preprocessed app store metadata.
- Purpose: Predicts whether an app will be successful or not.

### Gemma-2-9B for Failure Explanation
- Advanced NLP model providing insights on app failure.
- Evaluates app metadata, user feedback, and trends.
- Offers actionable recommendations for improvement.

## Datasets
This project utilizes publicly available Apple App Store datasets:
- **AppleStore.csv**: Contains app metadata (e.g., price, genre, rating).
- **appleStore_description.csv**: Provides descriptions of listed apps.

## Contribution Guidelines
Contributions are welcome! Follow these steps to contribute:
1. Fork the repository.
2. Create a new branch (`feature-branch`).
3. Implement changes and test them.
4. Submit a pull request for review.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.