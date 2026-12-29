# hirsel.ai/spatial

Pure deterministic spatial queries, static and dynamic BVHs, spatial hash grids, hierarchical Z snapshots, and conservative CPU occlusion for Hirsel.

## Modules

- `query`: `Simd[f32, 4]` AABB overlap and branchless zero-direction-safe ray-AABB slab tests, exact ray-capsule intersection, closed-form capsule-AABB distance and contact, and Gribb–Hartmann frustum extraction and culling.
- `grid`: 3D spatial hash grid (`insert`, `remove`, `query_aabb`) returning results in canonical ascending `id` order.
- `bvh`: Static four-wide binned-SAH BVH (`build`, `query_ray_closest`, `query_ray_all`, `query_aabb`) with deterministic ordering.
- `dynamic_bvh`: Packed four-way mutable BVH for caller-indexed boxes (`new`, `insert`, `update`, `remove`, `set_many`, `query_aabb`, `query_frustum`, `query_ray`, `query_pairs`), allocation-free after construction.
- `occlusion`: Conservative CPU occlusion culling (`new`, `clear`, `render_triangles`, `push_box`, `test_box`, `test_rect`) and hierarchical Z snapshots (`hiz`, `refresh_hiz`, `test_hiz_rect`, `test_hiz_box`). Derived from Intel's Masked Software Occlusion Culling under [LICENSE-MASKED-OCCLUSION](LICENSE-MASKED-OCCLUSION).

## Example

```hirsel
pub fn hit_closest_box() -> Option[u32] {
    let items: List[math3d.BvhItem] = [
        math3d.BvhItem(
            id: 1u32,
            bounds: spatial.query.aabb_new(
                math3d.vec3.new(2.0, -1.0, -1.0),
                math3d.vec3.new(4.0, 1.0, 1.0),
            ),
        ),
        math3d.BvhItem(
            id: 2u32,
            bounds: spatial.query.aabb_new(
                math3d.vec3.new(6.0, -1.0, -1.0),
                math3d.vec3.new(8.0, 1.0, 1.0),
            ),
        ),
    ]
    let tree = spatial.bvh.build(items)
    let ray = spatial.query.ray_new(math3d.vec3.zero(), math3d.vec3.unit_x())
    match spatial.bvh.query_ray_closest(tree, ray, 0.0, 100.0) {
        Some(hit) => Some(hit.id),
        None => None,
    }
}
```

## Verification Laws

Run `hirsel test . --all --frozen` to verify exact-rational query limits, scalar and brute-force query oracles, static and dynamic BVH parity, spatial grid invariants, conservative CPU occlusion and Hi-Z safety, and cross-architecture determinism.

## License

MIT. See [LICENSE](LICENSE), [NOTICES.md](NOTICES.md), and [LICENSE-MASKED-OCCLUSION](LICENSE-MASKED-OCCLUSION).
