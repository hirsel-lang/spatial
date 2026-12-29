# Third-party notices

The original Hirsel source in `hirsel.ai/spatial` is licensed under the MIT license.

## Intel Masked Software Occlusion Culling

- **Upstream:** https://github.com/GameTechDev/MaskedOcclusionCulling
- **Revision:** `1fd7974456cffa481a1a534328a1d02523d19ce8`
- **Files:** `occlusion.hirsel`, `hiz.hirsel`
- **Status:** Changed — rewritten and adapted in Hirsel with per-vertex transform, front-face gathering, eight-wide setup, integer edge stepping, and per-tile farthest depth. Upstream has no `NOTICE` file.
- **License:** Apache-2.0 — full upstream license text in [`LICENSE-MASKED-OCCLUSION`](LICENSE-MASKED-OCCLUSION).

## Academic references (no third-party code)

- Frustum plane extraction (`query.hirsel`): Gribb & Hartmann (2001), *Fast Extraction of Viewing Frustum Planes from the World-View-Projection Matrix*.
- Binned SAH four-wide BVH (`bvh.hirsel`): Wald (2007), *On Fast Construction of SAH-based Bounding Volume Hierarchies*.
