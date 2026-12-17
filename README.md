# Tessera

Tessera is a project to build a biologically detailed digital model of the *C. elegans* nervous system.

Instead of fitting a black-box neural network to recordings, Tessera integrates published experimental data across biological layers (synaptic wiring, chemical signaling, and cellular properties) and explicitly marks every unmeasured parameter as a testable assumption. As new experimental data arrives, assumptions can be tested and replaced one by one.

The full design covers 16 biological layers. We are building and testing them step by step, locking evaluation data and metrics before running each benchmark so we cannot tune to the results.

## Phase 1 Benchmark: Synaptic Wiring Baseline (v0)

The first milestone (`v0`) tests whether an untuned biophysical baseline model (Kunert-style dynamics) driven only by the real *C. elegans* chemical and electrical connectome reproduces part of the spontaneous neural correlation structure in real whole-brain calcium recordings.

Before opening the locked test recordings (public Zimmer lab datasets: Kato 2015 and Skora 2018), the scoring pipeline and pass criteria were fixed and sealed. The real connectome model was then compared against `99` randomized-wiring control models (matching degree structure) under identical simulation conditions (6 × 3600 s runs per model).

![Tessera Phase 1 Locked Benchmark](assets/phase1-benchmark.png)

### Summary Results

| Metric | Value | Note |
| :--- | :--- | :--- |
| Real connectome combined score (`r`) | `+0.101` | Mean across 4 locked dataset units |
| 99 randomized-wiring controls | Median `+0.0003` | Range `-0.041` to `+0.034` |
| Controls beating real connectome | `0 / 99` | `p = 0.01` (minimum possible for `K = 99`) |
| Dataset units above control median | `4 / 4` | Kato WT(0) `+0.149`, Kato WT(5) `+0.086`, Skora fasted `+0.107`, Skora starved `+0.063` |
| Degree-controlled partial correlation | `+0.099` (`p = 0.01`) | Confirms signal is not explained by node degree alone |
| Empirical recording ceiling | `0.766` | Combined score is `~13.2%` of the empirical ceiling |

### Known Limitations
- **Synaptic map only:** This `v0` baseline includes only chemical synapses and gap junctions. Neuropeptides, monoamines, and additional biological layers are not yet active.
- **Single-lab scope:** Primary locked evaluation units come from public Kato 2015 and Skora 2018 recordings (Zimmer lab). This baseline result is not yet claimed to generalize across labs or experimental protocols.
- **Low-power blind test:** This was the first locked split (`A1`). Remaining locked test splits are kept sealed for later multi-layer models.

## Repository Status

Simulation code, benchmark scripts, and layer modules are under active development and will be published here once the multi-layer pipeline is cleaned up and documented.
