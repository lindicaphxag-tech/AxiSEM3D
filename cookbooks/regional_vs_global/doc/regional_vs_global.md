# Regional versus global wavefield for a shallow source

## Goal

Compare AxiSEM3D output for a M5.2 shallow crustal source in two configurations:
(a) a global model at 10 s period and (b) a regional box with absorbing boundaries.
Report waveform misfit and runtime.

## Setup

| parameter | global | regional |
| :--- | :--- | :--- |
| dominant period | 10 s | 10 s |
| domain | full sphere | 1200 x 800 km box |
| boundary | free surface + CMB | absorbing on three sides |
| source | M5.2, depth 8 km, strike-slip | same |
| receivers | 24 stations 200-900 km | same subset |

## Deliverables

- two input files with identical source and receiver sets
- `run_compare.py` that runs both, computes L2 misfit and wall time
- one figure with waveform overlays, one table of misfit vs runtime
- this page, documenting which artefacts appear in the regional run and why

## Expected result

Regional run should match the global run within 5 percent L2 for phases arriving
before the first artificial boundary reflection, at roughly a quarter of the runtime.

## Credit

A new cookbook and reproducible benchmark is acknowledged in AUTHORS.md and is the
documented route to co-authorship for substantial manual contributions.
