# Basic
1. Uninstall and reinstall the plugin, and make sure it is on the latest version
2. Open the log using `/xllog` and see if there are any errors
3. Make sure you can open the UI using `/vfxedit`

# VFX Isn't Changing
1. Make sure you clicked the "UPDATE" button
2. Check that both the "Data Source" and "Preview On" fields are selected (see [here](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Modifying-or-Replacing-a-VFX) for more information)

# VFX Doesn't Appear at All

> NOTE: this only applies to certain VFXs, and will not fix all issues with them not spawning

Certain VFXs are "static," meaning that they show up at a fixed position and don't move (like floor AOEs), while others are "actor" VFXs, meaning that they follow around a mob or player and are attached to them (like a weapon VFX).

If you replace an "actor" VFX with a "static" one, it will not appear by default. To fix this issue:

1. Open the "Binders" tab
2. Click the plus icon, then "Create"

![](https://github.com/0ceal0t/Dalamud-VFXEditor/raw/main/assets/basic/create_new_binder.PNG?raw=true)

3. Go to the "Timelines" tab
4. Navigate to the first timeline (named `Timeline #0` by default)
5. Select the new binder under "Binder Select"

![](https://github.com/0ceal0t/Dalamud-VFXEditor/raw/main/assets/basic/timeline_select_binder.PNG?raw=true)