This is a basic guide to some common modifications you can make with VFXEditor. If you have any problems or questions, please open an [Issue](https://github.com/0ceal0t/Dalamud-VFXEditor/issues). Thank you!

## Glossary
- Finding a VFX
- Replacing a VFX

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
This menu can be found by click on the magnifying glass icons

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/select_menu.PNG?raw=true)

Otherwise, you can use the live overlay, which will display a live view of active VFXs. **NOTE: you may have to reload the zone you are in for them to show up in the overlay**. This can be opened with the eye icon.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/live_overlay.PNG?raw=true)

If all else fails, you can enable "Log All Files" in the "Settings" tab and comb through `dalamud.txt` directly (located in `%appdata%\XIVLauncher\addon\`)

## Replacing one VFX with Another
In order to have VFX **A** appear instead of VFX **B**, select **A** as "Data Source" and **B** as "Preview On," Then Click "UPDATE."

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/replace_vfx_with_another.PNG?raw=true)

Note that this is only temporary, and if you want the change to be permanent, you will need to export it as a TexTools or Penumbra mod.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/export_replace_vfx.PNG?raw=true)

### Help, it's not showing up!
Certain VFXs are "static," meaning that they show up at a fixed position and don't move (like floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (like a weapon VFX).

If you replace an "actor" VFX with a "static" one, it will not show up, since the game is expecting an "actor" VFX. You can fix this by adding a new binder

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new_binder.PNG?raw=true)

Then setting the timeline to the new binder

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/timeline_select_binder.PNG?raw=true)

If you replace an "static" VFX with an "actor" one, you may need to set the `Binder` parameter in the timelines and emitters to `[NONE]`

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/select_no_binder.PNG?raw=true)

## Hiding a VFX
The best solution is to replace it with a VFX which is completely or nearly invisible. `vfx/common/eff/cmma_shoot1c.avfx` is usually a good choice, or you can just create a "NEW" VFX which will be completely empty.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/create_new.PNG?raw=true)

## Removing Part of a VFX
In order to remove a part of a VFX, you will either need to stop an emitter or particle from being spawned. Emitters are created from timelines and other emitters, while particles are only created from emitters. This will likely be a lot of trial-and-error.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/timeline_finding_emitters.PNG?raw=true)

## Changing a VFX Texture
This currently isn't supported in VFXEditor, and you will need to use something like TexTools.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/texture_replacement_textools.PNG?raw=true)

## Changing a VFX Model
VFXEditor uses the `GLTF` format, which you can import and export using your preferred program (Blender, Maya, etc.).

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/docs/basic/model_import_export.PNG?raw=true)