=======
# CS690A Project 1, Group 5: Do single-cell foundation models know where a cell lives?
Course: CS690A Computational Genomics, IIT Kanpur, 2026.

Quick start (rebuilds the report's main figure and tables from the saved results, CPU, about 5 minutes):

```bash
cd code
pip install -r requirements.txt
python -m pytest tests
python figures/build_results.py && python figures/make_tables.py && python figures/make_figures.py
```

Full reproduction (data download, embeddings, every experiment): `code/README.md`, sections 3 to 5.
>>>>>>> 8ea358e (README Updated)
