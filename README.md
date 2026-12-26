# Cokes Low Poly Geo

![Pack preview](preview.png)

Drop-in blockout primitives for Arma Reforger / Enfusion Workbench. Cone, Cube, Cylinder, Floor, Plane, Sphere, Wall — in a few handy sizes. FBX source + baked XOB + default material for each. No addon dependencies beyond vanilla Arma Reforger.

**License:** MIT — free to use, modify, and ship. Credit optional.

**Origins:** every shape's origin is at its base, so it sits on the ground where you place it. Floors and planes have it on the bottom edge, in the middle of one side, so they line up and rotate from that edge. If you placed shapes from the first release, updating moves them, so re-snap them.

## Two sets of prefabs
| Folder | Hit effects |
|---|---|
| `Prefabs/Cone`, `Cube`, `Cylinder`, `Floor`, `Plane`, `Sphere`, `Wall` | **None.** The collider's surface material is left unset on purpose, so you can assign your own. |
| `Prefabs/HitFX_Concrete/...` | **Concrete** impacts by default. Same shapes, names end in `_HitFX_Concrete`. |

## Wall and floor sizes
`Wall_30x10` is 30 m long and 10 m high. `Floor_30x10` is 30 m long and 10 m wide. All are 0.25 m thick. Scaling is uniform in Enfusion, so pick the closest size first. Scaling changes the thickness too.

![Wall and floor sizes](sizes.png)

## Which folder do I use?

| Folder | For |
|---|---|
| `Assets/` and `Prefabs/` | Arma Reforger. Drag and drop into Workbench. |
| `SubstancePainter/` | Painting masks in Substance Painter. Same 64 shapes, mask UV map only. |
| `MaskStarterPack/` | Ready-made masks for all 64 shapes to paint over or use as they are. |

## UV maps
Every shape has two:

| UV map | Use it for |
|---|---|
| 1st (`UVMap`) | Tiling textures. The boxes, cylinders and cone are all the same size: one repeat per 8 m. Each face starts at its own corner, so only faces longer than 8 m repeat. |
| 2nd (`UVMask`) | Masks and unique bakes. Everything sits inside 0-1 with no overlaps. The sides are joined in one upright strip, so dirt and fade masks line up around the corners. In the material, set the mask's UV source to `UV set 2`. |

**Collision fix:** in earlier versions the Cone, Cylinder Tall, Cylinder Skinny Tall, Plane Tall, Plane Large and IcoSphere were fully or partly missing collision. They are solid now.

If you textured shapes from an earlier version, check them after updating: the first map changed, so the texture size changes on most of the original shapes.

**Substance Painter** only reads the first UV map, so paint masks on the copies in `SubstancePainter/`. They have only the mask map. Use the exported mask on the normal models with `UV set 2`. Don't copy that folder into your addon.

## Mask starter pack
![Starter masks in Arma](MaskStarterPack/previews/3_starter_masks_in_arma.png)

`MaskStarterPack/` has 2048 x 2048 PNG masks for every shape, made for the `MatPBRMulti` material:

| Folder | Channels |
|---|---|
| `1_GlobalMask_clean` | Blue = big faces, green = thin edges |
| `2_GlobalMask_with_damage` | Same, plus red = random damage |
| `3_VFX_dirt_moss` | Red = dirt, green = moss (Arma's "Mud" slot) |

Import them as linear, not sRGB, and set `UVSrcGlobalMaps` to `UV set 2`. The full material from the picture is in `MaskStarterPack/README.txt`.

## Install
Copy the **`Assets`** and **`Prefabs`** folders from this repo into your own addon folder:

```
%USERPROFILE%\Documents\My Games\ArmaReforgerWorkbench\addons\<YourAddon>\
```

If `Assets` or `Prefabs` already exist, merge them. Nothing in here overwrites stock content.

Open your project in Reforger Tools, let the Resource Manager import, then drag prefabs from `Prefabs/` into your world.

## Blender source
`Cokes Low Poly Geo.blend` is included so you can re-export, resize, or add shapes. It contains:

- Every primitive mesh with its collision proxy (`UBX_`, `UCX_`, `USP_`, `UCL_`)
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
