# Gene Expression Dashboard

Explore a public gene expression dataset and find genes that change between conditions.

**Status:** in progress · Level 3 · Real data and public APIs · Project 10 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Load a public dataset from NCBI GEO (for example healthy vs. disease)
- [ ] Normalization and a simple differential expression test (t-test + fold change)
- [ ] Interactive volcano plot and heatmap
- [ ] Click a gene to see its values across samples
- [ ] Links to the Gene & Protein Lookup app

## Tech stack

- Python 3
- Streamlit
- pandas
- SciPy
- Plotly
- pytest

**Concepts:** Data cleaning, statistics, volcano plots, heatmaps

## Run locally

```bash
git clone https://github.com/ElpidioG/gene-expression-dashboard.git
cd gene-expression-dashboard
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
gene-expression-dashboard/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
