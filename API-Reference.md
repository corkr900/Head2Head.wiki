

##### Table of Contents  
[Overview](#Overview)  
[How to Use](#How_to_Integrate_Your_Code_Mod_with_Head_2_Head)  
[API Reference](#Available_ModInterop_functions)

# Overview

Head 2 Head uses [ModInterop](https://github.com/EverestAPI/Resources/wiki/Cross-Mod-Functionality#modinterop) to allow other code mods to register custom entities and events for Head 2 Head integration.
For any issues/questions, reach out to corkr900#1038 on Discord.

# How to Integrate Your Code Mod with Head 2 Head

The Head 2 Head API uses [ModInterop](https://github.com/EverestAPI/Resources/wiki/Cross-Mod-Functionality#modinterop).

### Add a Conditional Dependency to Your Mod

In your Everest.yaml:
```yaml
  OptionalDependencies:
    - Name: Head2Head
      Version: 1.0.8
```

### Make a ModInterop class

```cs
[ModImportName("Head2Head.API")]
public static class Head2HeadAPI {
    public Func<bool> HasMatch;
    public Func<bool, bool> CurrentlyInMatch;
    public Action<string, Func<BinaryPacker.Element, bool>> RegisterHeartType;
    public Action<string> RegisterConditionalHeartType;
    public Action<string> RegisterCassetteType;
    public Action<string, Func<BinaryPacker.Element, bool>> RegisterConditionalCassette;
    public Action<string, AreaKey, EntityID> CustomCollectableCollected;
    public Action<string, AreaKey> CustomObjectiveCompleted;
}
```

### Initializing and using the Interop

* Call `typeof(Head2HeadAPI).ModInterop();` in your module's `Load()`
* Register custom heart & cassette types in `Load()` after initializing the API
* Other ModInterop functions can be called at any time

# Available ModInterop functions

### `bool HasMatch()`

Call this if your mod needs to know whether the player currently has a match staged (includes staged, joined, in match, completed, and DNF statuses)

### `bool CurrentlyInMatch(bool includeUnstarted)`

Call this if your mod needs to know whether the player is currently in a match. The `includeUnstarted` parameter controls whether to include joined matches that haven't started yet.

Use this to control behavior that should change during a race - for example, heart gates should always open so the player is able to complete the run, or you may want to hide collectables like custom golden berries or speed berries. Note that a future update to Head 2 Head may add golden berry objective compatibility; if that happens the API will be updated at that time to add checks for that.

### `RegisterHeartType(string entityTypeID)`

Use this in your EverestModule's `Load()` function to register custom types of crystal hearts or entities/triggers that are capable of spawning crystal hearts. The string you pass to `entityTypeID` must match that in the CustomEntityAttribute applied to the type of the entity/trigger. If the heart always ends the chapter, even without "End Level on Heart" set in map metadata, **do not register the type**.

### `RegisterConditionalHeartType(string entityTypeID, Func<BinaryPacker.Element, bool> condition)`

Same as `RegisterHeartType(string entityTypeID)` but provides a condition to check before treating it as an actual heart. An example of when to use this is if you have a "isFake" setting like the vanilla heart.

### `RegisterCassetteType(string entityTypeID)`

This is the same as the custom heart types, except for Cassettes. Only use this for custom cassettes that act the same as a vanilla cassette (i.e. unlock the B side and expected to have no more than 1 per chapter). Otherwise, register it as a custom collectable.

### `RegisterConditionalCassette(string entityTypeID, Func<BinaryPacker.Element, bool> condition)`

Like the contitional heart type register but for cassettes.

### `CustomCollectableCollected(string entityTypeID, AreaKey area, EntityID id)`

If your code mod has a custom collectable, it should call this function when it is colleacted to notify Head 2 Head. This allows race categories to include the custom collectables.

### `CustomObjectiveCompleted(string objectiveTypeID, AreaKey area)`

If your code mod has custom mechanics that might make sense as an objective to include in a speedrun, call this function when it is done. Examples may include unlocking an ability, interacting with a custom entity, etc.

If you feel it would be useful to have a trigger to drop into a map that would trigger a custom objective event, let me (corkr900#1038 on discord) know. I have not made it yet because dependency generators will treat it as a required dependence any Head 2 Head should only ever be an optional dependency, but if enough people want it then I could do it.
