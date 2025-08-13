# Registry

This page explains how to register things in **UniLib** using the `unilib.add(...)` API.

> **Prerequisite:** You’ve already created and initialized your UniLib instance in your mod’s `onInitialize`:
>
> ```java
> public class ExampleMod {
>     public static final Unilib unilib = new Unilib("examplemod");
>     
>     public void onInitialize() {
>         unilib.init();
>     }
> }
> ```

---

## 1. Basic Registration

Once UniLib is initialized, you can register blocks, items with a single line per entry.

Example:

```java
// Blocks & Items
unilib.add(UnilibTypes.BLOCK("Wheel Of Doom"));
unilib.add(UnilibTypes.ITEM("Magic Sword"));
```
You can do Capitalazation Since Inside the library it automatically uses the toId() function based on this:
| Input           | toId()          |
|-----------------|-----------------|
| Wheel Of Doom   | wheel_of_doom   |
| Magic Sword     | magic_sword     |

The library automatically looks for a texture at the normal 
```path
assets.yourMod.textures
``` 
location.

You dont even need to add models since UniLib automatically makes the Models, ItemModels and Blockstates.
