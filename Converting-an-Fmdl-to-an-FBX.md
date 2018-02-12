# Converting an Fmdl to an FBX
After you've imported an fmdl, you may want to convert it to an FBX so you can edit the model in external 3D editing software.

1. Select the highest level game object of the model you want to convert in Unity's hierarchy.

![](https://i.imgur.com/hlJOIlg.png)

2. Click the *FMDL Studio > Convert to FBX* menu option.

![](https://i.imgur.com/ZR3oCZx.png)

3. In the window that opens, choose where you want to export the FBX and what you want the FBX to be named. Hit enter or click the *Save* button.

![](https://i.imgur.com/8lC2Xdz.png)

4. Wait for Fmdl Studio v2 to finish converting the model to an FBX. This process is quite slow and can take several minutes to complete depending on the model.

5. Done! You'll know Fmdl Studio v2 has finished when it displays a message saying *Done!* in the console.

![](https://i.imgur.com/xjBgg0v.png)

**Note**: If you want normal maps to display correctly in an external 3D editor, you must convert the Fox Engine normal maps to the standard normal map format by doing the following:

1. Copy the texture's alpha channel to the red channel.

2. Invert the texture's green channel.

3. Paint the blue channel completely white.

4. Paint the alpha channel completely white.

**Note 2**: Currently only the diffuse and normal maps are automcatically applied to exported FBXes.