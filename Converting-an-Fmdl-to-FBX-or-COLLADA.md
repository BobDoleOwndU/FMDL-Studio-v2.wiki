After you've imported an fmdl, you may want to convert it to a COLLADA so you can edit the model in external 3D editing software.

1. Select the highest level game object of the model you want to convert in Unity's hierarchy.

![](https://i.imgur.com/hlJOIlg.png)

2. Click the *FMDL Studio > Convert to COLLADA* menu option.

![](https://i.imgur.com/jdN0xBb.png)

3. In the window that opens, choose where you want to export the COLLADA and what you want the COLLADA to be named. Hit enter or click the *Save* button.

![](https://i.imgur.com/sQxIIRl.png)

4. Wait for Fmdl Studio v2 to finish converting the model to a COLLADA.

5. Done! Fmdl Studio v2 will display a message saying *Export successful!* in the console when the conversion has finished.

![](https://i.imgur.com/8354okd.png)

**Note**: If you want normal maps to display correctly in an external 3D editor, you must convert the Fox Engine normal maps to the standard normal map format by doing the following:

1. Copy the texture's alpha channel to the red channel.

2. Invert the texture's green channel.

3. Paint the blue channel completely white.

4. Paint the alpha channel completely white.

**Note 2**: Currently only the albedo map is automatically applied to exported COLLADA files.