LOW POLY GEO - MASK STARTER PACK
Everything here is a starting point. Paint over it, swap it, or only use the clean masks.

../SubstancePainter         64 FBX models with only the mask UVs, ready for Substance Painter
1_GlobalMask_clean        blue = big faces, green = thin edges. Paint your own red on top
2_GlobalMask_with_damage  same, plus random red damage on the big faces
3_VFX_dirt_moss           red = dirt, green = moss
previews                  how it looks

All masks: 2048 x 2048 PNG, one per shape, same file names as the shapes.
Cubes, cylinders, cones and spheres have no thin edges, so they are all blue. Add green where you like.

IN ARMA
- Material: MatPBRMulti, with UVSrcGlobalMaps = "UV set 2"
- Import the masks as linear, not sRGB (sRGB off / mask type)
- Arma calls VFX red "Dirt" and VFX green "Mud". Put a moss texture in the Mud slot, like Arma's own buildings do
- Layers: black = 1, red = 2 (damage), green = 3 (edges), blue = 4 (big faces)

The material from the preview picture:

MatPBRMulti {
 UVSrcGlobalMaps "UV set 2"
 MaskMap "your _GLOBAL_MASK"
 VFXMap "your _VFX"
 MudOpacity 1
 MudBCRMap "{EF0F038286F1C5A2}Assets/_SharedData/Moss/ST_Moss_Green_01_BCR.edds"
 MudNMOMap "{D7D7B8105F86973C}Assets/_SharedData/Moss/ST_Moss_Green_01_NMO.edds"
 MudMaskMap "{B88800D2CC8DCF27}Assets/_SharedData/Moss/ST_Moss_Green_01_Mask.edds"
 DirtOpacity 0.8
 DirtColor 0.141 0.121 0.087 1
 DirtMaskMap "{CBD042945A4747A5}Assets/_SharedData/DetailMask/ST_Concrete_03_Mask1.edds"
 Enabled_4 1
 Color_4 0.68 0.653 0.555 1
 BCR_4 "{9C568F5695FC2681}Assets/_SharedData/Plaster/ST_Plaster_Clean_White_01_BCR.edds"
 NMO_4 "{A48E34C44C8B741F}Assets/_SharedData/Plaster/ST_Plaster_Clean_White_01_NMO.edds"
 Enabled_3 1
 Color_3 0.4 0.4 0.4 1
 BCR_3 "{029A84113517FD09}Assets/_SharedData/Concrete/ST_Concrete_Clean_01_BCR.edds"
 NMO_3 "{3A423F83EC60AF97}Assets/_SharedData/Concrete/ST_Concrete_Clean_01_NMO.edds"
 Enabled_2 1
 BCR_2 "{7F64F91EB998BF3B}Assets/_SharedData/Brick/ST_Bricks_03_BCR.edds"
 NMO_2 "{47BC428C60EFEDA5}Assets/_SharedData/Brick/ST_Bricks_03_NMO.edds"
 BCR_1 "{029A84113517FD09}Assets/_SharedData/Concrete/ST_Concrete_Clean_01_BCR.edds"
 NMO_1 "{3A423F83EC60AF97}Assets/_SharedData/Concrete/ST_Concrete_Clean_01_NMO.edds"
}
