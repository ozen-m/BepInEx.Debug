# BepInEx Debugging Tools
Tools and resources useful for developing and debugging BepInXDX plugins.

You need to have at least [BepInXDX](https://github.com/SP-Tushonka/BepInXDX) installed for most of the tools to work.

## Tools in this repo

### ScriptEngine
Loads and reloads BepInEx plugins from the `BepInEx\scripts` folder. User can reload all of these plugins by pressing the keyboard shortcut defined in the config. Shortcut is F6 by default.
Very useful for quickly developing plugins as you don't have to keep reopening the game to see your changes.

Remember to clean up after the old plugin version in case you need to. Things like harmony patches or loose GameObjects/MonoBehaviours remain after the plugin gets destroyed. Loose gameobjects and monobehaviours in this case are objects that are not attached to the parent scriptengine gameobject. For example:

```cs
private static Harmony _hi;

private void Awake()
{
    _hi = Harmony.CreateAndPatchAll(typeof(Hooks));
    LoadYourResources();
}

private void OnDestroy()
{
    _hi?.UnpatchSelf();
    UnloadYourResources();
}
```

If you want to debug plugins loaded by ScriptEngine you'll have to find the loaded assembly after every reload, since by necessity a new, renamed copy of the plugin assembly is loaded on every reload. You either have to find the loaded plugin in the modules view of your debugger (it will be named something like `data-xxxxxxxxxxxxxxx`, sorting by timestamp can help find it or you can use `Debugger.Break()` in your plugin's init), or you can turn on the `DumpAssemblies` setting and use the dropped dll files to debug (check the setting description for more info).

**How to use:** This is a plugin. Put the compiled DLL into `BepInEx/plugins`.

## External tools and resources

### How use dnSpy debugger
You can debug already built Unity players even if you don't have its source project.
https://github.com/risk-of-thunder/R2Wiki/wiki/Debugging-Your-Mods-With-dnSpy

### Runtime Unity Editor
In-game inspector, editor and interactive console for applications made with Unity3D game engine. It's designed for debugging and modding Unity games.
https://github.com/ManlyMarco/RuntimeUnityEditor#readme
