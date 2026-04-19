After any file with 3D scenes is opened (.scn, .pfb), the Scenes menu shows up in the editor window toolbar with a list of loaded scenes. Clicking one of them will make them active and open the 3D Scene window. All game objects of the active scene will have an additional eye icon next to them in the UI that can used to toggle their visibility.

## Controls
The main 3D view can be navigated by holding down the right mouse button to rotate the camera and the WASD + QE keys to move around. Holding down shift while moving increases the movement speed.

There are several scene-specific hotkeys that are very useful with navigating and decluttering scenes - listed and configurable from Settings > Hotkeys > Scene. 

## Editing flow
The recommended flow for editing any big scene files is to first, create a bundle (Menu > Workspace > Active bundle > Create new...) or pick an existing one from the list if you already have any. This will simplify resource management for the user and let Content Editor handle opening modded files instead of the original ones automatically. If you have an existing mod or some modded files, you can also create a bundle directly from a folder or PAK file.

Whenever you want to edit any file, instead of the normal save/save as buttons you then have an additional "Save to bundle" button. This will automatically set up file paths in the bundle.json file and store the original file's natives/ path so it can be used for mapping the file back to the original file it's supposed to replace. The path can later be edited through the bundle manager.

For some additional resource files like mesh colliders, you may need to reopen the scene (from the scenes menu) or edit the resource path in the component that references it, before it updates in the scene view.

When you're ready to try testing it ingame, you can then use File > Apply patches (loose) or (PAK) to save all active bundles into the game folder. Loose files are usually the better choice when testing, because it's faster to reload files. It will overwrite any unknown mod files so be careful if you have any (non-Content Editor) mods active and modifying the same files. Depending on the game and which files were edited, sometimes reloading from menu to game is enough, sometimes you may need to do a full game restart for changes to apply.
