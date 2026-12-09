# Integrated production and distribution of organic products in polyhouse farming

Code, data and solver logs for the paper

> A. Samant and P. Palkar, *Integrated production and distribution of organic products in polyhouse farming* (revised manuscript).

The paper proposes a two-phase approach:

- **Phase 1** — a mixed-integer linear program that allocates production to polyhouse regions, assigns shipments to distribution centres (DCs) and selects transportation modes, minimising production and transportation cost (INR).
- **Phase 2** — for every polyhouse region and transportation mode selected in Phase 1, a routing model (a TSP variant) that finds the order in which the vehicle visits its DCs, minimising the load-dependent objective "distance × (payload + empty vehicle weight)", in kg·km.

## Repository contents

| File / folder | Contents |
|---|---|
| `New_Two-phase_model.ipynb` | Jupyter notebook that solves Phase 1 and Phase 2 for one instance and exports the results |
| `model.mod` | Phase 1 model (AMPL) |
| `Phase one AMPL model.run` | Minimal AMPL run file for solving Phase 1 directly in AMPL |
| `Pol*.dat` | The 19 instances reported in Table 6 of the paper (see below) |
| `DistanceBig.dat` | Road distances for the instances `Pol32`, `Pol75` and `Pol125` |
| `DistancePol.dat` | Road distances for the instances with 150–300 locations |
| `Logs/` | Gurobi logs of the Phase 1 runs reported in Table 6 (`<instance>_Phase1.log`) |
| `Polyhouse.dat` | Original (2023) data file of the first case study, in an older format. Superseded by `Pol32.dat` and not used by the current notebook; kept for reference only. |

## Requirements

- [AMPL](https://ampl.com) with the `amplpy` Python package (Phase 1)
- Gurobi 14.0.0 with a valid licence, used through AMPL (Phase 1) and `gurobipy` (Phase 2)
- Python 3 with `pyomo`, `pandas` and `openpyxl`

AMPL and Gurobi are commercial software; free academic licences are available for both.

## How to run

1. Copy the repository contents into one folder. The notebook currently expects this folder at `~/Desktop/Polyhouse`; to use another location, change `project_dir` in cell 1.
2. Open `New_Two-phase_model.ipynb`.
3. In cell 1, set `CASE_STUDY` to the instance file, e.g. `"Pol200v4.dat"`. The matching distance file is chosen automatically. Set `RUN_PHASE2 = False` to solve Phase 1 only.
4. In cell 5, set `EMPTY_WEIGHT` to the empty vehicle weights (kg) of the transportation modes in the instance (Table 5 of the paper). An instance named `Pol200v4` has 4 modes, so it needs weights for modes 1–4.
5. Run all cells.

### Solver settings

Both phases are solved with Gurobi 14.0.0 using up to 32 threads, a time limit of 7,200 seconds and a relative optimality gap tolerance of 10⁻⁴. All other parameters are kept at their default values. Gurobi is deterministic under these settings, so results are reproducible on the same hardware, except that instances which reach the time limit may terminate with slightly different gaps. The experiments in the paper were run on an Intel Xeon Gold 5318Y (2.10 GHz) server running Windows Server 2019.

## Output files

All outputs are written to `Results/` and `Logs/` inside the project folder.

| File | Contents |
|---|---|
| `Logs/<instance>_Phase1.log` | Gurobi log of Phase 1 |
| `Results/Phase1_Results_<instance>.xlsx` | Sheet `Product_Allocation`: quantity (kg) of each product from each polyhouse region to each DC by each mode. `DC_Load`: total quantity per polyhouse, mode and DC. `Vehicle_Load`: selected vehicles with their loads and capacities. `Summary`: objective (INR), solver status, time and gap |
| `Results/Phase2_Results_<instance>.xlsx` | Sheet `Route_Summary`: route, initial load, total distance and routing objective (kg·km) for each selected vehicle. `Route_Legs`: each leg of each route with its payload, distance and weight-distance |

The Phase 2 objective is in kg·km and is used only to rank routes for a vehicle; it is not converted into a monetary cost.

## Instances in Table 6

| Table 6 case | Instance file | Locations | Polyhouse regions | DCs | Products | Modes |
|---|---|---|---|---|---|---|
| 1 | `Pol32.dat` | 32 | 15 | 17 | 5 | 3 |
| 2 | `Pol75.dat` | 75 | 30 | 45 | 7 | 4 |
| 3 | `Pol125.dat` | 125 | 55 | 70 | 7 | 5 |
| 4–7 | `Pol150v3.dat` – `Pol150v6.dat` | 150 | 65 | 85 | 9 | 3–6 |
| 8–11 | `Pol200v3.dat` – `Pol200v6.dat` | 200 | 80 | 120 | 9 | 3–6 |
| 12–15 | `Pol250v3.dat` – `Pol250v6.dat` | 250 | 100 | 150 | 9 | 3–6 |
| 16–19 | `Pol300v3.dat` – `Pol300v6.dat` | 300 | 120 | 180 | 9 | 3–6 |

In the file names, the number after `Pol` is the number of locations and `v` followed by a digit is the number of transportation modes available at each polyhouse region.

The `.dat` files still contain a parameter `X_ik_min` (minimum vehicle load) from an earlier version of the model. It is no longer used by `model.mod`.

## Data sources

- **Road distances**: Google Maps.
- **Transportation tariffs** (fixed and distance-dependent costs): estimates from TruckGuru (https://www.truckguru.com), in nominal INR with no inflation adjustment.
- **Empty vehicle weights**: representative values based on Tata Motors commercial vehicle specifications.
- **Crop yields per acre**: Uttarakhand State Horticulture Department.
- **Labour wages**: National Bank for Agriculture and Rural Development (NABARD).
- **Demand**: synthetically generated weekly demand at each DC (see Section 4.1 of the paper).

Section 4.1 of the paper describes how these data are converted into model parameters.
