A guide for creating hair accessories from existing hair. For this guide you will need to use [SB3Utility](http://www.hongfire.com/forum/forum/hentai-lair/hf-modding-translation/86573-sb3utility-releases-and-discussion/page41#post4142045).

Some hairs are comprised of multiple meshes and can be separated in to individual accessories.

![Step 1](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/1.png)

Select the animator, mark for copying, and paste in to your new unity3d file. Rename it and give it a unique name.

![Step 2](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/2.png)

Select all the meshes except the one you want to keep and remove them.

![Step 3](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/3.png)

Rename the remaining mesh. This is important to avoid conflicts when importing another copy of the hair for splitting up the remaining parts.

![Step 4](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/4.png)

Remove the empty frames that used to contain the deleted meshes.

![Step 5](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/5.png)

Expand the SkinnedMeshRenderer, select the last bone in the sequence 00,01,02, etc. and click Go To Frame. This will expand the frames for the bones. The ones that did not expand are bones belonging to deleted meshes and can safely be removed. If you delete a frame and one of the bones changes to "invalid bone" you messed up.

![Step 6](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/6.png)

Rename the topmost frame to "N_move". This indicates to the game that these are the transforms moved when you adjust the accessory in the character maker. Without it accessories cannot be adjusted. Rename the rest of the frames as well. Their name doesn't matter so much, but it is important that they do not match the names of the original bones. If you do not rename them, enabling hair FK in studio will generate errors.

![Step 7](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/7.png)

Save the file and reopen it. This will cause SB3Utility to refresh the MonoBehavior data. Double click the DynamicBone MonoBehaviors and remove any where the PathID is 0. These are DynamicBones MBs belonging to the bones that were removed and are no longer needed. Some hair parts may have multiple DynamicBones if they have multiple sets of bones. Others may not have DynamicBones at all.

![Step 8](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/8.png)

Save and reopen again. Double click the ChaCustomHairComponent MonoBehavior. Expand the rendHair array and remove any with a PathID of 0. These are the meshes that were deleted. Expand the rendAccessory array and remove any there with a PathID of 0, if there are any.

![Step 9](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/9.png)

For this to function as an accessory it must have a ChaAccessoryComponent. You can find one in any other accessory. Drag and drop it from the accessory in to your new one.

![Step 10](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/10.gif)

Open the ChaCustomHairComponent and ChaAccessoryComponent MonoBehaviors. Copy the PathIDs from the ChaCustomHairComponent to ChaAccessoryComponent and input them in to the rendNormal array. Every mesh in this animator must be added to the rendNormal array or it cannot function correctly. When properly initialized it will turn green.

![Step 11](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/11.png)

Finally, open the material and set the line color to black.

![Step 12](https://github.com/DeathWeasel1337/KK_Plugins/blob/master/Guides/Hair%20Accessory%20Guide/12.png)
