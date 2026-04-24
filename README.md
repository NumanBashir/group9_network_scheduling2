# 02225 Distributed Real-Time Systems

Group 9 submission for Mini-Project 2: worst-case delay analysis of TSN streams under Credit-Based Shaping (CBS).

## Contents

- `group9_network_scheduling/`: main source code, bundled prepared test cases, and project-specific result CSVs
- `results/`: combined comparison output used in the report
- `tsn-test-cases-main/`: bundled upstream TSN test-case generator and reference example cases used to prepare the local cases
- `02225_DRTS_F26_mini_project_2.pdf`: assignment description
- `pyproject.toml`: lightweight package metadata for the project code
- `report_implementation_section.tex`: paste-ready LaTeX section covering implementation, pseudocode, and technical details

## Environment

- Python `3.11` or newer
- No third-party runtime dependencies are required for the Group 9 tool itself

## Project Overview

The project contains a small command-line tool for:

- loading TSN test casesss
- preparing assignment-compliant Mini-Project 2 cases
- computing analytical CBS delay bounds for AVB Class A and B traffic
- simulating the same cases with an event-driven CBS simulator
- exporting comparison results as CSV

The implementation used in the report is in `group9_network_scheduling/`.

## Bundled Cases and Results

The archive already includes prepared local cases:

- `group9_network_scheduling/test_cases/test_case_1`
- `group9_network_scheduling/test_cases/test_case_2`
- `group9_network_scheduling/test_cases/test_case_3`

These are sufficient to run the analysis, simulation, and comparison commands used in the report.

Generated result files included in the archive:

- `group9_network_scheduling/results/test_case_1_compare.csv`
- `group9_network_scheduling/results/test_case_2_compare.csv`
- `group9_network_scheduling/results/test_case_3_compare.csv`
- `group9_network_scheduling/results/all_local_cases_compare.csv`
- `results/all_local_cases_compare.csv`

## How To Run

Run all commands from the archive root.

### 1. Run the test suite

```bash
python3 -m unittest discover -s group9_network_scheduling/tests -v
```

### 2. List the bundled local cases

```bash
python3 -m group9_network_scheduling list-cases
```

### 3. Summarize a case

```bash
python3 -m group9_network_scheduling summarize group9_network_scheduling/test_cases/test_case_1
python3 -m group9_network_scheduling summarize group9_network_scheduling/test_cases/test_case_1 --json
```

### 4. Run the analytical delay analysis

```bash
python3 -m group9_network_scheduling analyze group9_network_scheduling/test_cases/test_case_1
python3 -m group9_network_scheduling analyze group9_network_scheduling/test_cases/test_case_1 --json
```

### 5. Run the event-driven simulation

```bash
python3 -m group9_network_scheduling simulate group9_network_scheduling/test_cases/test_case_1 --cycles 5
python3 -m group9_network_scheduling simulate group9_network_scheduling/test_cases/test_case_1 --cycles 5 --json
```

### 6. Reproduce the analysis-vs-simulation comparison

```bash
python3 -m group9_network_scheduling compare group9_network_scheduling/test_cases/test_case_1 --cycles 5
python3 -m group9_network_scheduling compare group9_network_scheduling/test_cases/test_case_1 --cycles 5 --json
```

### 7. Export a CSV comparison file

```bash
python3 -m group9_network_scheduling compare group9_network_scheduling/test_cases/test_case_1 --cycles 5 --csv results/test_case_1_compare.csv
python3 -m group9_network_scheduling compare-all-local --cycles 5 --csv results/all_local_cases_compare.csv
```

## Preparing Cases From the Bundled Reference Repository

The `tsn-test-cases-main/` folder is included because it was used to derive the final Mini-Project 2 cases from the original generated TSN examples. The final report uses the prepared cases bundled in `group9_network_scheduling/test_cases/`, so regenerating the cases is not required for normal evaluation.

If needed, fresh cases can be imported or prepared with:

```bash
python3 -m group9_network_scheduling import-cases tsn-test-cases-main/test_cases
python3 -m group9_network_scheduling prepare-mp2-case tsn-test-cases-main/examples/test_case_1 --route-group-index 0 --name prepared_case
python3 -m group9_network_scheduling validate-mp2-case group9_network_scheduling/mp2_cases/prepared_case
```

## Main Files

- `group9_network_scheduling/analysis.py`: analytical CBS delay bound
- `group9_network_scheduling/simulation.py`: event-driven simulator
- `group9_network_scheduling/loader.py`: case loading and normalization
- `group9_network_scheduling/case_store.py`: local case import and MP2 case preparation
- `group9_network_scheduling/cli.py`: command-line interface
- `group9_network_scheduling/tests/test_loader.py`: test suite

## Notes on Scope

- The analytical bound is implemented for AVB Class A and Class B traffic.
- Best Effort traffic is evaluated through simulation only.
- The project uses the simplified assumptions stated in the report: line topology, fixed 100 Mb/s links, store-and-forward forwarding, strict priority between classes, and CBS for AVB classes.
