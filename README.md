# hirsel.ai/spatial

Pure deterministic spatial queries for Hirsel. This package owns generic AABB
queries, static and dynamic BVHs, deterministic grids, hierarchical Z snapshots
and conservative CPU occlusion. Physics keeps its solver-specific broadphase.

The implementation is extracted from the math3d owner without algorithmic
changes. Namespace qualifications are package-boundary edits only.
