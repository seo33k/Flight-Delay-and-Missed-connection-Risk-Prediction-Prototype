# Flight-Delay-and-Missed-connection-Risk-Prediction-Prototype

## Project overview

This prototype demonstrates a two-stage machine-learning workflow for
exploring flight arrival delays and estimating the risk that a
connecting itinerary becomes too tight after an inbound flight is
delayed.

It uses U.S. domestic flight on-time performance data for 2025 from the
U.S. Bureau of Transportation Statistics (BTS). The notebook is a
research prototype: it demonstrates the main data-processing and
modelling pipeline, rather than a complete operational system.

## What the prototype does

The notebook is organised into the following stages:

1.  **Data preparation**
    -   Locates the monthly 2025 BTS flight-performance CSV files.
    -   Combines the monthly files into a consolidated dataset.
    -   Cleans and validates selected flight fields and saves
        intermediate data in Parquet format.
2.  **Exploratory data analysis and feature engineering**
    -   Examines selected arrival-delay patterns.
    -   Creates model features from scheduled flight information,
        including scheduled-hour information.
3.  **Stage 1 --- Flight arrival-delay prediction**
    -   Predicts whether a flight will arrive at least 15 minutes late.
    -   Compares Logistic Regression, Random Forest, and XGBoost
        classifiers.
    -   Evaluates model performance using measures including precision,
        recall, F1-score, ROC-AUC, and confusion matrices.
4.  **Connection construction**
    -   Constructs simulated connecting-flight pairs at Chicago O'Hare
        International Airport (ORD).
    -   Uses May 2025 flights and matches inbound and outbound flights
        by airline and connection date within the prototype's
        connection-window rules.
5.  **Stage 2 --- Missed-connection risk estimation**
    -   Uses the constructed connection pairs to create an at-risk
        target.
    -   Incorporates Stage 1's predicted inbound-flight delay
        probability as a feature.
    -   Compares rule-based and machine-learning approaches, including
        XGBoost, using grouped validation.

**Important interpretation note:** The prototype does not have passenger
booking or confirmed passenger-level missed-connection records. Its
Stage 2 target is a proxy based on whether the inbound flight's actual
arrival delay reduces the available connection buffer below the
prototype's 45-minute threshold. Therefore, its output estimates
connection risk under this definition; it does not verify that a
passenger actually missed a flight.

## Technologies used

-   **Python** --- programming language.
-   **Google Colab** --- notebook execution environment and Google Drive
    access.
-   **Jupyter Notebook (`.ipynb`)** --- interactive project workflow.
-   **NumPy** --- numerical operations.
-   **pandas** --- data loading, cleaning, transformation, and analysis.
-   **PyArrow** --- Parquet storage and metadata inspection.
-   **Matplotlib** and **Seaborn** --- data visualisation.
-   **scikit-learn** --- preprocessing, train/test splitting, grouped
    validation, Logistic Regression, Random Forest, and evaluation
    metrics.
-   **XGBoost** --- gradient-boosted classification model.

## How to run the prototype

### 1. Prepare the environment

The notebook is designed to run in **Google Colab**. Upload or open
`Flight_Delay_Missed_Connection_Prototype_Cleaned.ipynb` in Colab.

The notebook imports the libraries listed above. If Colab reports that a
dependency is missing, install it in a notebook cell before running the
imports. For example:

``` python
!pip install numpy pandas pyarrow matplotlib seaborn scikit-learn xgboost
```

### 2. Obtain and prepare the dataset

Obtain the 2025 monthly U.S. flight on-time performance CSV files from
the **U.S. Bureau of Transportation Statistics (BTS) TranStats** data
archive.

Place the monthly CSV files in a folder named `datacsv` inside the
prototype project directory. The notebook searches for files matching
this pattern:

``` text
On_Time_Reporting_Carrier_On_Time_Performance_(1987_present)_2025_*.csv
```

The notebook's configured Google Drive project directory is:

``` text
MyDrive/
└── Colab Notebooks/
    └── Flight Delay and Missed-connection Risk Prediction Using Ensemble ML/
        └── prototype/
            ├── datacsv/
            │   ├── On_Time_Reporting_Carrier_On_Time_Performance_(1987_present)_2025_*.csv
            │   └── ...
            └── parquet/
```

Create the folders if they do not already exist. The notebook creates
the `parquet` folder automatically, but the source CSV files must be
available in `datacsv`.

If your Google Drive folder structure is different, edit `project_dir`
in the **Environment Setup** cell so that it points to your prototype
folder. Keep the source CSV files in the `datacsv` subfolder.

### 3. Mount Google Drive

Run the **Environment Setup** cell. When prompted, authorise Google
Colab to access your Google Drive.

### 4. Run the notebook in order

Run the notebook cells from top to bottom. The workflow depends on
variables and intermediate datasets created in earlier sections, so
running cells out of order may cause errors.

The notebook will: - check for the monthly CSV files; - combine and
prepare the flight data; - save intermediate Parquet datasets in the
`parquet` folder; - perform exploratory analysis and train the Stage 1
models; - construct the ORD connecting-flight dataset; and - train and
evaluate the Stage 2 risk model.

### 5. Review the results

Review the printed model-comparison metrics, confusion matrices,
threshold comparisons, and grouped validation results in the notebook
outputs.

The notebook's outputs are intended to demonstrate the prototype
pipeline. Model results should be interpreted in light of the
prototype's data scope and the proxy definition used for Stage 2.

## Project objectives

The prototype supports the following project objectives:

1.  **Prepare reliable flight data** by combining and cleaning monthly
    BTS on-time performance records for U.S. domestic flights in 2025.
2.  **Explore flight-delay patterns** and engineer suitable features
    from information available before departure.
3.  **Develop and compare arrival-delay classifiers** using Logistic
    Regression as a baseline and Random Forest and XGBoost as
    ensemble-based alternatives.
4.  **Construct plausible connecting itineraries** from public flight
    data by pairing inbound and outbound flights at a shared airport
    within defined connection-window rules.
5.  **Estimate missed-connection risk** using a derived connection-level
    target and Stage 1's predicted inbound-delay probability.
6.  **Evaluate the models appropriately** using classification metrics
    that provide more insight than accuracy alone, particularly where
    outcome classes are imbalanced.

## Prototype scope and limitations

-   The current connection-construction demonstration focuses on **ORD**
    and **May 2025**.
-   The data represents simulated connections derived from public flight
    records, not actual passenger booking itineraries.
-   The Stage 2 at-risk label is a **45-minute-buffer proxy**, not a
    confirmed passenger missed-connection outcome.
-   The prototype is not a real-time prediction service and is not
    deployed for operational airline use.
-   International connections, live data integration, and paid or
    airline-owned minimum-connection-time data are outside the current
    prototype scope.

Further model development, broader airport coverage, additional
features, and expanded validation can be considered in the full project
implementation.
