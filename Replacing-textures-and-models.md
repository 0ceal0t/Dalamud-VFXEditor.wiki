# Textures

Navigate to the "Textures" tab, select your desired texture, then click "Import". The following image types are currently supported:

- PNG (not recommended)
- DXT1 DDS
- DXT3 DDS
- DXT5 DDS
- A8 DDS

> NOTE: THE DIMENSIONS OF IMPORTED IMAGES MUST BE POWERS OF 2!

In order to export your texture changes, you must use a TexTools or Penumbra mod. Texture replacements are not reflected when just saving as an `.avfx` file.

# Models

VFXEditor uses the GLTF format, which you can import and export using your preferred program (Blender, Maya, etc.). The "Import" and "Export" options can be found in the "Models" tab.

If you are making a model to import into a VFX, make sure that it is comprised of only 1 mesh, and that it has 2 UV maps

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/blender_uv.png?raw=true)

When exporting from your 3D Editor (once again using Blender as an example), make sure to do so as a `gLTF Embedded` with the `.gltf` extension. Also make sure the UVs, Normals, Tangents, and Vertex Colors are all being exported.

![](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/assets/basic/blender_export.png?raw=true)

## Known issues with Blender exporting
There are some issues and regressions with the Blender gLTF add-on, and you might need to take the following steps to resolve them. This is using Blender version `3.2.2`.