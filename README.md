# Time-dependent Ambulance Deployment using Genetic Algorithm in Montgomery County, PA

Computational Intelligence, Coursework Part A.

Machine learning forecasts where and when emergency calls will occur. A genetic algorithm (GA) then decides where the ambulances should wait in each 4-hour block of the day. Plans are scored with a simulator that includes busy ambulances and are finally replayed on the real 2020 calls.

## Problem in one paragraph
Montgomery County has 38 regular ambulance stations. Today every ambulance waits at its own station all day, although demand changes by place and time of day. Choosing a waiting cell for each of the 38 ambulances in each of 6 time blocks is a huge combinatorial problem (about 20 candidate cells per ambulance, so roughly 20^38 deployments per block). It also has to be judged under uncertainty: demand is random and ambulances are sometimes busy. This is why the method simulates many possible futures and optimises on them.

## Method (pipeline)
1. **EDA** of the raw 911 data.
2. **Preprocessing**: keep EMS calls only, remove duplicates and bad coordinates, convert to km coordinates, build 4-hour blocks, estimate station positions.
3. **Demand forecasting**: 3 km grid cells x 6 blocks. Models: baseline, Poisson regression, gradient boosting. The best one on validation data is used, with a daily gamma multiplier to represent uncertainty.
4. **Scenario simulation**: demand rate -> random daily multiplier -> Poisson calls per cell -> random arrival minutes -> random busy times.
5. **GA optimisation**: each chromosome has 38 genes (the cell where each ambulance waits, limited to 8 km from its home station). Fitness = average simulated response time.
6. **Tuning and evaluation**: tuned only on simulated 2019-based scenarios, compared against random search and hill climbing with the same budget, then replayed on the real 2020 calls.

## Data
- Source: Kaggle, "Emergency - 911 Calls: Montgomery County, PA" (`911.csv`, 663,522 rows).
- **The original raw data file is not included in this repository.** Download it and place it at `data/911.csv`.
- Time split: train 2016-2018, validation 2019, test 2020 (to 28 July 2020). The 2020 calls are not used for tuning or training.

## How to run (in this order)
| Step | Notebook | What it does | Approx. time |
|---|---|---|---|
| 1 | `data/dataset_EDA.ipynb` | EDA of the raw data | minutes |
| 2 | `data/data_preprocessing.ipynb` | Cleans data, saves `ems_preprocessed.csv` and `stations.csv` | minutes |
| 3 | `demand_forecasting.ipynb` | Trains forecasts, saves `cells.csv`, `demand_rates.csv`, `demand_meta.json` | minutes |
| 4 | `ambulance_deployment_GA.ipynb` | Scenario simulator, GA, tuning, comparison, final evaluation | about 2 hours |

Run each notebook top to bottom (Restart and Run All). Later notebooks read the files written by earlier ones from `data/preprocessed/` and `data/forecasting_results/` . Set `DATA_DIR` / `OUT_DIR` in Cell 1 of each notebook if your folder names differ.

## Requirements
Python 3, numpy, pandas, scipy, scikit-learn, matplotlib, jupyter.
All random seeds are fixed, so results should reproduce on the same data.

## Repository layout
```
data/                          911.csv (not committed), dataset_EDA.ipynb, data_preprocessing.ipynb
data/preprocessed/             files written by notebooks (3) 
data/forecasting_results/      files written by notebooks (3)
results/                       deployment_plans.csv
.gitignore
demand_forecasting.ipynb
ambulance_deployment_GA.ipynb
README.md
```

## Main results (real 2020 calls, 10 independent GA runs)
| | Average response (min) | Calls over 10 min |
|---|---|---|
| Current stations | 4.87 | 5.63% |
| GA, last year's demand | 4.41 (9.5% faster) | 3.49% |
| GA, forecast demand | 4.43 (9.1% faster) | 3.48% |

- The gain stays between 8.8% and 9.2% when the assumed speed (35-65 km/h) and busy time (30-90 min) are varied.
- The GA is far better than random search. Hill climbing with the same budget is equal or slightly better than the GA on this problem.
- The forecast did not improve placement compared with last year's average demand (it is slightly worse).

## Assumptions and limitations 
- **No real travel-time or ambulance-availability data.** Travel time = straight-line distance x 1.3 / 50 km/h; busy time is exponential with a mean of 60 minutes. These are assumptions and the results were re-tested at other values.
- **Station positions are a proxy**: the average location of the calls each station served. "Current stations" is therefore a proxy baseline.
- Fleet size (38) and candidate cells (3 km grid, 8 km move limit) are assumptions. The move limit was tested at 4, 8, 12 and 16 km.
- The 3 km grid limits the precision of response times.
- The p-values only show stability across GA random seeds, not variation in real-world conditions.
- The evaluation windows (Jan-14 Mar, 15 Mar-May, Jun-Jul 2020) were chosen with hindsight and are used for reporting only. Forecast plans use only the 7 days before each window.
- The cause of the early-June 2020 spike in calls is unknown and is not claimed.
