# TO project — Tourist routes

**Team: Rabah Rouissa and Mouna Douniazed Ayachi**

Open `Projet_TSP_Branch_and_Bound.ipynb` in VS Code with the Jupyter extension, or in Jupyter Notebook. Select the project's Python kernel (`.venv/Scripts/python.exe`) and run all cells in order. The saved outputs are already included.

On another computer, install the dependencies with `python -m pip install -r requirements.txt`, then select that environment as the kernel. Keep the `data` folder beside the notebook.

## Contents

- `Projet_TSP_Branch_and_Bound.ipynb`: mathematical TSP model, Branch and Bound, Nearest Neighbour, NN + 2-opt, checks and executed comparisons.
- `Rapport_Projet_TO.docx`: report on the completed work.
- `data/istanbul`: original MATLAB files, licence and source.
- `data/tsplib`: five complete TSPLIB instances and references.
- `results`: costs, tours, CPU times, generated/pruned nodes and execution environment.

The original four exact-method checks run without a time limit. The TP2 comparison uses burma14 (14 sites), eil51 (51 sites), kroA200 (200 sites), plus the Istanbul case. Branch and Bound has a 60-second CPU budget in this comparison. The completed small and Istanbul exact runs are reused; both finish within the budget. `TIME_LIMIT` means optimality was not proved. Heuristic timings include construction and, for NN + 2-opt, improvement.

The original exact results are in `results/results.csv` and `results/results.json`. The 12 comparison rows, including tours, costs, elapsed time, CPU time and statuses, are in `results/comparison_results.csv` and `results/comparison_results.json`. All outputs are already saved in the notebook. Running everything takes a few minutes; rerunning replaces measurements and can change time-limited results. The report describes the saved execution.

The project concerns one guide and a closed tour. Istanbul data are preserved as published, including asymmetric distances and off-diagonal zeros. We reuse the data without reproducing the source article's genetic algorithm or combined objective.
