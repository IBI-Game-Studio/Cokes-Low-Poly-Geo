# Cokes Low Poly Geo

![Pack preview](preview.png)

Drop-in blockout primitives for Arma Reforger / Enfusion Workbench. Cone, Cube, Cylinder, Plane, Sphere, Wall — in a few handy sizes. FBX source + baked XOB + default material for each. No addon dependencies beyond vanilla Arma Reforger.

**License:** MIT — free to use, modify, and ship. Credit optional.

**Origins:** every shape's origin is centered at its base, so it sits on the ground where you place it. If you placed shapes from the first release, updating raises them by up to half their height, so re-snap them to the ground.

## Install
Copy the **`Assets`** and **`Prefabs`** folders from this repo into your own addon folder:

```
%USERPROFILE%\Documents\My Games\ArmaReforgerWorkbench\addons\<YourAddon>\
```

If `Assets` or `Prefabs` already exist, merge them. Nothing in here overwrites stock content.

Open your project in Reforger Tools, let the Resource Manager import, then drag prefabs from `Prefabs/` into your world.

## Blender source
`Cokes Low Poly Geo.blend` is included so you can re-export, resize, or add shapes. It contains:

- Every primitive mesh with its collision proxy (`UCX_`, `USP_`, `UCL_`)
- A **2 m scale reference plane** with labels at 0.0 / 0.5 / 1.0 / 1.5 / **1.8 m (avg player)** / 2.0 m — use this to eyeball how big a shape will feel in-game before you export it

### Add the Arma Reforger player character for scale (optional)
The average player in Reforger is the Bohemia **Basebody** mesh. It can't be redistributed here (BI's Game Content EULA), but it's free to pull from the official Samples:

1. In **Arma Reforger Tools**, open **Addon Manager → Online**, find **"ArmaReforger Samples"** (or **Character Samples**), and Download.
2. Open the Samples project. In the Resource Browser browse to `Assets/Characters/Basebody/` and find `Basebody_01_Male.xob` (or the base character prefab).
3. Right-click the mesh → **Export → FBX** (Enfusion Blender Tools plugin). Save it somewhere outside this repo.
4. In Blender, **File → Import → FBX** that file alongside this project.
5. Delete or hide the scale-reference plane and use the character instead.

Keep the character on your local machine — do **not** commit it back to this repo or any public one.

## Contributing
PRs welcome. Keep it low-poly and primitive.
