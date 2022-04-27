Setting up Fmdl Studio v2 is a relatively easy process.

## Before Starting
Before you open Fmdl Studio v2, you may want to set up a folder with the game's textures unpacked and converted to the dds format. Fmdl Studio v2 can use this folder to automatically find and apply textures to imported models.

To do this, you'll need to unpack the texture files from the QAR archives that contain them.

You'll need GzsTool to do this:

[GzsTool for Ground Zeroes](https://github.com/Atvaark/GzsTool/releases/tag/v0.2)

[GzsTool for The Phantom Pain](https://github.com/BobDoleOwndU/GzsTool/releases/latest)

Once you've got the texture archives unpacked, you can convert the textures from ftex to dds with [FtexTool](https://github.com/Atvaark/FtexTool/releases/tag/v0.4.0).

From there, it is recommended to place all of the converted dds files in a single folder.

**Important**: It is important to retain the original folder structure for the textures. For example, all of Snake's textures should be in the \<Texture Folder\>/Assets/tpp/chara/sna/Pictures folder.

**Note**: Some textures only keep the 2.ftexs and 3.ftexs files in the texture archives. To get the ftex and 1.ftexs files, you'll have to extract them from the model's pftxs archive with GzsTool.

## Running Fmdl Studio v2
1. Download the [Unity Engine](https://unity3d.com/). Fmdl Studio v2 requires at least Unity 2017.3.

2. Download Fmdl Studio v2's [unitypackage](https://github.com/BobDoleOwndU/FMDL-Studio-v2/releases/latest).

3. Create a new 3D project in Unity.

**Note: If you are running Unity 2018.2 or later, you can skip steps 4 and 5.**

4. In Unity, go to and click *Edit > Project Settings > Player* in the menu.

5. On the right side-panel that opens, under *Configuration*, change the *Scripting Runtime Version* to *Experimental (.NET 4.6 Equivalent)*.

6. When the project opens back up, go to and click *Assets > Import Package > Custom Package...*.

7. In the Window that opens, navigate to and select the Fmdl-Studio-v2.unitypackage you downloaded earlier.

8. Choose to import all of the assets.

9. Done!

## Setting Up the Texture Folder
1. Go through the steps in the *Before Starting* part of this page if you haven't already.

2. Go to the *FMDL Studio* menu option.

![](https://i.imgur.com/D2rxP93.png)

3. Click the *FMDL Studio > Set Texture Folder* menu option.

![](https://i.imgur.com/94kFKK5.png)

4. In the window that opens, choose the folder that contains all of the dds textures and click the *Select Folder* button.

![](https://i.imgur.com/zDhMC7g.png)

**Important**: Be sure to select the folder that contains the *Assets* folder and **not** the *Assets* folder itself. Textures will not be automatically imported if the *Assets* folder is selected!

5. Done!

## (Blender Users Only) Install the io_import_collada_normals Plugin
Currently, Blender does not import the normals of COLLADA model files by default. This causes an issue with fmdls as they are usually divided into multiple meshes and auto-generated normals will look incorrect. We can avoid this issue using a plugin.

1. Download the io_import_collada_normals plugin from [this page](https://raw.githubusercontent.com/BobDoleOwndU/io_import_collada_normals/main/io_import_collada_normals.py) by right-clicking anywhere on the page and then clicking *Save as...*.

2. In Blender, go to and click on the *Edit > Preferences...* menu option.

![](https://i.imgur.com/RUALiv2.png)

3. Click the *Add-ons* tab on the left and then the *Install...* button on the top-right.

![](https://i.imgur.com/2i7Up36.png)

4. Navigate to and select the io_import_collada_normals.py file. Then press the Install add-on button in the bottom-right.

![](https://i.imgur.com/wnfKlMC.png)

5. Select the *Community* tab at the top if it's not already selected. Then click the checkbox beside the name of the plugin to enable it.

![](https://i.imgur.com/hidWbTN.png)

6. Done! When you want to import COLLADA files to Blender, do so by choosing the *File > Import > Collada w/ Normals (.dae)* option. This will import them with their original normals intact.

![](https://i.imgur.com/fg6spaM.png)

## Legacy: Linking the Autodesk FBX Converter (Recommended for Blender users)
**This section is legacy inormation and is unnecessary if using the Blender plugin linked in the previous section.**

Currently, Blender does not import the normals of COLLADA model files. By linking Autodesk's FBX Converter, Fmdl Studio v2 can automatically convert its exported COLLADA files to binary FBX using the converter. Binary FBX files will have their normals imported by Blender.

1. Go to the *Fmdl Studio* menu option.

![](https://i.imgur.com/D2rxP93.png)

2. Click the *Fmdl Studio > Set FBX Converter Path* menu option.

![](https://i.imgur.com/q6H1Fet.png)

3. In the window that opens, go to and select \<Converter Installation Location\>\Autodesk\FBX\FBX Converter\2013.3\bin\FbxConverter.exe

![](https://i.imgur.com/0hg7NmB.png)

4. Done! Now after a COLLADA file has been exported, it will automatically be converted to a binary FBX file using the converter.