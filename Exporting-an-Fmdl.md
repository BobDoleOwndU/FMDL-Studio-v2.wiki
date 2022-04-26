This page will run you through converting a model imported into Unity into an fmdl.

## Before Beginning
### Skeleton Information
If you want to import a rigged model, it **must** use the same bone structure as preexisting models. It is recommended to rig custom meshes to bones from an fmdl that's been converted to an FBX. If you decide you want to use a custom rig, the bones **must** at least match the ones from the [important bone list](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki/Important-Bone-List). All bones **must** be parented to an object called *[Root]*. In addition to this, if you plan on adding new bones, their name **must** come alphabetically later than their parent's name. It is highly recommended to follow the bone naming scheme that original fmdls follow.

At maximum, a mesh can be weighted to 32 different bones. This is a limitation caused by the fmdl's bone group formatting, and there is no way around it. If you need to weight the mesh to more than 32 bones, you'll have to break the mesh into individual, smaller meshes.

Additional limitations may apply to custom bones. They have not been thoroughly tested.

### Importing Textures into Unity
Textures must be located at the same path in Unity as they will appear in game. For example, Quiet's face texture is located as */Assets/tpp/chara/qui/Pictures/qui0_face0_def_bsm*. It should be at the same location in Unity.

![](https://i.imgur.com/Z0PuBbl.png)

**Note**: The path's capitalization matters! Because the Fox Engine hashes path names, */Assets/tpp/chara/qui/Pictures* is **not** the same as */assets/tpp/chara/qui/Pictures*! The *A* in *Assets* should be capitalized, as well as the *P* in *Pictures*!

**Note 2**: Textures with hashed names should be moved somewhere inside the */Assets/tpp/* folder. In the image above, all of the model's hashed textures have been moved inside the */Assets/tpp/chara/qui/Scenes/* folder. This is due to Fmdl Studio v2 exporting models in the Ground Zeroes format, which writes path names as plain-text.

### Setting up Your Model
In the 3D editor you're using for the model, the top of the model should be pointing towards the Y-axis. The model should be front-facing. You cannot change these values through scales. You must reset the Xforms of the model to actually change the values.

## Getting the Model into Unity
1. Import the model you want to convert to an fmdl into Unity.

2. Bring the model into the scene and position it at 0, 0, 0.

3. Import all of the model's textures into Unity.

## Setting up Materials
**Note: Materials and the FoxModel and FoxMesh components can be set up via the Fmdl Studio > Copy Mesh Settings menu option. See the [Copy Mesh Settings Tool page](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki/Copy-Mesh-Settings-Tool) for details.**

1. Follow the steps on the [using the material preset editor page](https://github.com/BobDoleOwndU/FMDL-Studio-v2/wiki/Using-the-Material-Preset-Editor) for creating and applying material presets to a mesh.

2. On the right side-panel, the shader applied to the mesh's material will have changed to the appropriate shader for the material you selected. You can expand the material component and scroll down to see the available texture types. Drag your textures into the appropriate slots.

![](https://i.imgur.com/I6hW7jI.png)

3. If any other meshes use the same set of textures, you can drag the material from the right side-panel onto the meshes in the scene, or onto the meshes in the hierarchy, to apply the same material to them.

4. Repeat for each mesh.

## Setting up the FoxModel Component
1. Select the model in hierarchy.

2. Click the *Add Component* button on the right side-panel. Choose the *Fmdl Studio > Fox Model* component.

![](https://i.imgur.com/r1DGk6B.png)

3. Select the model in the hierarchy. There should now be a FoxModel component on the model in the right side-panel. A FoxMesh component will also have been added to every mesh contained in the model.

![](https://i.imgur.com/ygx2tLv.png)

**Note: There is a bug in Unity where components loaded from dlls sometimes won't show up in the add component menu. To solve this, move FMSv2Portable.dll out of the Assets/Plugins folder and then back in. This is a bug on Unity's side; there is nothing that can be done about it on the Fmdl Studio v2 side.**

### Mesh Groups
Each *element* represents one of the model's mesh groups. You can click on an element to expand it and show its settings.

* **Name**: An identifier for the mesh group. Some of these names have special properties. See below for details.
* **Parent**: The parent of this mesh group. If something affects the parent mesh group (i.e. hides it), it will also affect this mesh group.
* **Is Visible**: Sets whether the meshes in this group will be visible by default or not.

**Important**: If you want this model to be playable, there are special mesh groups you should categorize your meshes under.

**MESH_head**: This mesh will disappear when in first-person and when using the int-scope; allowing you to be able to see properly.

**MESH_body**: This mesh will disappear when using the int-scope; allowing you to be able to see properly.

**MESH_arm**: This mesh will not disappear when in first-person; but it will disappear when using the int-scope.

### FoxMesh
Each mesh will automatically have this component added to it when you add the FoxModel component to the main model object.

![](https://i.imgur.com/Hf2tPSW.png)

* **Mesh Group**: The mesh group that the mesh belongs to. See the *important* notice above for details on how meshes should be assigned.

* **Alpha**: The texture alpha properties that will be applied to this mesh.
* * **No Alpha**: Textures applied to this mesh will not have their alpha channels read.
* * **Glass, Glass2, Glass3**: Used for various types of glass meshes. Makes alpha parts of textures partially transparent.
* * **Eyelash**: Textures applied to this mesh will have their alpha channels read. Used specifically for eyelash meshes.
* * **Parasite**: Almost the same as *No Alpha*; but this seems to be used for meshes that use the parasite disappearing effect. It is used by Quiet and the Skulls.
* * **Alpha**: Textures applied to this mesh will have their alpha channels read.

* Choose the Shadow setting.
* * **Shadow**: This mesh will cast a shadow.
* * **No Shadow**: This mesh will not cast a shadow.
* * **Invisible Mesh Visible Shadow**: This mesh will not be visible; but it will cast a shadow.
* * **Tinted Glass**: Used for tinted glass meshes. I.e. sunglasses.
* * **Glass**: Used for glass meshes.
* * **Shadow 2**: Appears to be the same as *Shadow*.
* * **No Shadow 2**: Appears to be the same as *No Shadow*.

## Fixing the Tangents
If the the model has strange shadows appearing on it after applying the normal maps, Unity has probably auto-generated the tangents incorrectly. There are two ways to solve this.

**Note: You may have to adjust the lighting in the scene in Unity to be able to see how the tangents are behaving. You'll want to position the light in front of the model and angle it towards the model.**

![](https://i.imgur.com/HYXvvKD.png)

### Method 1
If the model had tangents and binormals properly set up in the 3D editor,  you can get the model to load the original tangents.

1. Select the model file in Unity.

2. On the right side-panel, change the *Tangents* setting to *Import* and click the *Apply* button. This should cause the model to load its original tangents.

![](https://i.imgur.com/ANyjzr0.png)

### Method 2
If the model didn't originally have tangents, there's an easy way to fix the Unity-generated tangents.

1. Select the model in the hierarchy.

2. Click the *FMDL Studio > Fix Tangents* option. The tangents should be automatically corrected.

![](https://i.imgur.com/AUQojgS.png)

After either solution, the model should look normal.

## Applying Bounding Boxes
**Important**: If you didn't already create an object called *[Root]* in the 3D editor you made your model in, you **must** create it in Unity now. Also make sure all of the model's bones are contained by the *[Root]* object.

Bounding boxes can either be generated for the model by Fmdl Studio v2, or copied from another model.


### Generating Bounding Boxes
1. Select the model in the hierarchy.

2. Click the *FMDL Studio > Generate Bounding Boxes* menu option.

![](https://i.imgur.com/ZzDZ6iH.png)

3. Done! The model should now have bounding boxes.

![](https://i.imgur.com/7u4ynVc.png)


### Copying Bounding Boxes
1. Select the model you want to copy the bounding boxes from in the hierarchy.

2. Click the *FMDL Studio > Bounding Box Tools > Copy Bounding Boxes* menu option.

![](https://i.imgur.com/gMMY9EA.png)

3. Select the model you want to copy the bounding boxes to in the hierarchy.

4. Click the *FMDL Studio > Bounding Box Tools > Paste Bounding Boxes* menu option.

![](https://i.imgur.com/KAR7UvH.png)

5. Done! The bounding boxes will have been copied to the model.

![](https://i.imgur.com/7u4ynVc.png)

### Clearing Bounding Boxes
There is also an option to clear bounding boxes if you run into any issues with them or need to remove them for any reason.

1. Select the model in the hierarchy

2. Click the *FMDL Studio > Bounding Box Tools > Clear Bounding Boxes* menu option.

![](https://i.imgur.com/VudE5ou.png)

3. Done! All bounding boxes will have been cleared from the model.

## Exporting the Model
If you've completed all of the previous instructions correctly, you should now be able to export the model as an fmdl.

### Choosing an Fmdl Version
Fmdl Studio v2 can export to both known fmdl version. There are a few differences between fmdl versions that should be taken into account before choosing which version to export to.

**2.03**:
* Supported by all tested FOX Engine games.
* Strings are stored as plaintext.
* Does **NOT** support hashed strings. This means that any hashed information including bone names, texture names, material names, mesh group names, etc... will be lost on export.
* Slightly larger file size.

**2.04**:
* Only supported by The Phantom Pain and Survive.
* Strings are stored as hashes. This means that original names are lost on export and need to be added into a dictionary in order to be recovered.
* Supports hashed strings. This means that strings do not need to be unhashed to be used.
* Slightly smaller file size.

A general recommendation is, if you're exporting to TPP or Survive, use version 2.04. Otherwise, use 2.03.

You can select which version to export to through the *FMDL Studio > Fmdl Version* menu option.

![](https://i.imgur.com/E85j3Rz.png)

### Exporting

1. Choose the model in the hierarchy.

2. Click the *FMDL Studio > Export FMDL* menu option.

![](https://i.imgur.com/5sfCllY.png)

3. In the window that opens, choose where you want to save the exported fmdl and hit enter or click the *Save* button.

![](https://i.imgur.com/8IrE4hb.png)

4. Done! Your fmdl should now be exported!

5. If you want to be sure that your model was exported correctly, import it back into Fmdl Studio v2 and make sure there are no errors.