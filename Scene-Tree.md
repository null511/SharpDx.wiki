For scene management, I've used a two-layer octree and spatial-hashing.

- Octree
- Region Octree
- Spatial-Hashing

#### Top-level Octree

The top-most layer (largest), contains a rectangular collection of regions. It is created from bottom-to-top (smallest to largest). Each octree node may contain two or four child elements, to support rectangular world-bounds.

#### Region Octree

The lower level (_smallest_), are cube-based octree's, which act as regions (_or tiles_) of the map. They are created top-down (_or largest to smallest_), based on a level-of-detail (`MaxLevel`).