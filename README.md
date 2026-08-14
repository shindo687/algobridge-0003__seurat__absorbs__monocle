# ALGOBRIDGE-0003: Seurat absorbs Monocle3

Authoring repository for a Harbor single-step algorithm-migration task. The
task asks an agent to add bounded principal-graph cell projection and geodesic
pseudotime to a locked Seurat source tree. A separate verifier executes the
locked real Monocle3 `project2MST` and `order_cells` path on the same embedding
and supplied principal graph.

Status: **under construction**. Source provenance and the executable donor
runtime are locked; the numerical interface and Harbor acceptance are being
built.
