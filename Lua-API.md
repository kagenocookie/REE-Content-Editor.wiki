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