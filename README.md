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

## Lab update 15 November 2026

`Projet_TSP_Branch_and_Bound - Kopie.ipynb` is the executed lab copy. It compares Branch and Bound, Nearest Neighbour, NN + 2-opt and random tour sampling on the same four instances. Random sampling evaluates 1,000 tours per instance with seed 42. Step 8 contains the lab conclusion.

Open this copy from the project folder or its parent and run the cells in order. It saves its outputs separately in `results_random_copy/`, including the 16-row comparison and execution settings. All code cells have saved outputs and passed their checks. The Word report retains the earlier three-method study and adds a dated lab section with random sampling, the four-method results and the conclusion.

## Required metaheuristic

Section 9 of `Projet_TSP_Branch_and_Bound - Kopie.ipynb` applies simulated annealing (recuit simule) from Chapter 6, section 3.3, pages 6-7. It uses random initial tours, random segment reversals, Metropolis acceptance and geometric cooling. Five seeds (42-46) each propose 50,000 moves per instance. All 20 runs and checks have saved outputs. The report includes the implementation, measured results and final conclusion.

Detailed results and parameters are in `results_random_copy/simulated_annealing_runs.json` and `.csv`; aggregates are in `simulated_annealing_summary.json` and `.csv`. `simulated_annealing_environment.json` records the configuration. Random tour sampling is retained as a baseline; it is not the required metaheuristic. The five-run best and mean are reported separately from the single-run baseline results.
