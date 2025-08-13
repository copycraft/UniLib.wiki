# Getting Started with UniLib

This page covers how to add UniLib to your mod using **JitPack** and how to initialize it in your code.

---

## 1. Adding UniLib via JitPack

Add the JitPack repository to your `build.gradle` for Fabric:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```
Then add UniLib as a dependency (replace VERSION with the latest release from JitPack):

```gradle
dependencies {
    modImplementation "com.github.copycraft:unilib:VERSION"
}
```

You can find the latest version number here:
https://jitpack.io/#copycraft/unilib

For example: 

```gradle
dependencies {
    modImplementation "com.github.copycraft:unilib:1.21.1-SNAPSHOT"
}
```

## 2. Basic Initialization

In your mod’s main class:

```java
import com.yourpackage.yourMod.YourMod;

public class ExampleMod {
    private final Unilib unilib = new Unilib("yourmod");

    public void onInitialize() {
        unilib.init();
    }
}
```
To initialize UniLib.