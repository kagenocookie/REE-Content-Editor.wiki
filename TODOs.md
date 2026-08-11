**New game support checklist**
- generate list file
- verify mesh, tex, check mot/motlist/mottree versions (+ update relevant enums and enum conversions)
- verify mesh skinWeightCount
- deal with RSZ dumps
- file tester: run all formats; fix all formats that should be working
- update ree-lib-resources

**Known issues**
- scene edit modes like to bug out when the target object is hidden/disabled
- RE4(?) nvidia(?) issue, sometimes meshes with skeletons get fucked in render?
- force re-init mesh components if they were initially hidden
- potential aiwayp mesh issue - see dd2 world aiwayp in undersea shrine area, big janky black mesh line sometimes when looking from the right angle

**1.0 release target features**
- major features
    - graphics overhaul (PBR, maybe vulkan)
    - "full" navmesh support
    - make every piece of app UI translatable
- very wanted
    - more feature documentation
    - resolve all known and solvable issues
    - expand aimap support (waypoints)
    - track editor for clips and timelines
    - multi-viewport support? (imgui backend swap - https://github.com/HexaEngine/Hexa.NET.ImGui#multi-viewport-support)

**Nice to have**
- general
    - 2-dimension (planar) movement gizmo control
    - if "publish" for the same mod is detected several times in one session, add a "For testing, you can simply apply patches instead" text somewhere
    - local/global transform gizmo toggle
    - multi selection (in an relevant UI and/or 3D scene view)
    - selectable userdata instance references (e.g. RE4 gimmick_st43_300_p000.scn barrel HitController before/after)
    - adjust extension parsing to allow "3.5_whatever.tex.143221013
    - rsz data filtering (.user files or inside gameobject component data)
    - asset drag/drop into scenes + auto mesh component setup
    - PAK file compression settings
    - basic collider shapes in toolbar
    - RSZ object / game object / component templates
    - rsz copy/paste customization configs via the yaml conigs (e.g. randomize guids), show some sort of UI or auto-edit values where appropriate
        - RE4: `classes: app.Context: clone: ID: randomize`
        - RE9: item StaticInstanceIds ?
    - add a "get all active files (including bundle)" method (specifically for the MessageManager so it can fetch custom names)
- file support
    - gpuc 3D mesh preview, figure out editing
    - jcns re9__ch0100_45_01.jcns.35
    - rmesh
    - mdf2 diff handler (mainly for upgrading with game updates)
- bundles
    - load bundles directly from arbitrary paths
        - store such paths as "name###bundle_path" both for parsing and for imgui display (and tooltip for full path in case there's dupes in the UI)
    - bundle mod file overview
        - something similar to ModOrganizer's conflict detection
        - see a file tree list and a note saying which mod is supplying it, which mods are merged into it, which mods are overridden
    - support bundle dependencies on other bundles
    - multi platform publish
    - multiple target paths per resource (copy one file to multiple outputs, e.g. replace multiple variant meshes with the same mesh)
- navmesh features
    - support deleting "selected" Boundary link pair
    - support navigation exclusions (use collision group masks instead of cfils? include "no cfil" as an option?)
    - other non-mcol collider types?
    - waypoint map file editing
- scripting features
    - add macro button to file editors
    - support custom macro context parameters (e.g. "scene" when opening from scene view, "file" when opening from a file editor)
        - I imagine this would work kind of like groups and filter for the macro list based on how it's opened, like a context type for scene macros, file (format specific?) macros, ...
    - custom hotkeys for macros (need to handle key conflicts though so that might get messy without a bit of a rewrite for how key binds work)
    - lua script input parameters
        - for scripts that need additional parameters, introduce a new helper class that lets the script define its parameters and map it to an imgui window
        - the API could be something like this: `local params = input.params({ path = { type = "string", required = true }, optionalBool = { type = "bool" } })`
        - the script blocks until the user confirms the inputs, or throws a ScriptExecutionCancelled exception if it's cancelled
        - might need to adjust how scripts are called so they don't block the main thread (maybe change it run as async Task, maybe full second thread (would need to work around UI multithreading issues then though), maybe a per-macro setting, maybe it's fine to always do that)
    - [rejected: sounds like a security issue waiting to happen] add bundle installer .lua scripts?
- file conversions
    - mdf2: define configs for reference base mdf2 files (character, static mesh, ...) and auto convert based on names
- meshes
    - swap to https://github.com/ufbx/ufbx for fbx import?
    - find a better fbx exporter; alternatively, fix glb weight export and interface to fbx through blender / other tools
    - .blend import features
        - automate texture + mdf2 setup based on blend file
        - similar _could_ be done on .glb but would probably be more strict on using actual standard setups compared to REE packed textures
    - blend shapes
- scene editing
    - change OBB size handles to move only one side (e.g. move origin together with resize)
    - spotlight: more accurate range / cone handling?
    - support showing only the single selected object's collisions
    - singular gizmo types (pos/rot/scale/free)
    - find references to an object or scene file (finds all hierarchy references)
    - edit mode: terrain / height fields
    - support instantiating a prefab inside a game object (based on prefab path), including "revert to prefab" and "find prefab changes" options
- motlist
    - behavior clip filtering
    - add automatic optimized compression choice for imported anims (should be doable based on the values calculated in `Motfile.RecomputeDenormalizationParams`)
    - clip trimming (expand the `Paste (Customize)` and add a start/end option there?)
    - mottree node graph
    - figure out what the motion "switch" does (~ .motlist.85)
    - behavior clip logic preview
        - app.player.RotationSpeedTrack (DMC5 - affects root rotation)
        - RequestSetCollider tracks
- mesh viewer/mdf2:
    - add warning for different weight limits (RE4 4 vs 8 weight mmtrs)
- pak browser
    - file format picker for filtering (and/or grouping up commonly related formats?)
    - support opening pak browser from unpacked folder instead of paks
    - reuse previous window from PAK browser when opening new files
- niche
    - RE4 tiling terrain shader
- tex
    - support multi-image textures
    - auto generate non-streaming tex counterpart on publish (grab mip2+)
    - allow moving tex viewer instead of pan when clicking on non-image area, or add a dead zone?
    - support NRRx to NRMR conversion
    - native linux GPU support for BC6/7 (if possible?)
    - save .uvs patterns to individual images
- other
    - file list generation for custom mod PAKs
- misc improvements
    - support custom RszInstance default values / templates
    - improve default themes
    - remember fullscreen/normal window state
    - figure out a way to store multi-color icon color lists that doesn't allocate arrays per frame while still allowing real time color change
    - prevent stack overflow crash with circular RSZ references (assuming they're even technically valid - if we ever encounter any files like that in the wild)
    - separate vanilla and bundle thumbnails
- other improvements
    - move per-component visibility checks somewhere to scene root so we don't need to individually check inside every component
    - resource unload for streamed / auto-loaded scenes isn't yet implemented
        -> how would we deal with this?
        - possible reference sources:
            1. resource fields in any open scene (note: mostly irrelevant, we don't load every single referenced resource)
            2. "arbitrary" references like ground components with no direct references (these should probably just unload after processing their shit)
            3. open editors (direct editor)
            4. nested / embedded editors
        - 1 and 2 can be resolved with an IResourceHolderComponent interface that returns an `IEnumerable<string>`
        - ideally if we're gonna run this as a sort of garbage collector, we'd wanna stagger these checks
        - scenes currently don't unload at all
        - resources don't stop being used outside of user input (open files list) which is also main thread only
        - this means that as long as we trigger the "garbage collection" in sync (e.g. start of frame), it won't trigger a race condition issue
        - so then, iterate through all scenes and collect all references, one scene per frame, and if we've reached the last scene, trigger collection for anything open that wasn't also referenced anywhere
        - if the total scene count changes before collection finishes, reset collection back 0
        - instead of one scene per tick, maybe do more based on scene count, we want at most 10s per full collection
    - scenes cannot be manually unloaded except by restarting the app or changing game
        - addition to resource unload algorithm
        - root scenes and modified scenes always stay active as well as their direct referenced resources
        - maybe a flag on scene to mark it as AutoCollectable if it was auto-opened
- other feature requests
    - re9 app.Enumeration injector

**Entity features**
- support creating new entities that have string IDs (RE9)
- checkbox to auto-update other language translations (e.g. edited English into all other languages)
    - maybe include auto MTL translation option as well
- enum modifications (interop with REE-Enum-Injector)
    - custom new enum entries - only through entities?
    - note: multiple different entities can affect the same enum (dd2 app.CharacterID - ch2 monster, ch3 npc, ch1 pawns)
- finish up DD2 item support
    - enum injector integration (done)
    - ingame integration - may need to add bundle "entities" support for icons
        - I'm thinking splitting bundles into editor-time (normal bundles) and "light runtime bundle.json" for ingame stuff a.k.a. DD2CE
- enum injection reqs for dd2 armor style data:
    - override GetValues() and GetNames() via c++ (the dictionaries are initialized in ItemManager.initPartsInfo via substring hacks)
        - we can manually call initPartsInfo() later and the dicts seem to update based on c++ injected enums (basically what the method does is for all the style dicts, TrimExcess() and then populate with Enum.GetNames() + Eum.GetValues())

**Far down the line**
- graphics optimizations
    - occlusion culling (probably through an occlusion mesh render pass)
    - streamline mesh buffers? (use one buffer per full mesh instead of separate submesh buffers); would also simplify LODs
    - LODs (might require streamline mesh buffers to be usable)
    - switch to Vulkan?
- audio
    - https://github.com/Silvris/RingingBloom
    - https://www.nexusmods.com/devilmaycry5/mods/1870
    - https://github.com/vgmstream/vgmstream/tree/master
    - https://www.nexusmods.com/residentevil42023/articles/38
    - https://www.nexusmods.com/monsterhunterwilds/articles/122
    - https://web.archive.org/web/20230830181511/http://modderbase.com/showthread.php?tid=3274
    - https://github.com/hpxro7/wwiseutil
    - https://github.com/bnnm/wwiser
    - https://github.com/seifhassine/REasy
- hopium features
    - live motfsm2 preview
    - live efx preview

**Test sample files**

small user (single object)
E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\common\human\userdata\parameter\job10parameter.user.2

fighter params
E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\common\human\userdata\parameter\job01parameter.user.2

E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\ch253\011\userdata\ch253011param.user.2

via.GameObjectRef
E:\mods\re2r\chunks\natives\stm\sectionroot\userdata\gimmick\door\doorinfo_rpd.user.2

NULL userdata ref
E:\mods\re2r\chunks\natives\stm\sectionroot\sound\resource\snd_userdata\userdata_enemy\em6200\em6200_wwisetagonstoptrigger.user.2

motion "switch" != 0
[re2] natives/x64/sectionroot/animation/player/pl64/list/cmn/cmn_damg.motlist.85
[dmc5] natives/x64/event/gimmick/m16_205c/motionlist/pl0800_event.motlist.85
[dmc5] ?? natives/x64/event/mission06/m06_200/motionlist/m06_200_pl0200_ev01.motlist.85

mot end clip > 1
re3: natives/stm/escape/character/enemy/em9400/animation/list/em9400_gimmick.motlist.524

re8 bone + clip + end clip mot
natives/stm/_ge/character/ch/animation/ch01_6000/motlist/ch01_6000_handsrose.motlist.486

possibly more clip key data?
natives/stm/_anotherorder/animation/ch/chc0/motlist/0th/chc0_jack_cha8_0th_com.motlist.663

**GUI**

natives/stm/gui/ui04/ui0413/ui041301.gui.620035
natives/stm/gui/ui06/ui0606/ui060601_01.gui.620035
natives/stm/gui/ui02/ui0233/ui023301.gui.620035

"RootAttributes" without child GUIs: natives/stm/gui/ui04/ui0413/ui041301.gui.620035

**Navmesh notes**

look into AIMapEffectors - I think these work as exclusions and/or dynamic navmesh modifiers

```cs
namespace via::navigation::AIMapEffector {
    enum ShapeType {
        ColliderBoundary = 0,
        AABB = 1,
        OBB = 2,
        Sphere = 3,
        MeshOutline = 4,
    };
}

/// via.navigation.map.LinkInfo
public partial class LinkInfo
{

	public bool Valid { get => throw new NotImplementedException(); }
	public uint ID { get => throw new NotImplementedException(); }
	public bool Enabled { get => throw new NotImplementedException(); }
	public ulong Attribute { get => throw new NotImplementedException(); }
	public bool Extra { get => throw new NotImplementedException(); }
	public bool TwoWay { get => throw new NotImplementedException(); }

	public bool hasAttribute(string name) => throw new NotImplementedException(); // id: 183284
	public bool isSame(via.navigation.map.LinkInfo info_ptr) => throw new NotImplementedException(); // id: 183285
	public via.navigation.map.NodeInfo queryFromNode() => throw new NotImplementedException(); // id: 183286
	public via.navigation.map.NodeInfo queryToNode() => throw new NotImplementedException(); // id: 183287
	public LinkInfo() {}
}

/// via.navigation.map.PathInfo.DistanceType
public enum DistanceType : int
{
    Raw = 0, // 0x0
    Path = 1, // 0x1
}

/// via.navigation.map.PathInfo.PathObjectAttribute
public enum PathObjectAttribute : int
{
    GlobalPortalPosition = 0, // 0x0
    PossibleNearEnd = 1, // 0x1
    FixNodeCenter = 2, // 0x2
    PassingExtraLink = 3, // 0x3
    SkipThis = 4, // 0x4
    DisableRecalcPortalLine = 5, // 0x5
}
```

**EFX notes**

It's really painful to be manually re-doing structs each game, can we automate this shit somehow?
Findings:
- EffectResource::initialize(via::Stream &)
- calls via::effect::detail::EffectData::initialize(via::Stream &)
- which uses a CreateItemFunction[] array, a list of pointers for all deserializer methods of size equal to Item type count
- each item type has an ::initialize(via::Stream &) method that does a chunk read + assigns values to its fields (mov commands)
- should be mostly automatable?
