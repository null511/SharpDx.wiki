For scene management, I've used a two-layer octree and spatial-hashing.

- Octree
- Region Octree
- Spatial-Hashing

#### Top-level Octree

The top-most layer (largest), contains a rectangular collection of regions. It is created from bottom-to-top (smallest to largest). Each octree node may contain two or four child elements, to support rectangular world-bounds.

#### Region Octree

The lower level (_smallest_), are cube-based octree's, which act as regions (_or tiles_) of the map. They are created top-down (_or largest to smallest_), based on a level-of-detail (`MaxLevel`).

#### Spatial-Hashing

...

#### Cube Count

```
cube_count = sizeX * sizeY * sizeZ * (2^(maxLevel-1))^3
```

**where** `size` = region count
**where** `maxLevel` = region tree depth

**Ex:**
```
Region SizeX = 1
Region SizeY = 1
Region SizeZ = 1
MaxLevel = 1
Cube Size = 1 * 1 * 1 * (2^(1-1))^3 = [1]
```

```
Region SizeX = 1
Region SizeY = 1
Region SizeZ = 1
MaxLevel = 3
Cube Size = 4 * 4 * 1 * (2^(3-1))^3 = [1024]
```

```
Region SizeX = 8
Region SizeY = 8
Region SizeZ = 2
MaxLevel = 8
Cube Size = 8 * 8 * 2 * (2^(8-1))^3 = [268,435,456]
```
