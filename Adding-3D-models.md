EmptyEpsilon can use Wavefront (`.obj`) models.

## Add a 3D model

To make new OBJ models available for use:

1. Place the OBJ files and any textures in the `EmptyEpsilon/resources` directory.
2. Add a `ModelData()` entry to `EmptyEpsilon/scripts/model_data.lua`.

   Debris in `model_data.lua` is a minimal example:

   ```lua
   model = ModelData()
   model:setName("debris-cubesat")
   model:setMesh("mesh/various/debris-cubesat.obj")
   model:setTexture("mesh/various/cubesat.png")
   model:setScale(10)
   model:setRadius(100)
   ```

   - adds a model named `debris-cubesat` from OBJ file at `resources/mesh/various/debris-cubesat.obj`
   - uses `resources/mesh/various/cubesat.png` for its texture
   - scales the model up 10x
   - sets its in-game collision radius to 100 meters, independently of the model's scale

   Given this example:

   ```lua
   model = ModelData()
   model:setName("gentest")
   model:setMesh("gentest.obj")
   model:setTexture("gentest.png")
   model:setSpecular("gentest_specular.png")
   model:setIllumination("gentest_illumination.png")
   model:setNormalMap("gentest_normal.png")
   model:setScale(24)
   model:setRadius(120)

   model:addEngineEmitter(-13, -2.1500, 0.3, 0.2, 0.2, 1.0, 3.0)
   model:addEngineEmitter(-13,  2.1500, 0.3, 0.2, 0.2, 1.0, 3.0)
   ```

   EmptyEpsilon:

   - adds a model named `gentest` from OBJ file at `resources/gentest.obj`
   - uses `resources/gentest.png` for its texture
   - uses `resources/gentest_specular.png` for its optional specular/reflective map
   - uses `resources/gentest_illumination.png` for its optional illumination map
   - uses `resources/gentest_normal.png` for its optional normal map
   - scales the model up 24x
   - sets its in-game collision radius to 120 meters, independently of the model's scale
   - adds two engine effect emitters, located at Blender coordinates X -13 (13 units backward), Y -2.15 and 2.15 (left and right), and Z 0.3 (up), with percentile colors red 20% (0.2), green 20% (0.2), and blue 100% (1.0), and a scale of 3 units in Blender.
3. If you copied the above code, adjust your ModelData properties appropriately.

## Tips

