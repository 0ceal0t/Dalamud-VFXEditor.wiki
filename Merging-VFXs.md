Merging weapon VFXs is a bit different. The [this thread](https://github.com/0ceal0t/Dalamud-VFXEditor/issues/15) for instructions.

# Step 1: Exporting
1. Select one of the VFXs in the "Data Source" field
2. Navigate to the "Timelines" tab
3. Click the save icon to open the export dialog
4. Make sure "Export dependencies is checked"
5. Select all of the timelines
6. Click "Export" and save it as a `.vfxedit` file

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/export_deps.PNG?raw=true)

# Step 2: Importing
7. Select the second VFX in the "Data Source" field
8. Navigate to the "Timelines" tab
9. Click the plus icon, and then "Import"
10. Select the `.vfxedit` file you created in step 6

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/import_deps.PNG?raw=true)

# Step 3: Merging
11. Navigate to the "Schedulers" tab
12. Create new items for each of the timelines which you imported (Otherwise, they will not be spawned)

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/sched_deps.PNG?raw=true)