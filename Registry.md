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

Once UniLib is initialized, you can register blocks, items, entities, block entities, and networking channels with a single line per entry.

Example:

```java
// Blocks & Items
unilib.add(UnilibTypes.BLOCK("Wheel Of Doom"));
unilib.add(UnilibTypes.ITEM("Magic Sword"));

// Entities & Block Entities
unilib.add(UnilibTypes.ENTITY("Test Entity"));
unilib.add(UnilibTypes.BLOCKENTITY("Test BlockEntity"));

// Networking
unilib.add(UnilibTypes.NETWORK_OUTBOUND("My Packet"));
unilib.add(UnilibTypes.NETWORK_INBOUND("My Packet"));
