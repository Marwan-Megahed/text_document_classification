# text_document_classification

Project Overview
The primary goal of this project is to build a robust model that can accurately classify Arabic text based on its functional dimension or label. The notebook uses a variety of machine learning algorithms and leverages advanced NLP techniques to handle the specific characteristics of the Arabic language. The project addresses data imbalance by using a Random Under Sampler to ensure the model performs well across all categories.

Dependencies
The following Python libraries are required to run this notebook:

pandas

numpy

matplotlib

seaborn

scikit-learn

nltk

imblearn

datasets

re

string

Dataset
The project uses a dataset loaded from the Hugging Face library, specifically zeydferhat/arabic_functional_text_dimensions. This dataset contains 2,380 text entries with the following key columns:

Text: The Arabic text to be classified.

label: The corresponding category for the text, such as Legal, Instruct, Personal, flippant, and report.

Methodology
The project follows a standard machine learning pipeline:

Data Loading and Cleaning: The dataset is loaded and checked for missing values, confirming that no null entries exist. The index column is then dropped, keeping only the text and label columns.

Feature Extraction: The text data is converted into a numerical format using the TF-IDF Vectorizer (TfidfVectorizer), which represents the importance of words in the corpus.

Handling Imbalance: The notebook uses a RandomUnderSampler to address the class imbalance within the dataset, creating a more balanced training environment for the models.

Model Training and Tuning: A pipeline is constructed to streamline the vectorization and model training process. The notebook uses GridSearchCV to perform hyperparameter tuning and find the optimal parameters for a Logistic Regression model, which is identified as the best-performing model.

Model Evaluation: The performance of the best model is evaluated using a confusion matrix and a classification report, which provides key metrics like precision, recall, and F1-score for each text category.

Results
The final output of the notebook includes the optimal parameters found for the Logistic Regression model and a detailed classification report showcasing its performance across all categories.
