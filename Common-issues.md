Some suggestions for fixing frequent issues. Check the other wiki pages for issues and suggestions regarding specific file types.

### I get an error when opening a .scn (or .pfb, .user) file
- If the game was very recently updated, RSZ related resource might not have been updated yet. You can try running "Edit" > "Check for Updated Game Data Cache" to force a redownload in case any of the resources have already been updated and then restarting the editor.
- If you're opening an old file, it might no longer work with the current resources - in that case, you will have to find an older version of the RSZ json that is still compatible with your file. 
- If this is a freshly extracted file, you may have extracted an old version. Instead try opening it directly from the PAK browser, which will always open the latest version of a file.

### The workspace (list file, RSZ file) never finishes loading on launch or prints an error
- If you have a custom RSZ file specified in the game settings, it might have errors in it that make it impossible to load. Try clearing the setting, then run "Edit" > "Check for Updated Game Data Cache" and restart the editor.
- In very rare cases, the initial resource setup sometimes fails for unknown reasons. Deleting the `%appdata%/REE-Lib` folder might fix that by forcing a full reload of all resources.

### Files are missing in the PAK Browser

The list file may be out of date, especially if the game just recently updated. You can try running "Edit" > "Check for Updated Game Data Cache" to force a redownload in case the list file has already been updated and then restarting the editor.

If that fails, you can try manually generating the list file through Edit > Data Generation > Generate List File, and then configure it as the custom list file within the game specific settings. If the file you're looking for is still not found, it might just not exist.

### I can't find X within the PAK Browser

If you hover over the path input bar in the PAK Browser, it will show you the available file filtering rules to find all files matching a pattern. If you're looking for a specific file type, `**.mdf2.*` will find you all known .mdf2 files.

If you know any related files you can try using the Windows > File Search window to find related objects. Search type "By Field" + field type "resource" lets you search by resource file paths. If you know a message text / motion name / other, you can also use the other file format specific search tabs.

### Are (game name) EFX files supported?
If attempting to open the file shows an error message, then no. EFX files have game specific data structures that need to be manually resolved which takes a lot of time. Expect it to take a while for new games to be supported.

### My mesh's textures aren't working ingame!
Most likely a mismatch between the .mesh and the .mdf2 - see https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/Troubleshooting#checkerboard
