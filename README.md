<div align="center">

# BIPP

### Bidirectional Interactive Prediction and Planning Toward Safe and Efficient Autonomous Driving

**Xiang Zhao | Keqiang Li | Jianqiang Wang | Yunhao Hu | Hanxiao Ren | Yugong Luo**

School of Vehicle and Mobility, Tsinghua University

[Project Page](https://github.com/zhaox-thu/BIPP)

</div>

## Overview

Safe and efficient autonomous driving in dense urban traffic requires the autonomous vehicle (AV) to reason about how its own decisions affect surrounding agents--and how their responses should, in turn, change its plan. Conventional one-pass *predict-then-plan* pipelines do not fully capture this reciprocal interaction: the current plan cannot influence the current prediction, and the fixed execution order introduces a structural asymmetry.

**BIPP** reformulates prediction and planning as a **parallel-iterative process**. At every stage, the two branches are updated in parallel from the same historical, map, and previous-stage joint-future context. Their outputs are then combined and propagated to the next stage, progressively refining the coupled future of the AV and surrounding agents.

<p align="center">
  <img src="assets/bipp_illustration.png" width="95%" alt="Comparison between the conventional sequential paradigm and BIPP's parallel-iterative paradigm">
</p>

In the illustrated construction-zone scenario, a sequential planner may remain overly conservative because it assumes that the adjacent vehicle will maintain its motion. BIPP instead refines both the AV plan and the surrounding-agent response over multiple stages, enabling the AV to identify a safe and efficient merge.

## Highlights

- **Parallel-iterative prediction and planning.** Prediction and planning run in parallel within each stage, eliminating the order-sensitive dependency of sequential pipelines. The two branches are refined across stages through a shared joint-future context.

- **Bidirectional interaction modeling.** Both branches attend to reliable historical motion evidence and iteratively updated future intentions. This combination grounds interaction reasoning in observed behavior while supporting mutual adaptation between the AV and surrounding agents.

- **Multimodal hybrid planning.** Rule-based lateral path generation preserves lane-level geometric feasibility, while an interaction-conditioned learning-based longitudinal policy provides adaptive speed decisions. This design improves closed-loop stability without heavy optimization-based post-processing.

## Method

<p align="center">
  <img src="assets/bipp_framework.png" width="100%" alt="BIPP architecture">
</p>

BIPP consists of four main components:

1. **Scene encoding.** Agent histories, the current AV state, and vectorized map elements are encoded into historical and map contexts.
2. **Query construction.** Prediction queries represent multimodal surrounding-agent futures. Planning queries combine rule-based lateral-path priors with learnable longitudinal embeddings.
3. **Parallel-iterative interaction.** Interactive Prediction and Interactive Planning independently attend to the same historical context, map context, and previous-stage joint-future context. Their outputs are concatenated and passed to the next stage.
4. **Decoding and selection.** The model decodes surrounding-agent trajectories, longitudinal planning distances, and joint-mode probabilities. Longitudinal profiles are projected onto feasible lateral paths, and the highest-confidence joint mode provides the final AV trajectory.

The three interaction stages cover progressively longer horizons of **3 s, 5 s, and 8 s**. With 3 lateral candidates and 10 longitudinal queries, BIPP represents 30 joint future modes over an 8-second planning horizon.

## Experimental Setup

BIPP is trained on 300,000 scenarios sampled from the [nuPlan](https://github.com/motional/nuplan-devkit) dataset, using an 80/20 training-validation split. All planners are evaluated in closed loop with structured agent histories and vectorized map inputs under the same planning-level protocol.

| Benchmark | Scenarios | Description |
|---|---:|---|
| Normal | 200 | Ten representative nuPlan scenario types under standard urban-driving conditions |
| Hard | 195 | Challenging scenarios selected from poor-performing PDM-Closed cases |
| [interPlan](https://github.com/mh0797/interPlan) Long-tail | 80 | Rare and safety-critical events, including construction zones, accidents, jaywalking, overtaking, nudging, and lane changes at different traffic densities |

The reported nuPlan non-reactive (NR) and reactive (R) scores range from 0 to 100, with higher values indicating better closed-loop performance.

## Main Results

BIPP achieves the highest overall score among the compared baselines in all three evaluated settings. Its advantage grows with scenario difficulty, reaching a **12.85-point gain** over the next-best method on the interPlan Long-tail benchmark.

| Planner | Normal NR &uarr; | Normal R &uarr; | Hard NR &uarr; | Hard R &uarr; | Long-tail &uarr; |
|---|---:|---:|---:|---:|---:|
| UrbanDriver | 58.58 | 53.27 | 39.93 | 41.25 | 9.28 |
| IDM | 79.70 | 81.31 | 50.71 | 58.89 | 31.64 |
| PDM-Closed | 92.05 | 90.05 | 61.39 | 67.74 | 39.07 |
| GameFormer | 89.93 | 85.23 | 64.46 | 64.60 | 11.55 |
| GameFormer w/o refinement | 16.44 | 19.14 | 12.91 | 16.63 | 1.09 |
| DTPP | 86.47 | 83.15 | 58.34 | 58.60 | 26.44 |
| **BIPP (Ours)** | **93.50** | **91.72** | **66.54** | **69.60** | **51.92** |

On the Normal benchmark, BIPP obtains strong safety and compliance scores while maintaining competitive route progress:

| Planner | Collision &uarr; | Drivable &uarr; | TTC &uarr; | Progress &uarr; | Route ratio &uarr; |
|---|---:|---:|---:|---:|---:|
| PDM-Closed | 98.00 | 99.50 | 93.50 | **100.00** | 87.36 |
| GameFormer | 96.75 | 97.50 | 91.50 | 99.50 | **93.23** |
| DTPP | 95.50 | 99.50 | 92.50 | 98.50 | 80.02 |
| **BIPP (Ours)** | **98.50** | **99.75** | **97.00** | **100.00** | 91.89 |

These results indicate that BIPP improves the safety-efficiency balance rather than maximizing route progress at the expense of collision avoidance or temporal safety margins.

## Evidence of Iterative Refinement

Intermediate outputs from the same trained three-stage model are evaluated over a common first-3-second window. As refinement proceeds, the selected joint proposals become safer and the mode distribution becomes more decisive.

| Metric | Stage 1 | Stage 2 | Stage 3 |
|---|---:|---:|---:|
| Collision rate (%) &darr; | 7.13 | 6.86 | **2.45** |
| Closest gap (m) &uarr; | 3.483 | 3.652 | **3.841** |
| Normalized entropy &darr; | 0.648 | 0.567 | **0.431** |
| Top-1 confidence margin &uarr; | 0.174 | 0.207 | **0.299** |

Controlled ablations further support the design choices:

- Replacing parallel execution with predict-then-plan or plan-then-predict reduces both the Normal NR score and the interPlan score.
- Removing the future-interaction stream reduces the interPlan score from **51.92 to 34.61**, showing the importance of cross-stage joint-future conditioning.
- Increasing the number of interaction stages from one to three improves the interPlan score from **40.42 to 51.92**. A fourth stage provides no further overall gain.

## Runtime

The complete three-stage Python implementation runs at **95.0 ms per frame (approximately 10.5 FPS)** on an Intel Core i9-14900K CPU and NVIDIA RTX 5090D GPU. Runtime depends on hardware and implementation details.

| Component | Runtime (ms) |
|---|---:|
| Trajectory sampling | 38.9 |
| Scene encoding | 4.9 |
| Stage 1 interaction | 17.5 |
| Stage 2 interaction | 16.8 |
| Stage 3 interaction | 16.9 |
| **Total** | **95.0** |

## Scope and Remaining Challenges

BIPP performs especially well in highly interactive and long-tail scenarios, with large gains in construction-zone, accident, and overtaking cases. Rare surrounding-agent behaviors and flexible lateral interactions--particularly jaywalking, accident handling, and low-density lane changes--remain challenging and are important directions for future work.

## Code Release

The implementation, configurations, and pretrained models are being prepared for release in this repository.

<!-- ## Citation

If you find BIPP useful in your research, please consider citing our work. The entry below contains temporary manuscript metadata and should be updated when the official publication record becomes available.

```bibtex
@misc{zhao2026bipp,
  title  = {BIPP: Bidirectional Interactive Prediction and Planning Toward Safe and Efficient Autonomous Driving},
  author = {Zhao, Xiang and Li, Keqiang and Wang, Jianqiang and Hu, Yunhao and Ren, Hanxiao and Luo, Yugong},
  year   = {2026},
  note   = {Manuscript}
}
```

## Acknowledgements

This work is supported by the National Natural Science Foundation of China under Grants **52221005** and **52472434**.

For questions, please contact **Yugong Luo** at `lyg@mail.tsinghua.edu.cn`. -->
