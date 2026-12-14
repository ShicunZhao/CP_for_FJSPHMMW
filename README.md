# Constraint Programming (CP) Formulation and Benchmark Instances for FJSPHMMW

This repository provides the executable IBM ILOG CP Optimizer (OPL) formulation, MATLAB driver and validation scripts, and benchmark input instances for the dual-resource-constrained flexible job shop scheduling problem with heterogeneous operation modes and multi-worker collaboration (**FJSPHMMW**).

## Repository Structure

```text
.
├── CP_Model.mod                         # IBM ILOG CP Optimizer (OPL) scheduling model
├── CP_Runner.mod                        # OPL flow-control runner (solver settings and output export)
├── Main_CP_ThreeObjectives.m            # Main MATLAB driver for the 28 Mk/DP instances (3 single objectives)
├── Solve_One_Case_CP.m                  # Single-run MATLAB-to-OPL solver interface
├── Build_CP_Data.m                      # Converts parsed instances into OPL mode/allocation tuples
├── Data_Read_CP.m                       # Strict parser for Problem_XX.txt instance files
├── Write_CP_Model_Data.m                # OPL .dat writer for CP_Model.mod
├── Write_CP_Runner_Data.m               # OPL .dat writer for CP_Runner.mod
├── Parse_CP_Summary.m                   # Parses OPL summary metrics (status, bound, gap, time, objectives)
├── Validate_CP_Solution.m               # Independent post-solve feasibility and objective verifier
├── Locate_OPLRun_1210.m                 # Locates and checks IBM OPL 12.10 oplrun.exe
├── Check_DataSet_28_CP_Data.m           # Offline data and model-construction check across all 28 instances
├── Test_CP_Problem01_ThreeObjectives.m  # Short end-to-end smoke test on Problem_01.txt (30 s per objective)
├── small-scale instance in Sec5.3/      # 13 small-scale instances (Problem_01.txt - Problem_13.txt)
└── instance for MK DP/                  # 28 adapted Mk/DP instances (Problem_01.txt - Problem_28.txt)
```

## Software Requirements

- **MATLAB** (tested with R2023b)
- **IBM ILOG CPLEX Optimization Studio 12.10** (`oplrun.exe` invoking IBM CP Optimizer 12.10.0.0)

## Benchmark Instance Sets

All `.txt` files in both instance folders share the same format parsed by `Data_Read_CP.m`:

- Line 1: `N M W` (number of jobs, machines, and workers)
- Each subsequent job line begins with `H(i)` (number of operations of job `i`), followed by operation records:
  - **Machine-worker collaborative operation (`delta = 0`)**: `0 combinationCount (machine worker baseTime) ...`
  - **Worker-only operation (`delta = 1`)**: `1 combinationCount (worker baseTime) ...`
- For a team of $r$ qualified workers ($1 \le r \le r^{\max}_{i,j}$), processing time follows the sublinear collaboration law $t(r) = \lceil t_1 / (1 + \beta(r-1)) \rceil$ with baseline $\beta = 0.7$.

### 1. `small-scale instance in Sec5.3/` (13 instances)
- Contains `Problem_01.txt` to `Problem_13.txt` (corresponding to `J2M2W2` through `J5M4W4` in Section 5.3 of the manuscript and Section S.3 of the Supplementary Material).
- Power parameters: $E_k^O = 4$, $E_k^I = 1$ for every machine $k$.
- Weighted-sum directions: $(1,0,0)$, $(0,1,0)$, $(0,0,1)$, $(0.5,0.5,0)$, $(0.5,0,0.5)$, $(0,0.5,0.5)$, and $(1/3,1/3,1/3)$, with zero components augmented by $\epsilon = 10^{-8}$ in CP Optimizer to exclude weakly Pareto-optimal solutions.

### 2. `instance for MK DP/` (28 instances)
- Contains `Problem_01.txt` to `Problem_28.txt`, corresponding to the 10 adapted Brandimarte instances (`Mk01`–`Mk10`, `Problem_01`–`Problem_10`) and 18 adapted Dauzere-Peres and Paulli instances (`DP01`–`DP18`, `Problem_11`–`Problem_28`).
- Team-size upper bound: `MaxCrew = 3`.
- Machine processing powers `PPP(1:M)` are defined in `Main_CP_ThreeObjectives.m`, with idle powers `PPI = PPP / 4`.

## CP Model and Solver Configuration

- **Model (`CP_Model.mod`)**: Uses a three-level interval hierarchy (`opItv`, `modeItv`, `allocItv`), `endBeforeStart` for job precedence, standard `alternative` for mode selection, generalized cardinality `alternative(modeItv[md], allocItv, crew)` for exact multi-worker team sizing and synchronization, `noOverlap` on machine and worker sequences, and optional `span` intervals (`machineSpan[k]`).
- **Machine idle energy**: Computed as `IdlePower[k] * (lengthOf(machineSpan[k], 0) - BusyTime[k])`, counting only internal inter-operation idle gaps between each machine's first operation start and last operation completion (strictly equivalent to the MILP formulation; unused machines contribute zero).
- **Default solver settings (`CP_Runner.mod` / `Main_CP_ThreeObjectives.m`)**:
  - `TimeLimit = 3600` seconds per run
  - `Workers = 10` parallel search threads
  - `RandomSeed = 1`
  - `OptimalityTolerance = 1e-9`, `RelativeOptimalityTolerance = 1e-9`
- **Independent verification (`Validate_CP_Solution.m`)**: Automatically checks every returned schedule for operation coverage, eligibility, team size, worker synchronization, precedence, machine/worker non-overlap, and exact recomputation of `Cmax`, `TEC`, and `WL`.

## Usage

### 1. Verify instance parsing and model construction (no solver required)
```matlab
Check_DataSet_28_CP_Data
```

### 2. Run a short end-to-end test on `Problem_01.txt` (30 s per objective)
```matlab
Test_CP_Problem01_ThreeObjectives
```

### 3. Solve all 28 Mk/DP instances for the three single objectives
```matlab
Main_CP_ThreeObjectives
```

### 4. Solve any single small-scale instance (e.g., `Problem_01.txt` under a custom weight vector)
```matlab
[oplrunPath, ~] = Locate_OPLRun_1210("");
[N, M, H, W, Time, delta, ~] = Data_Read_CP(fullfile("small-scale instance in Sec5.3", "Problem_01.txt"));
settings.OPLRunPath = oplrunPath;
settings.TimeLimit = 3600;
settings.Workers = 10;
settings.RandomSeed = 1;
settings.ProcessingPower = 4 * ones(1, M);
settings.IdlePower = ones(1, M);
weights = [1, 1e-8, 1e-8];
out = Solve_One_Case_CP(N, M, H, W, Time, delta, min(3, W), weights, settings);
```
