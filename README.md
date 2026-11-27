# Unsupervised Segmentation with K-Means and PCA

Without labels, what natural groups exist in (1) a small fitness-habits dataset and (2) US state crime statistics, and what characterizes each group? Each dataset is standardized, visualized with PCA, clustered with K-means (k chosen with the elbow method), and the clusters are profiled in original units.

> Started as coursework for INF2179 (Machine Learning with Python) at the University of Toronto, then extended and rewritten as a standalone project.

## Data
- `data/fitness.csv`: 50 people with workouts per week, session length, cardio and strength minutes, daily steps, sleep, resting heart rate and a fitness score
- `data/USArrests.csv`: 1973 arrests per 100,000 residents (murder, assault, rape) and urban population share for the 50 US states

## Approach
`StandardScaler` → PCA (2 components, for plotting only) → elbow plot → K-means (k = 3 fitness, k = 4 states) → per-cluster feature means.

## Results

**Fitness segments (k = 3):**

| Segment | People | Profile | Fitness score |
|---|---|---|---|
| Cardio-focused regulars | 18 | ~5 workouts/week, 154 min cardio, ~10,950 steps | 8.2 |
| Low-activity group | 18 | <2 workouts/week, ~5,400 steps, 6.5 h sleep, resting HR ~76 | 4.9 |
| Strength-focused lifters | 14 | ~4 long sessions/week, 157 min strength | 8.1 |

**US states (k = 4):** low-crime rural states (13), moderate-crime urban states (16), high-crime highly urban states (13), and a group of 8 Southern states with the highest murder rate but low urbanization.

![Fitness clusters](images/fitness_clusters.png)
![State clusters](images/arrests_clusters.png)

## Key findings
- Two principal components capture 96.7% of the variance in the fitness data and 86.8% in the state data, so the 2D views are faithful.
- Two different routines (cardio-heavy and strength-heavy) give similar fitness scores, while the inactive segment lags far behind.
- For the states, PC1 is overall crime level and PC2 is mostly urbanization.
- The state elbow is not sharp, so k = 4 is a judgment call.

## Run it
```bash
pip install -r requirements.txt
jupyter notebook segmentation_kmeans_pca.ipynb
```
