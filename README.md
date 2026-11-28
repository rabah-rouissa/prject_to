# TO project — Tourist routes

**Team: Rabah Rouissa and Mouna Douniazed Ayachi**

Open `Projet_TSP_Branch_and_Bound.ipynb` in VS Code with the Jupyter extension, or in Jupyter Notebook. Select the project's Python kernel (`.venv/Scripts/python.exe`) and run all cells in order. The saved outputs are already included.

On another computer, install the dependencies with `python -m pip install -r requirements.txt`, then select that environment as the kernel. Keep the `data` folder beside the notebook.

## Current lab — genetic algorithms

Open the main notebook and go to section 13 for the latest assignment. It compares all eight combinations of parent selection, crossover and replacement on kroA200 and kroB200. Each variant uses five seeds per instance and the same evaluation budget. The notebook displays each run's best cost, published TSPLIB BKS and percentage gap, then ranks the variants by mean gap.

The 80 runs, including complete tours, are in `results_random_copy/genetic_runs.csv` and `.json`. The eight-variant ranking is in `results_random_copy/genetic_summary.csv` and `.json`. The Word report covers the earlier work through the LKH bonus. Section 13 of the notebook is the report for the genetic algorithm lab.

## Contents

- `Projet_TSP_Branch_and_Bound.ipynb`: consolidated, executed notebook with the mathematical model, Branch and Bound, Nearest Neighbour, NN + 2-opt, random sampling, simulated annealing, checks and comparisons.
- `Rapport_Projet_TO.docx`: report on the completed work.
- `data/istanbul`: original MATLAB files, licence and source.
- `data/tsplib`: six complete TSPLIB instances and references.
- `results`: costs, tours, CPU times, generated/pruned nodes and execution environment.

The original four exact-method checks run without a time limit. The TP2 comparison uses burma14 (14 sites), eil51 (51 sites), kroA200 (200 sites), plus the Istanbul case. Branch and Bound has a 60-second CPU budget in this comparison. The completed small and Istanbul exact runs are reused; both finish within the budget. `TIME_LIMIT` means optimality was not proved. Heuristic timings include construction and, for NN + 2-opt, improvement.

The original exact results are in `results/results.csv` and `results/results.json`. The 12 comparison rows, including tours, costs, elapsed time, CPU time and statuses, are in `results/comparison_results.csv` and `results/comparison_results.json`. All outputs are already saved in the notebook. Running everything takes a few minutes; rerunning replaces measurements and can change time-limited results. The report describes the saved execution.

The project concerns one guide and a closed tour. Istanbul data are preserved as published, including asymmetric distances and off-diagonal zeros. We reuse the data without reproducing the source article's genetic algorithm or combined objective.

## Lab update 15 November 2026

`Projet_TSP_Branch_and_Bound.ipynb` is the consolidated lab notebook. It compares Branch and Bound, Nearest Neighbour, NN + 2-opt and random tour sampling on the same four instances, then applies simulated annealing in section 9. Random sampling evaluates 1,000 tours per instance with seed 42.

Open the main notebook from the project folder or its parent and run the cells in order. Its saved baseline and simulated-annealing outputs are kept in `results_random_copy/`; the earlier three-method results remain in `results/`. The Word report presents the corresponding experimental protocol, results and conclusions.

## Required metaheuristic

Section 9 of `Projet_TSP_Branch_and_Bound.ipynb` applies simulated annealing (recuit simule) from Chapter 6, section 3.3, pages 6-7. It uses random initial tours, random segment reversals, Metropolis acceptance and geometric cooling. Five seeds (42-46) each propose 50,000 moves per instance. All 20 runs and checks have saved outputs. The report includes the implementation, measured results and final conclusion.

Detailed results and parameters are in `results_random_copy/simulated_annealing_runs.json` and `.csv`; aggregates are in `simulated_annealing_summary.json` and `.csv`. `simulated_annealing_environment.json` records the configuration. Random tour sampling is retained as a baseline; it is not the required metaheuristic. The five-run best and mean are reported separately from the single-run baseline results.

## Large-instance bonus improvement

Section 10 of `Projet_TSP_Branch_and_Bound.ipynb` applies iterated 2-opt with perturbations to kroA200, starting from the NN + 2-opt incumbent. Three seeds, tours and summary results are saved in `results_random_copy/large_instance_ils_runs.json` and `large_instance_ils_summary.json` (CSV copies are included). The saved best cost is 29599, with a 0.79% gap to the BKS of 29368.

## Reaching the large-instance BKS

Section 11 of `Projet_TSP_Branch_and_Bound.ipynb` runs LKH-3 through `elkai` on kroA200 and validates the returned route against the project matrix. The saved ten-run result reaches the published BKS of 29368. Route and timing are in `results_random_copy/kroA200_lkh.json`. The recorded run used CPython 3.13; see the notebook for the optional dependency and rerun note.

## Comparaison des essais kroA200

La section 12 du notebook et la dernière section du rapport comparent les essais jusqu’au BKS et incluent un graphique de progression. Les valeurs sont aussi enregistrées dans `results_random_copy/kroA200_trial_comparison.csv` et `.json`; le graphique est `results_random_copy/kroA200_trial_progress.png`.
