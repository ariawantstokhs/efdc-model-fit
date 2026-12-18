# EFDC+ structure and how well published model architectures fit it

A comparison of the water simulation model **EFDC+** against 18 published model architectures. It asks which architectures match how EFDC+ is built, as a basis for speeding up the simulation with existing models.

The comparison rates design properties only: whether an architecture handles a 3-D layered mesh, several state variables, physics constraints, step-by-step prediction, time-varying forcing, small data, long rollouts and mature code. It reports no results from training or running any model.

## Files

- `comparison.html`: the comparison. It has four parts: the EFDC+ dataflow graph, a feature flow chart, the eight fit criteria, and a table that rates each architecture (Yes, Partial or No) on each criterion. Each model name opens a panel with its fit scorecard, why it could fit, its limitations and its sources.
- `efdc-dataflow-graph.html`: the dataflow graph from part one, on its own.

## Background: the EFDC+ dataflow graph

[EFDC+](https://github.com/dsi-llc/EFDCPlus_Stable) is a three-dimensional model used to simulate the flow and quality of water in rivers, lakes and reservoirs. At every time step it computes a fixed cascade: water level first, then velocity, then temperature and salinity (which set density), then sediment, then water quality. Later stages use the results of earlier ones, and some results feed back into the next time step.

[The documentation](https://downloads.eemodelingsystem.com/documents/EFDC_Theory_Document_Ver_11.pdf) (theory document, version 11) describes these stages in prose and across many source files. This graph puts them in one picture, so a reader can see which quantity depends on which.

## What the graph shows

- Five tiers, one per stage of the cascade: water level, velocity, temperature and salinity to density, sediment, water quality.
- Each node is a quantity or computation. Arrows show what feeds what.
- The feedback loops between stages, where a later result changes an earlier one in the next step.

It was built from the EFDC theory document (version 11) and a reading of the EFDC+ source code.

## Models compared

The 18 architectures in the comparison, each linked to its code repository. Where no public repository exists, the link goes to the paper.

- [MeshGraphNet](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets)
- [BSMS-GNN](https://github.com/Eydcao/BSMS-GNN)
- [X-MeshGraphNet](https://github.com/NVIDIA/physicsnemo) (NVIDIA PhysicsNeMo)
- [M3GN](https://arxiv.org/abs/2511.05234) (paper, no public repo)
- [HydroGraphNet (2D)](https://github.com/NVIDIA/physicsnemo/tree/main/examples/weather/flood_modeling/hydrographnet) (PhysicsNeMo example)
- [Transolver](https://github.com/thuml/Transolver)
- [GNOT](https://github.com/HaoZhongkai/GNOT)
- [GINO](https://github.com/neuraloperator/neuraloperator) (neuraloperator library)
- [UPT](https://github.com/ml-jku/UPT)
- [Poseidon](https://github.com/camlab-ethz/poseidon)
- [STGCN](https://github.com/hazdzz/stgcn) / [Graph WaveNet](https://github.com/nnzhan/Graph-WaveNet)
- [ASTGCN](https://github.com/Davidham3/ASTGCN)
- [MTGNN](https://github.com/nnzhan/MTGNN)
- [DCRNN](https://github.com/liyaguang/DCRNN)
- [AGCRN](https://github.com/LeiBAI/AGCRN)
- [GConvGRU / GConvLSTM](https://github.com/benedekrozemberczki/pytorch_geometric_temporal) (PyTorch Geometric Temporal)
- [PDE-Refiner (on MGN)](https://github.com/microsoft/pdearena) (PDE-Arena)
- [GraphCast](https://github.com/google-deepmind/graphcast)


## How to open

Open either file in a browser. Each is one self-contained file with no dependencies, and both work offline. The controls below are for the dataflow graph.

| Action | What it does |
| --- | --- |
| Mouse wheel | Zoom |
| Drag | Pan |
| Click a node | Highlight it and open a detail panel |
| Tier buttons (All, and one per tier) | Show one tier at a time |
| Fit | Reset the view to fit the whole graph |
