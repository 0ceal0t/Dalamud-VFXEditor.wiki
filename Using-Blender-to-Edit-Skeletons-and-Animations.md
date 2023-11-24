# Importing into Blender

When importing a `.gltf` file into Blender, make sure to have _"Guess Original Bind Pose"_ unchecked and _"Bone Dir"_ set to `Blender (best for reimporting)`.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/d6f19570-5668-46af-a9f6-011cc43b658b)

# Editing

FFXIV does not have the concept of bone lengths like Blender does. This means that all what matters is the location of the head (the "fat" part) and the direction of the tail (the "skinny" part). The actual length of the tail doesn't matter, and you can resize it however you want as long as it is pointing the same direction without impacting the actual skeleton (`n_hara`'s tail pictured). This bone in particular tends to have a very long tail because of how Blender's `.gltf` importer works, so I generally make it shorter so it's not blocking my view.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/906bd429-3578-41c4-a73b-2243160e4c0d)

# Exporting from Blender

When exporting, select `gLTF Embedded (.gltf)` as the format.

> If you are using Blender 4.0, use "gLTF Separate" instead. The only difference is that for animations, you need to make sure to keep the `.gltf` and `.bin` files together when moving or renaming them

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/8fe14704-5bf7-490a-8f0f-2cb562d87728)

When exporting animations, make sure to have the motion in a single action, or select _"Active Actions Merged"_ as the "Animation Mode" when exporting to have Blender do it for you. If you're using NLA tracks instead, make sure to select that instead.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/34b5a866-5e6a-4bc5-95c8-e8652a566bd1)

# Importing Animations into VFXEditor

When importing a `.pap` animation using a `.gltf`, make sure that the skeleton which is selected matches the actual skeleton which you want to use. For example, if you are importing an IVCS animation, make sure the 3D preview also has the IVCS skeleton, not the "vanilla" one.

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/f00264d8-e68a-434b-8fe6-483b76ad479f)
