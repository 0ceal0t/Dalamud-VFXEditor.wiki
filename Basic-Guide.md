This is a basic guide to some common modifications you can make with VFXEditor. If you have any problems or questions, please open an [Issue](https://github.com/0ceal0t/Dalamud-VFXEditor/issues). Thank you!

## Glossary
- [Finding a VFX](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#finding-a-vfx)
- [Replacing One VFX With Another](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#replacing-one-vfx-with-another)
  - [Help, It's not Showing Up!](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#help-its-not-showing-up)
- [Hiding a VFX](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#hiding-a-vfx)
- [Merging Two VFXs](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#merging-two-vfxs)
- [Changing a VFX Texture](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#changing-a-vfx-texture)
- [Changing a VFX Model](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Basic-Guide#changing-a-vfx-model)

## Finding a VFX
There are many ways to find a specific VFX, and it depends on its category. For most, you will be able to find them in the VFX selection under the "Game" tab. The categories include:
- Item: weapon glow effects
- Status: VFX for buffs and debuffs
- Action: VFXs triggered by skills and other actions
- Non-Player Actions: same as "Action," but used by non-player, such as boss attacks
- Zone: VFXs specific to an in-game region, such as a background or weather effect
- NPC: miscellaneous VFXs associated with NPS. This is based on a list manually put together by member of the CMTools team
- Emote: VFXs triggered by performing an emote
- Gimmick: special fight VFXs, such as the Knights of the Round animation

This menu can be found by clicking on the magnifying glass icons

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/select_icon.PNG?raw=true)

Otherwise, you can use the live overlay, which will display a live view of active VFXs. **NOTE: you may have to reload the zone you are in for them to show up in the overlay**. 

This view can be toggled with the eye icon in the upper-right corner

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/live_overlay.PNG?raw=true)

If all else fails, you can enable "Log All Files" in the "Settings" tab and comb through `dalamud.txt` directly (located in `%appdata%\XIVLauncher\addon\`)

## Replacing One VFX With Another
In order to have VFX **A** appear instead of VFX **B**, select **A** as "Data Source" and **B** as "Preview On," Then Click "UPDATE."

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/replace_vfx_with_another.PNG?raw=true)

Note that this is only temporary, and if you want the change to be permanent, you will need to export it as a TexTools or Penumbra mod. This can be done by clicking the "Save" icon

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/export_icon.PNG?raw=true)

### Help, it's Not Showing Up!
Certain VFXs are "static," meaning that they show up at a fixed position and don't move (like floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (like a weapon VFX).

If you replace an "actor" VFX with a "static" one, it will not show up, since the game is expecting an "actor" VFX. You can fix this by adding a new binder in the "Binders" tab, by clicking the "+" icon, then "Create"

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new_binder.PNG?raw=true)

Then changing the `Binder Select` in the "Timelines" tab to your new binder.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/timeline_select_binder.PNG?raw=true)

## Hiding a VFX
The best solution is to replace it with a VFX which is completely or nearly invisible. `vfx/common/eff/cmma_shoot1c.avfx` is usually a good choice, or you can just create a "NEW" VFX which will be completely empty by clicking the "New File" icon, then "Blank"

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new.PNG?raw=true)

## Merging Two VFXs
First, open up one of the VFXs, navigate to its timeline, and export it an its dependencies by clicking the "Save" icon, then "Selected + Dependencies." If this VFX has multiple timelines, you will have to do this for each of them.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/export_deps.PNG?raw=true)

Next, open up the other VFX, and import each of these files by clicking the "+" icon, then "Import"

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/import_deps.PNG?raw=true)

Finally, navigate to the "Scheduler" tab, create a new "Item," and set the "Target Timeline" to the newly imported timeline. Again, if you have imported multiple timelines, you will need to create an item for each of them.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/sched_deps.PNG?raw=true)

## Changing a VFX Texture
Navigate to the "Textures" tab, select your desired texture, then click "Import." The following image types are currently supported:
- PNG
- DXT1 DDS
- DXT5 DDS
- A8 DDS

**THE DIMENSIONS OF IMPORTED IMAGES MUST BE POWERS OF 2!**

Note that in order to export your texture changes, you must use a TexTools or Penumbra mod. Texture replacements are not reflected when just saving as an `avfx` file.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/concern_tex.PNG?raw=true)

## Changing a VFX Model
VFXEditor uses the `GLTF` format, which you can import and export using your preferred program (Blender, Maya, etc.). The "Import" and "Export" options can be found in the "Models" tab.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/model_import_export.PNG?raw=true)

If you are making a model to import into a VFX, make sure that it is comprised of only 1 mesh, and that it has 2 UV maps

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/blender_uv.PNG?raw=true)

Also, when exporting from your 3D Editor (once again using Blender as an example), make sure to do so as a `gLTF Embedded` with the `.gltf` extension. Also make sure the UVs, Normals, Tangents, and Vertex Colors are all being exported

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/blender_export.PNG?raw=true)
