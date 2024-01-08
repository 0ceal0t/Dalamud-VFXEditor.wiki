# Importing into Blender

When importing a `.gltf` file into Blender, make sure to have _"Guess Original Bind Pose"_ unchecked and _"Bone Dir"_ set to `Blender (best for reimporting)`.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/6397d7b7-b061-484b-a489-1a20c7b528dc)

If the skeleton looks like a bunch of balls, just delete the `Icosphere` object.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/37b2d04b-30ed-4907-a9fc-f1114cf065fd)

# Editing

FFXIV does not have the concept of bone lengths like Blender does. This means that all what matters is the location of the head (the "fat" part) and the direction of the tail (the "skinny" part). The actual length of the tail doesn't matter, and you can resize it however you want as long as it is pointing the same direction without impacting the actual skeleton (`n_hara`'s tail pictured). This bone in particular tends to have a very long tail because of how Blender's `.gltf` importer works, so I generally make it shorter so it's not blocking my view.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/906bd429-3578-41c4-a73b-2243160e4c0d)

# Exporting from Blender

When exporting, select `gLTF Separate` as the format (In older versions of Blender, you can use `glTF Embedded` as well). Select the armature you want to export, and make sure to check `Limit to > Selected Objects`. Everything else can be left as default, although you may want to change `Animation Mode` to `NLA Tracks` if you are using those.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/c6df21a9-275e-4c21-a459-752874264950)

# Importing Animations into VFXEditor

When importing a `.pap` animation using a `.gltf`, make sure that the skeleton which is selected matches the actual skeleton which you want to use. For example, if you are importing an IVCS animation, make sure the 3D preview also has the IVCS skeleton, not the "vanilla" one.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/f00264d8-e68a-434b-8fe6-483b76ad479f)
