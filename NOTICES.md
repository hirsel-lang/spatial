# Third-party notices

`hirsel.ai/spatial` includes code derived from the following third-party software and algorithms:

| Component | Source & License | Where |
|---|---|---|
| Conservative CPU occlusion culling & masked depth buffer | Derived from Intel's Masked Software Occlusion Culling, Copyright 2017 Intel Corporation, licensed under the Apache License, Version 2.0 (see [LICENSE-MASKED-OCCLUSION](LICENSE-MASKED-OCCLUSION)). Rewritten in Hirsel with per-vertex transform, front-face gathering, eight-wide setup, integer edge stepping, and per-tile farthest depth. | `occlusion.hirsel`, `hiz.hirsel` |
| Frustum plane extraction | Gribb & Hartmann (2001), *Fast Extraction of Viewing Frustum Planes from the World-View-Projection Matrix* | `query.hirsel` |
| Binned SAH four-wide BVH | Wald (2007), *On Fast Construction of SAH-based Bounding Volume Hierarchies* | `bvh.hirsel` |
