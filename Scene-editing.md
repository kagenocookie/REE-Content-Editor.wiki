After any file with 3D scenes is opened (.scn, .pfb), the Scenes menu shows up in the editor window toolbar with a list of loaded scenes. Clicking one of them will make them active and open the 3D Scene window. All game objects of the active scene will have an additional eye icon next to them in the UI that can used to toggle their visibility to help declutter the view.

## Controls
The main 3D view can be navigated by holding down the right mouse button to rotate the camera and the WASD + QE keys to move around. Holding down shift while moving increases the movement speed.

There are several scene-specific hotkeys that are very useful with navigating and decluttering scenes - listed and configurable from Settings > Hotkeys > Scene. 

## Editing flow
The recommended flow for editing any big scene files is to first, create a bundle (Menu > Workspace > Active bundle > Create new...) or pick an existing one from the list if you already have any. This will simplify resource management for the user and let Content Editor handle opening modded files instead of the original ones automatically. If you have an existing mod or some modded files, you can also create a bundle directly from a folder or PAK file.

For scene editing it's usually best to start by opening the master/main scene file from the PAK Browser for whichever game you're trying to edit. Most of the games have preset bookmarks pointing to the main scene file. From there, you then navigate to the specific location/area/scene you're trying to modify. Once you've identified which exactly scene it is, save it to bundle before starting to make your changes. Clicking on any 3D mesh in the scene will select the game object it belongs to, showing you all of its components. The main ones to look for are Mesh and Colliders, but of course all components exist for something.

When you have an active bundle, whenever you want to edit any file, instead of the normal save/save as buttons you then also have an additional "Save to bundle" button. This will automatically set up file paths in the bundle.json file and store the original file's target path so it can be used for mapping the file back to the original file it's supposed to replace. You can also use "save to bundle as new file" to make a full copy that will not replace the original file, this is usually useful if you're trying to add new content or alternative outfits. The target path can be edited through the bundle manager at any time.

For some additional resource files like mesh colliders, you may need to reopen the scene (from the scenes menu) or edit the resource path in the component that references it, before it updates in the scene view.

When you're ready to try testing it ingame, you can then use File > Apply patches (loose) or (PAK) to save all active bundles into the game folder. Loose files are usually the better choice when testing, because it's faster to reload files. It will overwrite any unknown mod files so be careful if you have any (non-Content Editor) mods active and modifying the same files. Depending on the game and which files were edited, sometimes reloading from menu to game is enough, sometimes you may need to do a full game restart for changes to apply.
