# Market-Basket Analysis on the IMDB Movies Dataset

This university project applies the Apriori principle to actor co-appearances in the IMDB Movies Dataset. Each movie is treated as one basket, and the values in `Star1`, `Star2`, `Star3`, and `Star4` are treated as the items in that basket.

## Dataset

- Name: IMDB Dataset of Top 1000 Movies and TV Shows
- Kaggle identifier: `harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows`
- Download method: Kaggle API during notebook execution

## Final files

- `market_basket_analysis_imdb.ipynb` - Google Colab-compatible analysis notebook
- `report.pdf` - academic report covering the architecture, method, experiments, scalability, and results
- `README.md` - setup and execution instructions

## Run in Google Colab

1. Upload `market_basket_analysis_imdb.ipynb` to Google Colab.
2. Create a Kaggle account and generate an API token from the Kaggle account settings.
3. In the private Colab session, replace only these placeholders:

```python
os.environ["KAGGLE_USERNAME"] = "xxxxxx"
os.environ["KAGGLE_KEY"] = "xxxxxx"
```

4. Run the notebook from top to bottom. It installs the Kaggle client, downloads the dataset, extracts the CSV, runs the analysis, and displays all tables and plots.
5. Restore the `xxxxxx` placeholders before sharing or committing the notebook.

Never commit real Kaggle credentials, an API token, a username/key pair, or the contents of `kaggle.json`.

## Methodology

The notebook is written as a step-by-step university analysis with short markdown explanations and small code cells. It keeps the movie title and four actor columns, removes missing or blank actor values, strips whitespace, and removes duplicate actors within each movie by building a set. Apriori is implemented manually with five short functions for basket creation, support calculation, candidate generation, level-by-level mining, and association-rule generation. Intermediate singleton, pair, triple, and quadruple results are shown before the experiments. Rules report support, confidence, and lift.

## Experiments

The required support thresholds are `0.01`, `0.02`, `0.05`, and `0.10`. A separate diagnostic support of `0.003` is clearly labeled because the required default `MIN_SUPPORT = 0.02` produces no frequent actors in this sparse dataset. Scalability is measured on 25%, 50%, 75%, and 100% of the movies with deterministic sampling.

## Result summary

The dataset produces 1,000 movie baskets and 2,709 unique actors. Robert De Niro is the most frequent actor with 17 appearances. The most frequent pair is Daniel Radcliffe with Rupert Grint, appearing in 6 baskets. The required support sweep retains 9 singleton actors at `0.01` and none at `0.02` or above. The low-support diagnostic reveals recurring franchise casts and repeated actor collaborations, but high-confidence and high-lift rules must be interpreted cautiously when their support count is small.

The complete discussion is available in `report.pdf`.
