# Reconstructing the building

`tools/export_building.py` writes three files that are one mesh. Keep them in the same folder. The obj asks for `building.mtl`, and the mtl asks for `atlas.png` by name. Rename one and the textures will not show up.

| file | job |
| --- | --- |
| `building.obj` | geometry, uvs, and vertex colors |
| `building.mtl` | the `atlas` material |
| `atlas.png` | every block texture packed into one image |

## Coordinates

One unit is one block. Y is up, X is east, Z is south. That matches Minecraft.

By default the inclusive min corner of the box is moved to the origin. For the saved building that corner is world `294 60 71`, so a vertex at `(0, 0, 0)` is that block's min corner. The first two lines of the obj say the world box and the offset:

```
# inclusive world box 294 60 71 to 309 100 83
# positions are world minus 294 60 71
```

Pass `--world-space` when exporting if you want the original Minecraft coordinates instead.

## What is in the obj

`mtllib building.mtl` and `usemtl atlas` bind every face to the atlas material.

Two objects:

- `o opaque` is solid blocks plus cutouts (leaves, iron bars, flowers).
- `o translucent` is real glass and water. Draw this after the opaque object.

A vertex line is `v x y z r g b`. The last three numbers are a tint, not a second texture. White (`1 1 1`) means "use the atlas as-is". Anything else (water, grass, leaves) should multiply the sampled color.

`vt u v` is a uv into `atlas.png`. V is already flipped for obj, so `(0, 0)` is the bottom-left of the png. Faces are `f v/vt v/vt v/vt` and the indexes match, one uv per vertex. Edges are hard on purpose. Do not weld vertices or the lighting will smooth across block faces.

## What is in the mtl

```
newmtl atlas
map_Kd atlas.png
map_d atlas.png
```

`map_Kd` is the color. `map_d` is the alpha of that same png. Sample it once and use the rgb and the alpha.

Filter the atlas with nearest neighbor and no mipmaps. Linear filtering blurs the pixels.

## Putting it back together

1. Leave `building.obj`, `building.mtl`, and `atlas.png` side by side.
2. Import the obj. The importer should follow `mtllib` and load `atlas.png`.
3. Multiply the texture color by the vertex color.
4. On `opaque`, alpha-test (cut out texels that are basically empty). On `translucent`, alpha-blend and render it second.
5. Leave the scale at 1 unit = 1 block.

In Blender: File → Import → Wavefront (.obj). Select the atlas image and set interpolation to Closest. On the translucent object, set the material blend mode to Alpha Blend. On the opaque object, Alpha Clip keeps leaves and bars from going milky.

To bake the box again:

```
.venv/bin/python tools/export_building.py --from 294 60 71 --to 309 100 83
```

The textures are Mojang's. Fine for your own project. Do not ship the atlas as a redistributable pack.
