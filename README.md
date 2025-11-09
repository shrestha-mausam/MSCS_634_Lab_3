# Wine Dataset Clustering Lab

## Purpose
- Explore unsupervised clustering on the UCI Wine dataset using `scikit-learn`.
- Compare K-Means and K-Medoids performance using quantitative metrics and visualizations.
- Reflect on clustering behaviour, trade-offs, and practical considerations.

## Key Insights
- **K-Means** achieved a Silhouette Score of 0.2849 and ARI of 0.8975, showing tighter, class-aligned groupings.
- **K-Medoids** scored 0.2676 (Silhouette) and 0.7411 (ARI); medoid-based clusters were more robust to outliers but less aligned with class labels.
- PCA projections revealed K-Means forming compact spherical clusters, while K-Medoids shifted boundaries to accommodate atypical samples.

## Challenges & Decisions
- Standardization via z-score scaling was essential to avoid bias from differing feature scales.
- Installing `scikit-learn-extra` (for K-Medoids) required compiling a wheel; this informed the inclusion of the library in `requirements.txt`.
- Chose PCA (2 components) for consistent visualization across both clustering methods.

## Environment Setup
1. **Create and activate a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. **Install dependencies**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
4. Open `wine_clustering.ipynb`, run all cells, and review the metrics, plots, and discussion.

## Notebook Outputs & Documentation
- `wine_clustering.ipynb` contains four structured steps: data preparation, K-Means, K-Medoids, and visual comparison.
- `screenshots/` is reserved for capturing figures and key outputs referenced in lab submissions.


