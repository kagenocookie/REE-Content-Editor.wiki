Content Editor also supports some light scripting features with Lua integration to take care of repetitive tasks quickly for power users.

Available global variables and libraries:
- `_G` and `_VERSION`
- Core language methods (pairs, ipairs, pcall, ...)
- Standard libraries: `bit32`, `string`, `table`
- Additional global objects:
- `json` (same API as REFramework: https://cursey.github.io/reframework-book/api/json.html)
- `env` (see [LuaWorkspace](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWorkspaceWrapper.cs) for accessible methods and properties)
- `window` (see [LuaWindow](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWindowWrapper.cs) for accessible methods and properties)

User lua scripts are by default stored in `%AppData%/REE-Content-Editor/user/lua` (based on the user data file path setting) and can be picked directly via a searchable combo box as long as they're inside that folder.

**Most lua actions bypass the undo system so be careful what you're doing and don't run code you're not sure about because it could be doing anything.**

Keep in mind that methods usually need to be called with the `:` operator e.g. `env.files:load("path.tex")` when they aren't declared static.
