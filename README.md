# TO project — Tourist routes

**Team: Rabah Rouissa and Mouna Douniazed Ayachi**

Open `Projet_TSP_Branch_and_Bound.ipynb` in VS Code with the Jupyter extension, or in Jupyter Notebook. Select the project's Python kernel (`.venv/Scripts/python.exe`) and run all cells in order. The saved outputs are already included.

On another computer, install the dependencies with `python -m pip install -r requirements.txt`, then select that environment as the kernel. Keep the `data` folder beside the notebook.

## Contents

- `Projet_TSP_Branch_and_Bound.ipynb`: data, TSP model, Branch and Bound solver, checks and experiments.
- `Rapport_Projet_TO.docx`: report on the completed work.
- `data/istanbul`: original MATLAB files, licence and source.
- `data/tsplib`: three complete TSPLIB instances and references.
- `results`: costs, tours, CPU times, generated/pruned nodes and execution environment.

Experiments have no time limit by default. `CPU_LIMIT_SECONDS` allows an optional limit; `TIME_LIMIT` does not mean that the solution is proved optimal. Rerunning replaces saved results, and CPU times may vary.

The project concerns one guide and a closed tour. Istanbul data are preserved as published, including asymmetric distances and off-diagonal zeros. We reuse the data without reproducing the source article's genetic algorithm or combined objective.
