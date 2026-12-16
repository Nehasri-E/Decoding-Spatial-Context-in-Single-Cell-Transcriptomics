<<<<<<< HEAD
Merfish dataset - 04 models done for now 
=======
# CS690A Project 1, Group 5: Do single-cell foundation models know where a cell lives?

Team: Atharva Chouhan (261110017), Eragandula Nehasri (240384), Shubham Tyagi (261110061), Aman Anand (261110009).
Course: CS690A Computational Genomics, IIT Kanpur, 2026.

| Folder | Contents |
|---|---|
| `report/report.pdf` | final report (9 pages, course template) |
| `slides/` | presentation: `CS690_Project1_Group5_presentation.pdf` and its editable source `CS690_Project1_Group5_presentation.pptx` |
| `code/` | final code, saved result tables and the report's figures; `code/README.md` explains every file and every command |

Quick start (rebuilds the report's main figure and tables from the saved results, CPU, about 5 minutes):

```bash
cd code
pip install -r requirements.txt
python -m pytest tests
python figures/build_results.py && python figures/make_tables.py && python figures/make_figures.py
```

Full reproduction (data download, embeddings, every experiment): `code/README.md`, sections 3 to 5.
>>>>>>> 8ea358e (README Updated)