- Ensure that your models are UV unwrapped. Many, but not all, models available online in OBJ format or for game development purposes are already UV unwrapped, but models available in STL format or for 3D printing generally are not.

  If your model is not UV unwrapped, unwrapping it yourself can be a complex subject with details that depend on the software you used to create or convert your 3D models. Some tools can automate at least some of the work; for example, [here's a beginners' tutorial on UV unwrapping in Blender](https://www.youtube.com/watch?v=qa_1LjeWsJg).
- Ensure that your model's normals are all facing outward. EmptyEpsilon culls backfaces, which means if a polygon/vertex normal is facing inward, EmptyEpsilon won't render it, which can make parts of the model seem unexpectedly transparent.

  Model with correct normals:

  <img width="640" alt="image" src="https://github.com/user-attachments/assets/c076d49c-10bf-4519-9139-811cedd18c08" />

  Model with inverted normals:

  <img width="640" alt="image" src="https://github.com/user-attachments/assets/38f4a940-bade-4af8-a3f4-32a658a99b10" />

  To invert normals in Blender, enter edit mode with <kbd>Tab</kbd>, press <kbd>a</kbd> to select all, press <kbd>Shift-n</kbd> to recalculate normals, and select "Inside" to invert them.

  <img width="640" alt="image" src="https://github.com/user-attachments/assets/1fd6ad6c-ab69-484c-9b74-33e808a6eb1e" />

  For a visual aid in identifying inverted normals, enable "Face Orientation" in the Geometry section of the Show Overlays menu. This colors all faces with inverted normals.

  <img width="300" alt="image" src="https://github.com/user-attachments/assets/e12e9817-61fc-4492-bf99-bd4ee725b6e5" />

- If you need to rotate a model, do so from a 3D modeling program. Some example programs include:
  - [Blender](https://www.blender.org) (Windows, macOS, Linux): Note that positive values are forward on the X axis are up on the Z axis by default in Blender, which differs from the exported OBJ.
  - [Misfit Model 3D](www.misfitcode.com/misfitmodel3d/) (Windows; macOS and FreeBSD experimental)
- EmptyEpsilon doesn't support OBJ materials (`.mtl` files). Place separate images in the `resources` directory to use as textures, preferably as PNG images alongside your model's OBJ file.

Since `model_data.lua` is a Lua script file, you can use loops, functions, or other code to add many similar models.

## Model data function reference

EmptyEpsilon uses OpenGL's left-handed coordinate system, in which negative values on the Z axis face forward and Y faces up. 3D coordinates (`vec3`) in these functions translate to `X, Y, Z` values in Blender, which uses a right-handed, X-forward, Z-up coordinate system.

| Blender default | EmptyEpsilon | Relative direction from center |
|:---------------:|:------------:|--------------------------------|
| X               | -Z           | _Forward_ of the center point  |
| Y               | X            | _Right_ of the center point    |
| Z               | Y            | _Up_ from the center point     |

To view coordinates in Blender, press <kbd>Tab</kbd> to enter edit mode, then <kbd>n</kbd> to open the Transform panel.

For example, a point reported at X -24, Y 1, Z 20 in Blender is 24 meters forward, 1 meter to the right, and 20 meters above the center point. In EmptyEpsilon, this point is at Z 24, X 1, Y 20.

### Functions

- `:setName(string name)`: The model's name, which is used to refer to the model in ship template scripts or entity model definitions.
- `:setMesh(string mesh_name)`: The relative path to the mesh file within either the `resources` directory or a pack in the `packs` directory.
- `:setTexture(string texture_name)`: The relative path to a texture file...
- `:setSpecular(string specular_texture_name)`: ... specular map ...
- `:setIllumination(string illumination_texture_name)`: ... and illumination map.
- `:setNormalMap(string normal_map_texture_name)`: ... and normal (simulated depth in detail) map.
- `:setRenderOffset(vec3 mesh_offset)`: Offset the mesh's position by this amount on each axis. Useful to recenter the model if its center point in the mesh file is not at `0, 0, 0`.
- `:setScale(float scale)`: Scale the mesh by this multiplier.
- `:setRadius(float radius)`: Set the mesh's effective radius in in-game meters for collision purposes. Colliders are circular by default.
- `:setCollisionBox(vec2 collision_box)`: Set the width and height, respectively, of a rectangular collider if preferable to a circular collider.
- `:addBeamPosition(vec3 position)`: Add the origin point of a beam emitter at these coordinates on the unscaled model.
- `:addTubePosition(vec3 position)`: Add the origin point of a weapons tube at these coordinates on the unscaled model.
- `:addEngineEmitter(vec3 position, vec3 color, float scale)`: Add the origin point of an engine emitter at the `position` coordinates on the model, with a normalized RGB `color` (i.e. `1.0, 0.5, 0.1` representing 100% red, 50% green, 10% blue), and a `scale` for the particles created for the emitter's trail.

## Creating a model for EmptyEpsilon in Blender

Create your model facing in the negative direction of X (with points intended to be the front of the ship having negative X values) with Z as up (points intended to be the top of the ship having positive Z values).

<img width="800" height="448" alt="Screenshot_20251209_222705" src="https://github.com/user-attachments/assets/086276bc-7379-4518-8d40-e15a193eff3c" />

_Pictured model is Imperial from LowPoly Models by Quaternius, CC0_

If you're exporting Wavefront OBJ files from Blender, make sure to [UV unwrap your model](https://www.youtube.com/watch?v=qa_1LjeWsJg) first, and ensure that UVs and normals are exported, that modifiers are applied, and that forward is `-Z` and up is `Y`. For example, use the following export settings:

- Blender 2.8:

![Blender settings](http://i.imgur.com/qthX9nb.png)

- Blender 4 and 5:

<img width="300" alt="Screenshot_20251209_212020" src="https://github.com/user-attachments/assets/93e44da0-388f-4e69-bd50-cdc745c16ce9" />

As of December 2025, EmptyEpsilon doesn't use materials or support model animations.

You can't use Blender's procedural materials natively in EmptyEpsilon, and you must [bake them to texture images](https://www.youtube.com/watch?v=I8QS39xCuPs) instead. 

## Pack files

Many of the models included with EmptyEpsilon are not licensed for open redistribution. These models are contained in `.pack` files in a binary format.

To reference these packed models and their textures in ship templates or other Lua scripts, you must use the file names and relative locations of them within their packs. You can extract filenames from pack files using the `pack_gen.py` utility or the `strings` command.

See [[Model and texture paths in PACK files]] for a list of paths to reference from packs.