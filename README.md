## Overview
This project implements a custom **2-bit saturating counter branch predictor** (4-state FSM) in C within the **SimpleScalar** simulation environment, and evaluates pipeline bandwidth scaling trade-offs.

## Repository Contents
* `bpred.c` / `bpred.h` — Core C implementation and header definitions of the custom 2-bit saturating counter branch predictor (4-state FSM).
* `result_project2.txt` — SimpleScalar simulation output for the custom 2-bit predictor on `sjeng`.
* `result_bimod.txt` — Baseline `bimod` predictor simulation output.
* `result_perfect.txt` — Perfect branch predictor reference output.

## Environment
* **Simulator:** SimpleScalar (`sim-outorder` / `sim-bpred`) on Windows (WSL Ubuntu)
* **Language:** C
* **Benchmark:** `sjeng` (SPEC CPU)
