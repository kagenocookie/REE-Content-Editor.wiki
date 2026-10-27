Content Editor supports full import and export of meshes using intermediate formats (.fbx, .glb, .gltf) authored by any 3D modelling tools. It can open all valid RE .mesh files and any of the previously listed formats.

The 3D mesh viewer scene can be navigated by holding the right mouse button and moving the mouse and pressing the WASD keys. The camera type can be switched through the Controls toolbar menu as well as some other parameters. 

The material file path is guessed based on the mesh file path, but can be manually changed to display a different .mdf2 file instead. The viewer currently only accounts for the albedo color texture, the rest are ignored.

In addition, you can preview animations ([more info here](https://github.com/kagenocookie/REE-Content-Editor/wiki/Animation-tools)) or overlay a .rcol file's collider shapes ([more info here](https://github.com/kagenocookie/REE-Content-Editor/wiki/RCOL-Request-set-colliders)).

<img height="460" alt="image" src="https://github.com/user-attachments/assets/8237d6eb-3864-4c56-9a8d-bd88755f14d8" />

# Mesh Collections
Some meshes are split into multiple mesh parts (most commonly body, head, hair for playable characters) where having only one mesh showing at a time wouldn't always be sufficient for a good preview. In these cases, you can use the "Mesh collections" toolbar to load in additional meshes, as well as choose a reference skeleton to use for animations. These collections can be saved and loaded to disk for easier reuse. Editing is still limited to only the main mesh.

The mesh collections menu also lets you choose a custom skeleton file to use. This can be required for some games to properly align all the individual mesh parts in animations.

Separate meshes of a single character sharing a skeleton can generally be exported normally, assuming the exporter doesn't fail. It's also not possible to export multiple animated characters at once, so you will always need to import and export files with only a single character loaded. 

## Multi character animations
Initially, all meshes inherit and sync the animation from the first active mesh. For animations that have multiple characters (like grab animations), you might want to load both characters at once and view the animation together. In this case, you can mark a mesh in the collection as a "controller". An animation controller mesh can define its own animation instead of inheriting it from the base mesh. Then for any sub mesh parts of that second character, you swap the animation parent to that controller so they sync from that one instead of the initial mesh. That way you have two main animated mesh groups with any number of additional meshes.

<img height="314" alt="image" src="https://github.com/user-attachments/assets/a54c50c6-e262-4c7b-8a91-21aebf38e95b" />


# Import/Export
Due to having to go through intermediate formats, some data might not translate 1:1 to external tooling or to the RE Engine mesh format when imported, and there might be issues with the mesh conversion library (Assimp) where some data gets converted incorrectly. To make working with these formats easier, some points to keep in mind will be mentioned below. The default settings are set up to work in the broadest of use cases with the least amount of additional work, but they might cause issues in some cases.

**Some meshes contain additional bone markers** (WEIGHT2_DUMMY_ names), either as bones or as empty nodes. These bones are not supposed to have any weights on them and are only used as an indicator for an additional flag on the bones in the mesh file. Not having this flag present can cause subtle weight related issues with some meshes in some games. Make sure to include these when exporting back from Blender into Content Editor. 

There is an option to change how these are exported - either as empty nodes or child bones. Having the setting disabled means they'll export as empty nodes so it doesn't affect weighting within blender at all. Exporting with bones makes it more convenient for re-importing since you don't need to remember to include the marker nodes. However, if you intend to do any automatic weighting, make sure the bone are marked as not deforming, otherwise they'll also get affected by the auto weighting which is not going to work as expected. Below is a blender script for automatically cleaning these up. 

Some games also contain two sets of weights, one for the main animation and one for additional shape deformations for customization (marked with SHAPEKEY_ prefix). As normal mesh formats don't have such a concept, exported meshes will have both of those active at the same time and all the bones marked as deforming. Use `mode = "shapekey"` in the below script to deactivate those.

<details>
<summary>Blender python script for marking bones as non-deforming</summary>

```py
import bpy

mode = "normal" # enable normal bones only
# mode = "shapekey" # enable shape bones only
# mode = "all" # enable normal bones AND shape bones

def deforming_by_prefix(prefixes: list[str], deforming: bool, invert: bool):
    original_mode = bpy.context.mode

    for obj in bpy.data.objects:
        if obj.type == 'ARMATURE':
            bpy.context.view_layer.objects.active = obj

            bpy.ops.object.mode_set(mode='EDIT')
            armature = obj.data

            for bone in armature.edit_bones:
                if any(bone.name.startswith(x) for x in prefixes) != invert:
                    bone.use_deform = deforming

            bpy.ops.object.mode_set(mode='OBJECT')

    if original_mode != 'OBJECT':
        try:
            bpy.ops.object.mode_set(mode=original_mode)
        except:
            pass

if mode == "normal":
    deforming_by_prefix({'WEIGHT2_DUMMY_', 'SHAPEKEY_'}, False, False)
    deforming_by_prefix({'WEIGHT2_DUMMY_', 'SHAPEKEY_'}, True, True)
elif mode == "shapekey":
    deforming_by_prefix({'WEIGHT2_DUMMY_'}, False, False)
    deforming_by_prefix({'SHAPEKEY_'}, True, False)
    deforming_by_prefix({'WEIGHT2_DUMMY_', 'SHAPEKEY_'}, False, True)
elif mode == "all":
    deforming_by_prefix({'WEIGHT2_DUMMY_'}, False, False)
    deforming_by_prefix({'SHAPEKEY_'}, True, False)
    deforming_by_prefix({'WEIGHT2_DUMMY_', 'SHAPEKEY_'}, True, True)
else:
    print('Unknown mode', mode)

print("Finished processing bones.")
```
</details>

### Export
- With any valid RE .mesh active, open the Import / Export toolbar item. 
- Some additional options are shown depending on what kind of mesh is open and whether an animation file is loaded. 
- After confirming the settings, press Export Mesh. You can pick the file format from the file picker. 
More info regarding file formats is noted below.

### Import
There are two ways to import meshes:

****Open an existing RE .mesh file that you would like to modify****
1. Find the mesh via PAK browser or from disk
2. Open the import menu
3. Adjust the import settings
4. press "Import From File"
5. Select your external mesh .fbx or .glb file

The mesh data is then replaced and you can use the save buttons to save the imported mesh as a RE Engine compatible .mesh file.

****Import a new mesh****
1. Drag & drop your file into the editor or open it from the file menu
2. Open the import menu
3. If the import settings aren't correct, adjust them and close the file (close it via the File > Open files menu), then reopen it
4. From the import menu, select the desired mesh version and press convert
5. Pick a save location for the converted mesh file

### Import Settings
- Import Scale: Mainly intended for importing .fbx files with a 100 scale, best left alone for .glb/.gltf
- Reset Root Orientation: Ignores transformation on the root bone for convenience. **Should be disabled for skeletons that have a root bone not at (0,0,0) and transformations applied within Blender**
- Transform Z-Up -> Y-Up root axis: Transforms the root rotation for imported animations, also mainly an .fbx import feature
- Read material names from mesh name: Instead of using the standard material assignment, use the mesh name according to the standard naming format described [here](#mesh-object-naming-scheme).

### Export Settings
- Export Scale: Only used for .fbx export (mainly for 3DS max users), where you probably want it at 100. Scales every position up. Will not work nicely in Blender.
- Export secondary weight marker as bones: Changes export behavior for the bone secondary weight flag, see the base "Import/Export" section for more details on this one

## Blender recommendations
**Starting with Content Editor v0.8.0, a new "experimental" GLTF exporter is available.** This should resolve all known issues and work for a full round trip between blender and back, with no FBX in-between. Prefer using this unless you encounter issues (please report those). In case of issues with GLB/GLTF, you can disable the experimental GLTF exporter in the import/export settings until the issue is fixed and see if that works (but keep in mind the known assimp gltf export limitations like max 4 weights per vertex, the experimental loader exists to get around this).

The optimal flow that generally works perfectly for all meshes:
- Export from Content Editor as FBX (export scale = 1)
- Open the FBX in blender (with scale set to 100)
- Use "Apply Rotation" on the armature, as meshes usually import with a 90 degree rotation that might not re-import correctly if the root bone is not at (0,0,0) or if the "Reset Root Bone Orientation" import setting is disabled
- Edit whatever needs editing, then export to GLB (see export settings below, and don't forget to include the WEIGHT2_DUMMY_ nodes)
- Import back into Content Editor (with all import checkboxes disabled and scale = 1)

**Make sure to select "Include All Bone Influences" when exporting rigged meshes to .glb from blender.** The actual limit varies by game, Content Editor will warn you if you try to import a mesh with too many, in which case you can go back and reduce the weights using the Limit Total command + Normalize All. In some cases (e.g. eyes) it's also important to include "tangents" in the export, otherwise some meshes might look skewed ingame depending on shaders.

**Starting with v0.7.11**, you can import your .blend files directly and Content Editor will automatically use the recommended Blender to GLB export parameters. Meshes can be additionally filtered through the import settings.

Optimal blender GLB export settings:

<img width="416" height="649" alt="image" src="https://github.com/user-attachments/assets/33ef4306-2092-42e7-8147-6db49498edb7" />
<img width="463" height="252" alt="image" src="https://github.com/user-attachments/assets/f6284ec2-a46f-4160-9f2f-553d504e5244" />

General gotchas in regards to fbx/glb:
- Exporting static meshes: .glb works more seamlessly, but .fbx should be fine too, just remember to set the correct import scale when using .fbx
- Exporting animated meshes (e.g. characters): .fbx (.glb omits weights past 4 weights per vertex)
- Exporting animations: prefer .glb (.fbx sometimes messes up some rotations)
- Importing anything: prefer .glb (weights sometimes get messed up with .fbx)

## 3ds Max recommendations
You don't have much choice other than .fbx. For importing .fbx back into Content Editor, you will most likely need to adjust the import settings. The Import scale is important, and when importing animations, the Z-Up to Y-Up axis conversion setting will likely also be required.

# Mesh object naming scheme
The importer will categorize and group up imported meshes based on their object name to fit the RE Engine mesh data structure. The engine supports 3 different types of mesh data: main mesh, shadow mesh, and separately, occlusion meshes. The main and shadow meshes can also have several LOD levels of varying quality.

### Main meshes
Main and shadow meshes use a `Group_{groupIndex}` naming to mark which mesh group a mesh belongs to. Mesh group are mainly used by the game for toggling visibility of some parts of a mesh, for example to hide parts of clothing or character damage states. If the group can't be determined for a mesh, it will be put into group 0 on import.

Shadow meshes are prefixed with the `shadow_lod{lodIndex}_` prefix, while plain meshes are denoted with just `lod{lodIndex}_`. Anything without a lod level indicator is deemed to be part of the main mesh LOD 0. 

Main LOD shadow LOD meshes can overlap in some cases by reusing the exact same mesh data. Content Editor uses the vertex and triangle count for this, so if the shadow mesh lods all contain the same number as the main lod meshes, it will directly reuse the main mesh data for shadows.

All submeshes also get exported with their material name as a prefix after a double underscore `__`, which can optionally also be used on import to map material names instead of the assigned material slot, if the import setting for that is enabled.

Full format: `{mesh_filename}_{type_lod#}_Group_{groupId}_sub{sub}__{materialName}`, and some concrete examples:

- `cha0_000_lod0_Group_1_sub0__Head_mat`
- `cha8_002_lod1_Group_3_sub6__Hand_mat`
- `sm13_135_shadow_lod1_Group_10_sub15__Torso_00`
- `occ_sm13_135_Group_0_sub0__NO_MATERIAL`

The `mesh_filename` and `sub#` index are there to make it easier to work with mesh collections, but aren't used on import at all. Groups are also irrelevant for _occ meshes, as there can't be more than one occlusion mesh group.

### Occlusion meshes
This is a special type of mesh used for occlusion culling (e.g. to improve performance by not rendering objects that can't be seen) and isn't actually visible ingame. This should be a very simple mesh with only the main wall polygon shapes and does not have any material data. Any mesh fully covered behind an occlusion mesh from the camera's viewport will NOT render ingame. 

Occlusion meshes must start with the `occ_` prefix in exported files and expect the same for import. 

### Bones
Bones are exported with their original names and should work as usual. Some meshes also have some non-standard data in them, like having additional and set of weights and shape key bones, which might not behave quite like you'd expect. 

Supported per-vertex weight count limits can vary across RE Engine games so you may need to keep in mind the specific game's weight limit (this can also vary within the same game depending on the chosen .mdf2, usually the material mmtr path is specially labelled in such cases).

Additional bone weight flag markers are exported with the `WEIGHT2_DUMMY_` name prefix. Similarly, shape key weights are marked with the `SHAPEKEY_` name prefix. Having these behave "correctly" would require some sort of blender specific addon to be useful as far as editing them is concerned. See the "Import/Export" section for a more detailed description and practices of dealing with the dummy bones.