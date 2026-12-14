# Integrated production and distribution of organic products in polyhouse farming

Code, data, solver logs and results for the paper

> A. Samant and P. Palkar, *Integrated production and distribution of organic products in polyhouse farming* (revised manuscript).

The paper proposes a two-phase approach:

- **Phase 1** — a mixed-integer linear program that allocates production to polyhouse regions, assigns shipments to distribution centres (DCs) and selects transportation modes, minimising production and transportation cost (INR).
- **Phase 2** — for every polyhouse region and transportation mode selected in Phase 1, a routing model (a TSP variant) that finds the order in which the vehicle visits its DCs, minimising the load-dependent objective "distance × (payload + empty vehicle weight)", in kg·km.

## Repository contents

```
├── New_Two-phase_model.ipynb   notebook that solves Phase 1 and Phase 2 for one instance
├── model.mod                   Phase 1 model (AMPL)
├── Data/                       the 19 instances of Table 6 (Pol32.dat … Pol300v6.dat)
│                               and the road distances (DistanceBig.dat, DistancePol.dat)
├── requirements.txt            Python packages
├── Logs/
│   ├── Phase1/                 <instance>_Phase1.log: Gurobi log of Phase 1
│   └── Phase2/<instance>/      <instance>_<polyhouse>_<mode>.log: Gurobi log of each routing model
└── Results/
    ├── Phase1/                 Phase1_Results_<instance>.xlsx
    └── Phase2/                 Phase2_Results_<instance>.xlsx
```

`Logs/` and `Results/` contain the logs and result files of the runs reported in the paper, for all 19 instances.

`DistanceBig.dat` is used for the instances `Pol32`, `Pol75` and `Pol125`, and `DistancePol.dat` for the instances with 150–300 locations; the notebook picks the right file automatically.

## Requirements

- [AMPL](https://ampl.com) with the `amplpy` Python package and its Gurobi module (Phase 1; Gurobi 14.0.0 in the paper)
- Gurobi's Python interface `gurobipy` (Phase 2; Gurobi 12.0.1 in the paper) and a valid Gurobi licence
- Python 3 with the packages in `requirements.txt` (`pip install -r requirements.txt`)

AMPL and Gurobi are commercial software; free academic licences are available for both.

## How to run

1. Clone or download the repository.
2. Open `New_Two-phase_model.ipynb` from the repository root, so that the notebook finds `model.mod` and the `Data/` folder.
3. In the configuration cell, set `CASE_STUDY` to an instance file in `Data/`, e.g. `"Pol200v4.dat"`. Set `RUN_PHASE2 = False` to solve Phase 1 only.
4. In the Phase 2 formulation cell, set `EMPTY_WEIGHT` to the empty vehicle weights of the transportation modes in the instance. The cell lists the values for three to six modes (Table 5 of the paper); an instance named `Pol200v4` has four modes.
5. Run all cells. Each run deletes the previous log of the same instance, so every log contains a single solve.

### Solver settings

Phase 1 is solved with Gurobi 14.0.0 through AMPL, and Phase 2 with Gurobi 12.0.1 through `gurobipy`. Both use a time limit of 7,200 seconds per model and a relative optimality gap tolerance of 10⁻⁴, and Gurobi uses up to 32 threads. All other parameters are kept at their default values. Gurobi is deterministic under these settings, so results are reproducible on the same hardware, except that instances which reach the time limit may terminate with slightly different gaps. The experiments in the paper were run on an Intel Xeon Gold 5318Y (2.10 GHz) server running Windows Server 2019.

## Output files

| File | Contents |
|---|---|
| `Logs/Phase1/<instance>_Phase1.log` | Gurobi log of Phase 1 |
| `Logs/Phase2/<instance>/<instance>_<polyhouse>_<mode>.log` | Gurobi log of one Phase 2 routing model |
| `Results/Phase1/Phase1_Results_<instance>.xlsx` | `Product_Allocation`: quantity (kg) of each product sent from each polyhouse region to each DC by each mode. `DC_Load`: total quantity per polyhouse, mode and DC. `Vehicle_Load`: every polyhouse–mode pair with its selection, load and capacity. `Summary`: total cost (INR), solver status, time and gap |
| `Results/Phase2/Phase2_Results_<instance>.xlsx` | `Overall_Summary`: totals over all routing models (objective, distance, times, gap). `Route_Summary`: route, initial load, distance, objective (kg·km), time and gap of each routing model. `Route_Legs`: each leg of each route with its payload, distance and weight-distance |

Shipment quantities are continuous and are reported unrounded. The Phase 2 objective is in kg·km and is used only to rank routes for a vehicle; it is not converted into a monetary cost.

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

In the file names, the number after `Pol` is the number of locations and the digit after `v` is the number of transportation modes available at each polyhouse region.

## Data sources

- **Road distances**: Google Maps.
- **Transportation tariffs** (fixed and distance-dependent costs): estimates from TruckGuru (https://truckguru.co.in), in nominal INR with no inflation adjustment.
- **Empty vehicle weights**: representative values based on Tata Motors commercial vehicle specifications.
- **Demand**: synthetically generated weekly demand at each DC; its magnitude is checked against market arrival data (APMC Azadpur and markets in Uttarakhand).
- **Yields and production costs**: representative estimates, checked against published studies of protected cultivation and cultivation-cost data.

Section 4.1 of the paper describes how these data are converted into model parameters and gives the references.

## License

The code in this repository (the notebook and `model.mod`) is released under the MIT License; see `LICENSE`.

The distance matrices and transportation cost estimates in `Data/` are derived from Google Maps and TruckGuru. They are provided only to reproduce the results in the paper and remain subject to the terms of those services; the MIT License does not apply to them.
