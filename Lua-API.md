Content Editor also supports some light scripting features with Lua integration to take care of repetitive tasks quickly for power users.

Available global variables and libraries:
- `_G` and `_VERSION`
- Core language methods (pairs, ipairs, pcall, ...)
- Standard libraries: `bit32`, `string`, `table`, `math`
- Additional global objects:
- `json` (same API as REFramework: https://cursey.github.io/reframework-book/api/json.html)
- `env` (see [LuaWorkspace](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWorkspaceWrapper.cs) for accessible methods and properties)
- `window` (see [LuaWindow](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWindowWrapper.cs) for accessible methods and properties)

User lua scripts are by default stored in `%AppData%/REE-Content-Editor/user/lua` (based on the user data file path setting) and can be picked directly via a searchable combo box as long as they're inside that folder.

**Most lua actions bypass the undo system so be careful what you're doing and don't run code you're not sure about because it could be doing anything.**

Keep in mind that methods usually need to be called with the `:` operator e.g. `env.files:load("path.tex")` when they aren't declared static.

Most types have a `type_info` property that lists all of that type's fields and methods that can be used to find what can be accessed, and `:get_type_name()` method to get the name. You can also auto generate lua type definition files anytime using the `Edit > Dump editor Lua types` menu item and point your code editor to it as a workspace library (see the [.luarc.json](https://github.com/kagenocookie/REE-Content-Editor/blob/master/docs/scripts/.luarc.json) file for an example).

## Macros

The Macro Shelf allows users to create custom macros for their lua scripts with plenty of customization options.

When creating a macro you ***must select a lua script from within the user data file path.***

Give it a name and a description. The description will show up as tooltip whenever you hover over the macro. 
The group option determines which tab the macro will slot into. You can either pick an existing group or create a new one.
After that, choose the most relevant icon from the dropdown menu and adjust its color to your liking.

The **Game Specific** checkbox determines how the macro is handled.
When enabled, the macro will only appear for the game that is currently active.
When disabled, the macro becomes global and will appear for every game supported by Content Editor.
(If you want a macro to show up for only a handful of games, copy the macro json into the corresponding `[userDataPath]/lua/macros/[gameName]/` folders.)

Once you've finished setting up your macro, it can be shared if packaged correctly i.e.:
```
\---lua
    |   
    \---macros
    |   \---global
    |   |       myCool_Global_Macro.json
    |   |       
    |   \---re7rt
    |           myCool_RE7RT_Macro.json
    |           
    \---myScriptsFolder
            myScript_GLOBAL.lua
            myScript_RE7RT.lua
```

## Random script examples
Find the file paths of all ui related msg files (uses same filtering as PAK Browser)
```lua
local files = env:find_files('**ui**.msg.*')
print(files)
```

Find the translation of a specific translation key or guid.
```lua
print(env.messages:translate("CentCE_3300_0010_ch0600"))
print(env.messages:translate_guid("05406aa7-d235-4f31-a3a9-7ee95ca76e8a"))
```

Create a new instance of a RSZ class and add it to a specific .user file.
```lua
local user = env.files:load('natives/stm/event/resource/costumecatalog/ch0200.user.3')
local newInstance = env.types:create('app.TimelineEventCostumeCatalog.Unit')
newInstance._CostumeId = "custom_preset_c123_00"
newInstance._CostumeVariationId = "None"
newInstance._ModelID = 200
newInstance._PresetID = 42
user.resource.File.Instance._Resources:Add(newInstance)
```

Open the editor UI for a specific file
```lua
local file = env.files:load('natives/stm/event/resource/costumecatalog/ch0200.user.3')
window:open_editor(file)
```

Disable the "Translation" flag from all mot clips inside a specific motlist.
```lua
local file = env.files:load('Animation/ch/ch53/motlist/ch53_000_com.motlist.751')
if not file then print('ERROR: File not found') return end

local motlist = file.resource.File
for i = 0, motlist.MotFiles.Count - 1 do
    local animClips = motlist.MotFiles[i].BoneClips
    local motName = motlist.MotFiles[i].Name
    for k = 0, animClips.Count - 1 do
        local clip = animClips[k]
        if bit32.band(clip.ClipHeader.trackFlags, 1) == 1 then
            clip.ClipHeader.trackFlags = clip.ClipHeader.trackFlags - 1;
            print(motName, 'Removed translation from bone', clip.ClipHeader.boneName)
        end
    end
end
file.modified = true
window:open_editor(file)
```