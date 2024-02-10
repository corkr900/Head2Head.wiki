#### Table of Contents
[Custom Rulesets and Adding/Removing Categories](#How_to_Add_Categories)

[Head2Head.yaml Format](#Head2Head_dot_yaml_Format)
- [Configuration](#Configuration_Options)  
- [Icons](#Icons_Provided_by_Head_2_Head)  
- [Objective Types](#Available_Objective_Types)  

[Troubleshooting](#Troubleshooting)

**Note from the dev:** since this functionality provides a massive range of customization, not all features have been thoroughly tested and some combinations of features may not have been tested at all. If something seems broken or isn't working the way this wiki says it does, please contact me on Discord (corkr900) so I can know about the issue and hopefully fix it!

# How to Add Categories and Rulesets

Head 2 Head looks for a file named `Head2Head.yaml` in the base directory of any mod (beside the mod's `everest.yaml`). No further configuration is necessary for Head 2 Head to load the yaml.

### I made a map or map pack and want to build cool race categories for it

Or maybe the default set of categories Head 2 Head shows isn't right for some reason.

Not a problem. Make a `Head2Head.yaml` file beside your `everest.yaml` and hide default categories that need to be hidden and/or add custom categories that your map should have.

If you want to require the player to take a specific route for the run, try using the `EnterRoom` objective type. If you need something more complex, try using the `Flag` objective type and add flag triggers or something else to your map to raise a flag that Head 2 Head can respond to. If that still does not give you enough control, you can trigger the completion of arbitrary objectives from code using [the Head 2 Head ModInterop API](https://github.com/corkr900/Head2Head/wiki/API-Reference#customobjectivecompletedstring-objectivetypeid-areakey-area).

### I'm a Head 2 Head enjoyer and want to make funny categories for vanilla or modded maps

Or maybe I want to hide default categories that I know I'm never going to select.

Not a problem. Make a folder/directory in `Celeste/Mods/` and make a `Head2Head.yaml` in there. It will still get loaded even without being part of a larger mod! Your category will be loaded in and selectable in game. Other players do not need to have the yaml to play the custom matches you create.

### I'm an event organizer and I want to provide an out-of-the-box ruleset to use for the event

Not a problem. Make a folder/directory in `Celeste/Mods/` and make a `everest.yaml` and `Head2Head.yaml` in there. Technically the everest file is optional, but I recommend distributing the ruleset as a standalone mod this way. There is a special section of the Head2Head.yaml for rulesets, as described below. Rulesets also unlock the `Role` option, so you can keep a tighter handle on the goings-on by preventing participants from creating matches at any time, for example.

# Head2Head dot yaml Format

Example `Head2Head.yaml` that:
* Adds Any% category for a custom campaign, The Inward Climb
* Removes the ARB + Heart category from Old Site
* Adds a Bny% category to Old Site:
```yaml
Fullgame:
  - ID: TheInwardClimb/AnyPct
    Name: Head2Head_CategoryName_AnyPercent
    Icon: Head2Head/Categories/Clear
    LevelSet: corkr900/TheInwardClimb
    StartingMap: corkr900/TheInwardClimb/00_Prologue
    AllowCheatMode: false
    Objectives:
      - Type: ChapterComplete
        ID: corkr900/TheInwardClimb/07_Epilogue
IndividualLevels:
- Map: Celeste/2-OldSite
  Side: A
  RemoveCategories:
    - ARBHeart
  AddCategories:
    - ID: corkr900/Vanilla/OldSite/Bny
      Name: Bny%
      Icon: Head2Head/Categories/BnyPct
      Phases:
        - Map: Celeste/2-OldSite
          Side: A
          Objectives:
          - Type: CassetteCollect
        - Map: Celeste/2-OldSite
          Side: B
          Objectives:
          - Type: ChapterComplete
```

### Configuration Options

* The top-level element for full-game category additions is `Fullgame`
  * `ID` is a unique ID for the category. I recommend using the same naming conventions as the other unique paths in full mods, or including your username for unassociated category additions
  * `Name` is the user-facing name of the category. It can be either a dialog key that will be looked up from the language file, or it can just display as-is. I recommend using the former when possible because it allows translating the category name so everyone sees it in their own system language. The dialog keys for category names provided by Head 2 Head are below, you can use those without needing to add anything to your own language file.
  * `Icon` is the path to the icon in the GUI atlas to use for the category. See below for a list of icons provided by Head2Head, or you can add your own.
  * `LevelSet` is the Level Set identifier for the levels that the run is to be done in. This is used to place it correctly in the UI and to make sure you can't cheat the objectives by, for example, collecting berries from a different campaign.
  * `StartingMap` is the SID of the map to launch everyone into when beginning the race.
  * `AllowCheatMode` is a simple true / false that controls whether activating cheat mode during the run will result in a DNF.
  * `Objectives` - A List of objectives that must be completed to stop the timer. See below for objective types.

* The top-level element for IL additions and removals is `IndividualLevels`. It is just a list of levels, each with their own additions/removals.
  * `Map` properties must match the map's SID. Vanilla SIDs are shown below and mod map SIDs are equal to the map's path from the `Maps/` folder, not including `Maps/` itself or `.bin`. For B and C sides, use the same SID as the A side.
  * `Side` properties should be set to either `A`, `B`, or `C`. If not defined, `A` is the default used.
    * `Map` and `Side` properties in the `IndividualLevels` list define where the category appears in the selector UI, not necessarily where the run actually occurs.
    * `Map` and `Side` properties in the phase elements define where the run actually occurs for ILs
  * Category ID is a string used internally to uniquely identify the category. Recommended format: `username/campaignName/mapName/categoryName`  
  * `Icon` is the path to the icon image starting from (and not including) `Graphics/Atlases/Gui/`. It is shown in the category selector. You can add your own icons or use one of the icons Head 2 Head uses for the standard categories.
* Any objective can define a `Description` that will control how it appears in the Helpdesk's "What is this category?" UI. Descriptions should be kept to just a few words as they will not line wrap.
* There are other properties available to use on the objective definition, depending on what objective is used.

* The top-level element for rulesets is `Rulesets`
  * `ID` **REQUIRED** - a unique ID for the ruleset. I recommend using the same naming conventions as the other unique paths in full mods to avoid ID collisions.
  * `Name` is the user-facing name of the ruleset. It can be either a dialog key that will be looked up from the language file, or it can just display as written. If you plan to distribute the ruleset, I recommend using the former because it allows translating the category name so everyone sees it in their own system language. **Use short (1-3 words) names** because long names force the mod options screen to expand the right column to accommodate it and pushes important stuff off-screen.
  * `Roles` is a list of roles that can be used with the ruleset. If not set, only the default `None` will be used. Available roles are listed below.
  * `Chapters` **REQUIRED** - a list of ruleset-defined chapters. For each chapter, these options are available:
    * `Name` is the user-facing name of the chapter. It can be either a dialog key that will be looked up from the language file, or it can just display as written.
    * `MapSID` is the SID of the actual map associated with this ruleset chapter. This should be used if there is an actual map, but is not required.
    * `Icon` is the path for the icon to use. If using `MapSID`, this is not required since Head 2 Head will look up the icon from the map's data.
    * `Sides` **REQUIRED** - a list of "sides" in the chapter; the equivalent of A/B/C sides in the UI, but are not required to be A/B/C sides. For each side, these options are available:
      * `Name` is the user-facing name of the side. It can be either a dialog key that will be looked up from the language file, or it can just display as written.
      * `Icon` is the icon to use on the tab in the UI.
      * `Categories` **REQUIRED** is the list of categories available in this side. For category formatting, see the section above about formatting `IndividualLevels` categories.

#### Categories that can be removed (case sensitive):  
`Clear`  
`HeartCassette`  
`ARB`  
`ARBHeart`  
`CassetteGrab`  
`FullClear`  
`MoonBerry`  
`FullClearMoonBerry`  
`OneFifthBerries`  
`OneThirdBerries`  
`TimeLimit`  

#### Icons Provided by Head 2 Head
  
`Head2Head/Categories/ARB`  
`Head2Head/Categories/ARBHeart`  
`Head2Head/Categories/CassetteGrab`  
`Head2Head/Categories/Clear`  
`Head2Head/Categories/Custom`  
`Head2Head/Categories/FullClear`  
`Head2Head/Categories/FullClearMoonBerry`  
`Head2Head/Categories/HeartCassette`  
`Head2Head/Categories/MoonBerry`  
`Head2Head/Categories/OneFifthBerries`  
`Head2Head/Categories/OneThirdBerries`  
`Head2Head/Categories/TimeLimit`  
`Head2Head/Categories/BnyPct`  
`Head2Head/Categories/Golden`  
`Head2Head/Categories/WingedGolden`  
`Head2Head/Categories/BlueHeart`  
`Head2Head/Categories/RedHeart`  
`Head2Head/Categories/YellowHeart`  

#### Available Roles

`None` - Default behavior  
`Practice` - Default behavior  
`Participant` - Cannot make matches, can only join matches created by a `Host` using the same ruleset. Cannot start matches or use helpdesk features that would interfere with everyone in the match.  
`Host` - Can make matches for `Participant`s to join, but cannot join themself. Can start and end matches they haven't joined. Miscellaneous other features are also available, such as the helpdesk option to send a `Participant` a match pass (a 1-time ticket to create a match of their choosing) or to adjust the time limits that participants have available on a time-limited match.

#### Translated Category Titles Provided by Head 2 Head

`Head2Head_CategoryName_Clear` - Chapter Clear  
`Head2Head_CategoryName_HeartCassette` - Heart + Cassette  
`Head2Head_CategoryName_ARB` - All Red Berries  
`Head2Head_CategoryName_ARBHeart` - All Red Berries + Heart  
`Head2Head_CategoryName_CassetteGrab` - Cassette Grab  
`Head2Head_CategoryName_FullClear` - Full Clear  
`Head2Head_CategoryName_MoonBerry` - Moon Berry  
`Head2Head_CategoryName_FullClearMoonBerry` - Full Clear with Moon Berry  
`Head2Head_CategoryName_OneThirdBerries` - One Third Berries  
`Head2Head_CategoryName_OneFifthBerries` - One Fifth Berries  
`Head2Head_CategoryName_TimeLimit` - Time Limited  
`Head2Head_CategoryName_Custom` - Unnamed Custom Category  
`Head2Head_CategoryName_AnyPercent` - Any%  
`Head2Head_CategoryName_AllRedBerries` - All Red Berries  
`Head2Head_CategoryName_TrueEnding` - True Ending  
`Head2Head_CategoryName_AllCassettes` - All Cassettes  
`Head2Head_CategoryName_BnyPercent` - Bny%  
`Head2Head_CategoryName_AllHearts` - All Hearts  
`Head2Head_CategoryName_OneHundredPercent` - 100%  
`Head2Head_CategoryName_AllChapters` - All Chapters  
`Head2Head_CategoryName_AllASides` - All A Sides  
`Head2Head_CategoryName_AllBSides` - All B Sides  
`Head2Head_CategoryName_AllCSides` - All C Sides  
  
#### Available Objective Types

`ChapterComplete` - In full-game categories, you **must** define either `Count` to require a specific number of chapter completions, or `ID` which should match the SID of the map you are requiring. If you define `ID` you may optionally also define `Side` in the objective.

`HeartCollect`

`CassetteCollect`

`GoldenBerry`

`WingedGoldenStrawberry`

`Strawberries`
* Requires `Count`

`MoonBerry`
* Can use `Count` (default 1 if not provided)

`TimeLimit`
* Requires `TimeLimit` in minutes:seconds (e.g. `TimeLimit: 10:00`)

`EnterRoom`
* Requires `ID` matching the name of the room (visible in debug map)

`Flag`
* Requires `ID` matching the flag to listen for (See [Useful Flags](https://github.com/corkr900/Head2Head/wiki/Reference#potentially-useful-flags))

`Keys`
* Requires `Count`

`CustomCollectable`
* Can use `Count` (default 1 if not provided)
* Requires `ID` - the ID of the custom collectable. It will probably match the entity name shown in the title of the properties window in Ahorn / Loenn, but reach out to the developer of the collectable entity if that doesn't work.

`CustomObjective`
* Requires `ID` - the ID of the custom objective. IDs are hardcoded by the developer of the mod that triggers its completion so reach out to them for information.

# Troubleshooting

If your custom categories aren't appearing, check your log.txt file for any messages from Head2Head. If there aren't any, ask corkr900#1038 on Discord for support.