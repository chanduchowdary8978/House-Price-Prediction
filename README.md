# House Price Prediction

A Jupyter notebook exploring supervised regression for house-price estimation. The notebook performs exploratory data analysis, preprocessing, outlier handling, feature scaling, and compares several regression algorithms on the supplied tabular dataset.

## Models explored

The notebook includes experiments with:
- Multiple Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Ridge Regression
- K-Nearest Neighbours Regression

The workflow calculates held-out predictions and R² scores for model comparison. The notebook should be treated as an educational modeling experiment rather than a deployed property-valuation service.

## Repository contents

- `House Price Prediction-Copy1.ipynb` — end-to-end analysis and model experiments.
- `data.csv` — dataset used by the notebook.

## Run locally

```bash
git clone https://github.com/chanduchowdary8978/House-Price-Prediction.git
cd House-Price-Prediction
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook "House Price Prediction-Copy1.ipynb"
```

Run cells in order and keep `data.csv` in the notebook's working directory.

## Evaluation notes and limitations

The notebook's reported scores are tied to its particular preprocessing and train/test split; no universal accuracy or valuation guarantee is implied. For a fair comparison, fit imputers/scalers using training data only, preserve an untouched test set, and compare against a simple mean/median baseline. House prices vary by location and time, so a model trained on one dataset may not generalize to another market. A production valuation system would need temporal and geographic validation, drift monitoring, and uncertainty estimates.

---

## Visual workflow

```mermaid
flowchart TD
    A(["Housing dataset"]) --> B["Data inspection and EDA"]
    B --> C["Missing values / outlier handling"]
    C --> D["Feature preparation and scaling"]
    D --> E["Train / test split"]
    E --> F["Fit candidate regressors"]
    F --> G["Linear · Ridge · KNN"]
    F --> H["Decision Tree · Random Forest"]
    G --> I["Held-out predictions"]
    H --> I
    I --> J["Compare R² and prediction errors"]
    J --> K(["Select model for this experiment"])
    classDef data fill:#e8f1ff,stroke:#356ac3,color:#142b4d
    classDef prep fill:#f1eaff,stroke:#7952b3,color:#30204b
    classDef model fill:#fff2d9,stroke:#b7791f,color:#4a3210
    classDef result fill:#e6f5ed,stroke:#27835a,color:#153d2b
    class A data
    class B,C,D,E prep
    class F,G,H model
    class I,J,K result
```

For a leakage-safe evaluation, fit learned preprocessing only on the training partition and keep the test set untouched until comparison.
