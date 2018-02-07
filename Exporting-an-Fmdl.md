# Exporting an Fmdl
This page will run you through converting a model imported into Unity into an fmdl.

## Before Beginning
### Skeleton Information
If you want to import a rigged model, it **must** use the same bone structure as preexisting models. It is recommended to rig custom meshes to bones from an fmdl that's been converted to an FBX. If you decide you want to use a custom rig, the bones **must** at least match the ones from the [important bone list](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki/Important-Bone-List). All bones **must** be parented to an object called *[Root]*. In addition to this, if you plan on adding new bones, their name *must* come alphabetically later than their parent's name. It is highly recommended to follow the bone naming scheme that original fmdls follow.

Additional limitations may apply to custom bones. They have not been thoroughly tested.

### Importing Textures into Unity
Textures must be located at the same path in Unity as they will appear in game. For example, Quiet's face texture is located as */Assets/tpp/chara/qui/Pictures/qui0_face0_def_bsm*. It should be at the same location in Unity.

![](https://i.imgur.com/Z0PuBbl.png)

**Note**: The path's capitalization matters! Because the Fox Engine hashes path names, */Assets/tpp/chara/qui/Pictures* is **not** the same as */assets/tpp/chara/qui/Pictures*! The *A* in *Assets* should be capitalized, as well as the *P* in *Pictures*!

### Setting up Your Model
In the 3D editor you're using for the model, the top of the model should be pointing towards the Y-axis. The model should be left-facing. This is due to Unity using a left-handed coordinate system. You cannot change these values through scales. You must reset the Xforms of the model to actually change the values.

## Getting the Model into Unity
1. Import the model you want to convert to an fmdl into Unity.

2. Bring the model into the scene and position it at 0, 0, 0.

3. Import all of the model's textures into Unity.

## Setting up Materials
1. Click the model's first mesh in the Unity hierarchy.

2. Go to the FMDL Studio > Edit Materials menu option.

![](https://i.imgur.com/b7OEYsE.png)

3. In the window that opens, choose the material from the dropdown that you want to apply to the mesh.

![](https://i.imgur.com/bYz7OGD.png)

4. Click the *Apply Selected Material to Mesh* Button.

![](https://i.imgur.com/bTtzYP7.png)

5. On the right side-panel, the shader applied to the mesh's material will have changed to the appropriate shader for the material you selected. You can expand the material component and scroll down to see the available texture types. Drag your textures into the appropriate slots.

![](https://i.imgur.com/I6hW7jI.png)