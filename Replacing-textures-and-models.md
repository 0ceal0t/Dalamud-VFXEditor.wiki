# Textures

Navigate to the "Textures" tab, select your desired texture, then click "Import". The following image types are currently supported:

- PNG (not recommended)
- DXT1 DDS
- DXT3 DDS
- DXT5 DDS
- A8 DDS

> NOTE: THE DIMENSIONS OF IMPORTED IMAGES MUST BE POWERS OF 2!

# Models

VFXEditor uses the GLTF format, which you can import and export using your preferred program (Blender, Maya, etc.). The "Import" and "Export" options can be found in the "Models" tab.

If you are making a model to import into a VFX, make sure that it is comprised of only 1 mesh, and that it has 2 UV maps

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/blender_uv.png?raw=true)

You also need to make sure the model has a color attribute. Click on the mesh you want to export, navigate to the mesh settings (the green icon), and press the plus icon next to "Color Attributes" **if it doesn't have one already**. Create a new one named `COLOR_0` (this exact name is **important**) with the settings `Face Corner` and `Byte Color`. The color itself isn't important, and you can change it to whatever you like, or use the vertex paint tool on it.

![image](https://user-images.githubusercontent.com/18051158/182937239-a024a3e4-b6be-4909-b1cc-8ca6ae067642.png)

## Exporting

When exporting from your 3D Editor (once again using Blender as an example), make sure to do so as a `gLTF Embedded` with the `.gltf` extension. Also make sure the UVs, Normals, Tangents, and Vertex Colors are all being exported.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/blender_export.png?raw=true)

## Troubleshooting

Depending on your mesh, the gLTF addon can have trouble exporting it with tangents. You can check if this is the case by clicking `Window > Show console` in Blender.

You can solve it by apply the [triangulate modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/triangulate.html) to the mesh or using the [triangulate tool](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/face/triangulate_faces.html), as mentioned in this [issue](https://github.com/KhronosGroup/glTF-Blender-IO/issues/172).

![image](https://github.com/0ceal0t/Dalamud-VFXEditor/assets/18051158/0730f82d-39ff-456d-9413-7783008e73fa)

If you are still having issues, try the following:
- Select the mesh in object mode
- Enter edit mode (either using the `tab` key or the dropdown in the top-left corner)
- Select all vertices by pressing `A`
- Press `M` to open the merge menu, then select "By Distance"

## Known Issues with old gLTF Addon Versions
There are some issues and regressions with the Blender gLTF add-on, especially relating to vertex colors, and you might need to take the following steps to resolve them. This is using Blender version `3.2.2`.

First, make sure your version of the gLTF add-on is up-to-date. You can find the menu in `Edit > Preferences > Add-ons`. If it is `3.3.17` or above, you can skip updating the add-on.

![image](https://user-images.githubusercontent.com/18051158/182936145-5b9a61c0-44b6-413b-b3a9-b6129675ddaa.png)

Otherwise, download a dev build of the addon from [here](https://github.com/KhronosGroup/glTF-Blender-IO).

![image](https://user-images.githubusercontent.com/18051158/182936381-4268165c-8367-4041-be9c-6b218c23a56a.png)

Extract the `.zip` file, then replace Blender's version of the addon with the dev build. This should be done while Blender is closed.

![image](https://user-images.githubusercontent.com/18051158/182936683-1ba83147-8aaa-41fb-a1d1-54fcae145dba.png)