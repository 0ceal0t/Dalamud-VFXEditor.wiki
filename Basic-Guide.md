This is a basic guide to some common modifications you can make with VFXEditor. If you have any problems or questions, please open an [Issue](https://github.com/0ceal0t/Dalamud-VFXEditor/issues). Thank you!

## Finding a VFX
There are many ways to find a specific VFX, and it depends on its origin. For most, you will be able to find them in the VFXselection menu under one of the tabs.

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/select_menu.PNG?raw=true" width="600px">

Otherwise, you can use the live overlay, which will display a live view of active VFXs. **NOTE: you may have to reload the zone you are in for them to show up in the overlay**

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/live_overlay.PNG?raw=true" width="600px">

If all else fails, you can enable "Log All Files" and comb through `dalamud.txt` directly (located in `%appdata%\XIVLauncher\addon\`)

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/log_all_files.PNG?raw=true" width="600px">

## Replacing one VFX with Another
In order to have VFX **A** appear instead of VFX **B**, select **A** as "Data Source" and **B** as "Preview On," Then Click "UPDATE."

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/replace_vfx_with_another.PNG?raw=true" width="600px">

Note that this is only temporary, and if you want the change to be permanent, you will need to export it as a TexTools or Penumbra mod.

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/export_replace_vfx.PNG?raw=true" width="600px">

### Help, it's not showing up!
Certain VFXs are "static," meaning that they show up at a fixed position and don't move (like floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (like a weapon VFX).

If you replace an "actor" VFX with a "static" one, it will not show up, since the game is expecting an "actor" VFX. You can fix this by adding a new binder

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new_binder.PNG?raw=true" width="600px">

Then setting the timeline to the new binder

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/timeline_select_binder.PNG?raw=true" width="600px">

If you replace an "static" VFX with an "actor" one, you may need to set the `Binder` parameter in the timelines and emitters to `[NONE]`

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/select_no_binder.PNG?raw=true" width="600px">

## Hiding a VFX
The best solution is to replace it with a VFX which is completely or nearly invisible. `vfx/common/eff/cmma_shoot1c.avfx` is usually a good choice, or you can just create a "NEW" VFX which will be completely empty.

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new.PNG?raw=true" width="600px">

## Removing Part of a VFX
In order to remove a part of a VFX, you will either need to stop an emitter or particle from being spawned. Emitters are created from timelines and other emitters, while particles are only created from emitters. This will likely be a lot of trial-and-error.

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/timeline_finding_emitters.PNG?raw=true" width="600px">

## Changing a VFX Texture
This currently isn't supported in VFXEditor, and you will need to use something like TexTools.

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/texture_replacement_textools.PNG?raw=true" width="600px">

## Changing a VFX Model
VFXEditor uses the `GLTF` format, which you can import and export using your preferred program (Blender, Maya, etc.).

<img src="https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/model_import_export.PNG?raw=true" width="600px">