# Predykcja odejścia klienta z banku (Churn)
[Raport](https://github.com/mateuszdrozd/bank-customer-churn-prediction/blob/main/AML_projekt.ipynb)
## Opis projektu
Projekt został zrealizowany w ramach przedmiotu **Metody walidacji modeli statystycznych**, przy wykorzystaniu języka **Python**. Głównym celem było zbudowanie i ocena stabilności modeli klasyfikacyjnych umożliwiających przewidywanie odejścia klienta z banku (churn) na podstawie jego cech demograficznych, finansowych i behawioralnych. 

Zbudowanie precyzyjnego modelu pozwala na wczesne identyfikowanie klientów ze skłonnością do odejścia, co stanowi kluczowy element strategii utrzymania klienta (retention).

## Zbiór danych
W projekcie wykorzystano rzeczywisty zbiór danych **Bank Customer Churn Prediction** (Kaggle), zawierający **10 000 obserwacji** i **12 zmiennych**.

## Zakres prac i zastosowane metody
Projekt obejmował kompleksowy proces od przygotowania danych, przez testy statystyczne, aż po walidację zaawansowanych modeli uczenia maszynowego:

* **Eksploracyjna Analiza Danych (EDA):** Czyszczenie danych, usuwanie duplikatów, kodowanie zmiennych kategorycznych oraz analiza wartości odstających.
* **Testy statystyczne:** Analiza korelacji oraz weryfikacja istotności zmiennych przy pomocy testu U Manna–Whitneya i testu chi-kwadrat.
* **Selekcja cech:** Ograniczenie wymiarowości i wybór najlepszych predyktorów przy użyciu algorytmu **Boruta** oraz miary **Mutual Information**.
* **Porównanie klasyfikatorów:** Wytrenowanie i zestawienie wyników dla 4 modeli predykcyjnych:
  * XGBoost
  * Las Losowy (Random Forest)
  * Regresja Logistyczna
  * Sieci neuronowe (Neural networks)
* **Balansowanie klas:** Ocena wpływu metod radzenia sobie z niezbalansowanym zbiorem danych: **SMOTE, ADASYN, oversampling, undersampling** w zestawieniu z danymi oryginalnymi.
* **Tuning hiperparametrów i ocena generalizacji:** Optymalizacja parametrów najlepszego modelu, kontrola zjawiska przeuczenia (overfittingu) oraz walidacja stabilności na niezależnych zbiorach: treningowym, walidacyjnym i testowym.
* **Optymalizacja progu decyzyjnego (Threshold Tuning):** Dobór optymalnego punktu odcięcia (threshold) w celu zwiększenia czułości (recall) modelu. Przesunięcie progu klasyfikacji pozwala skuteczniej wychwytywać klasę pozytywną (klientów faktycznie odchodzących z banku), co ma kluczowe znaczenie biznesowe.
* **Metryki oceny:** Analiza krzywej ROC, wysoka wartość **ROC-AUC** jako główne kryterium oceny oraz analiza macierzy pomyłek (Confusion Matrix).

## Technologie
* **Język:** Python
* **Kluczowe zagadnienia:** Klasyfikacja, Walidacja krzyżowa, SMOTE/ADASYN, Strojenie hiperparametrów, Analiza progu decyzyjnego (thresholdu.

-----------------------------------------------------------------------------------------

# Bank Customer Churn Prediction
[Raport](https://github.com/mateuszdrozd/bank-customer-churn-prediction/blob/main/AML_projekt.ipynb)
## Overview
This project was developed as part of the **Statistical Model Validation Methods** course using the **Python** programming language. The primary objective is to build, validate, and evaluate classification models capable of predicting bank customer churn based on demographic, financial, and behavioral features.

By identifying customers with a high probability of leaving, the bank can optimize its retention strategies and marketing efforts.

## Dataset
The project utilizes the real-world **Bank Customer Churn Prediction** dataset (sourced from Kaggle), which contains **10,000 observations** and **12 variables**. 

## Project Scope & Methodology
The workflow includes comprehensive data processing, statistical validation, and advanced machine learning techniques:

* **Exploratory Data Analysis (EDA) & Preprocessing:** Data cleaning, handling missing values, identifying outliers, and encoding categorical variables.
* **Statistical Testing:** Correlation analysis, Mann-Whitney U tests, and Chi-square tests to understand the statistical significance of features.
* **Feature Selection:** Identifying the most predictive variables using **Mutual Information** and the **Boruta** algorithm.
* **Model Comparison:** Training and comparing 4 distinct classifiers:
  * XGBoost
  * Random Forest
  * Logistic Regression
  * Neural networks
* **Imbalanced Data Handling:** Assessing the impact of various class-balancing techniques, including **SMOTE, ADASYN, Oversampling, Undersampling**, and comparing them against a baseline (no balancing).
* **Hyperparameter Tuning & Generalization:** Tuning parameters for the XGBoost model and analyzing learning curves to prevent overfitting. The model's generalization ability was verified by comparing results across training, validation, and independent test sets.
* **Decision Threshold Optimization:** Tuning the classification threshold (e.g., shifting the default 0.5 threshold) to maximize the recall (sensitivity) of the positive class. This is crucial in a business context to capture as many true churners as possible.
* **Model Evaluation:** Models were primarily evaluated using the **ROC-AUC** metric, supported by Accuracy, Precision, Recall, and F1-Score, supplemented by Confusion Matrices.

## Technologies Used
* **Language:** Python
* **Key Methods:** Classification, Cross-validation, SMOTE/ADASYN, Hyperparameter Tuning, Threshold Optimization.
