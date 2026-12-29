# Machine Learning for Predicting Cellular Coverage in Sweden

Master's thesis in Data Science, Luleå University of Technology, 2024.

Can geographical and demographic data tell whether a location in Sweden has mobile coverage of at least 30 Mbps? This project compares a **Random Forest** and a **Neural Network** on a 250 × 250 m grid of Sweden (about 7.2 million land points), as groundwork for planning future (6G) network deployments.

## Results

Results as reported in the thesis. Test area: Kronoberg County.

| Model             | Training data             | Accuracy | Precision | Recall   | F1       |
| ----------------- | ------------------------- | -------- | --------- | -------- | -------- |
| **Random Forest** | **500,000 random points** | **0.93** | **0.67**  | **0.84** | **0.75** |
| Neural Network    | 500,000 random points     | 0.88     | 0.51      | 0.95     | 0.67     |
| Random Forest     | Jönköping County          | 0.83     | 0.40      | 0.63     | 0.49     |
| Neural Network    | Jönköping County          | 0.87     | 0.46      | 0.36     | 0.40     |

About 87% of the test points lack coverage, so a model that always predicts "no coverage" would reach 0.87 accuracy. F1-score is therefore the more informative metric.

**Key findings**

- Training on points spread across Sweden generalised much better than training on a single county.
- The Random Forest gave the best balance between precision and recall.
- The Neural Network found more of the covered points but produced more false positives.

## Data

| Feature                    | Description                                                   |
| -------------------------- | ------------------------------------------------------------- |
| `coverage_30mbps` (target) | At least 30 Mbps coverage (0/1)                               |
| `municipality`, `county`   | Official area codes                                           |
| `sea`, `lake`              | Water indicators (0/1)                                        |
| `dist_200` … `dist_60000`  | Distance (km) to the nearest town with at least N inhabitants |
| `population`               | Registered residents in the grid cell                         |

Sources: [Statistics Sweden (SCB)](https://www.scb.se) for population and urban areas, and the [Swedish Post and Telecom Authority (PTS)](https://www.pts.se) for coverage.

The data files are **not included** in this repository because of their size. To run the notebooks, place the CSV files in a `data/` folder in the repository root.

## Method

- Sea and missing points removed
- One-hot encoding of municipality and county
- Min-max scaling of numerical features (TensorFlow network)
- Class weighting to handle imbalance (16.8% of points have coverage)
- Random Forest (scikit-learn) and a neural network (TensorFlow)
- Additional experiments with automated model search (TPOT) and SMOTE oversampling

## Repository structure

```
├── notebooks/     Jupyter notebooks
├── thesis/        Thesis (PDF)
├── data/          Input data (not tracked)
├── requirements.txt
└── README.md
```

| Notebook                              | Contents                                                               |
| ------------------------------------- | ---------------------------------------------------------------------- |
| `Sweden_Cellular.ipynb`               | Map of actual coverage across Sweden                                   |
| `Cellular_map.ipynb`                  | Random Forest, trained on Jönköping County, tested on Kronoberg County |
| `Cellular_map_all_points.ipynb`       | Random Forest, trained on 500,000 random points                        |
| `Neural_Network_map_all_points.ipynb` | TensorFlow neural network, trained on random points                    |
| `Neural_Network_auto.ipynb`           | TPOT search over scikit-learn neural network (MLP) architectures       |
| `Cellular_coverage.ipynb`             | TPOT model search with SMOTE oversampling                              |

## Getting started

```bash
git clone https://github.com/Freeze-97/Machine-Learning-for-Predicting-Cellular-Coverage-in-Sweden.git
cd Machine-Learning-for-Predicting-Cellular-Coverage-in-Sweden
pip install -r requirements.txt   # Python 3.11
jupyter notebook
```

## Limitations and future work

- Hyperparameter search was limited by hardware (laptop with 8 GB RAM).
- Results are reported for one test county only.
- The random training points are drawn from all of Sweden, including the test county, so the random-point results are likely optimistic.
- No fixed random seed is used for sampling the training points.
- The models estimate coverage from current data; they do not forecast it over time.
- Possible extensions: terrain and building data, gradient boosting (e.g. XGBoost).
