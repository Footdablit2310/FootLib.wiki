# How to use this mod

**build.gradle**
```
implementation("maven.modrinth:footlib:${footlib_version}") // adding dependency in gradle groovy or kotlin
```

**gradle.properties**
```
footlib_version = //gradle.properties use the newest supported version (for your build) on Modrinth
```

**neoforge.mods.toml**
```
[[dependencies.${mod_id}]] //This is neoforge.mods.toml
modId = "footlib"
type = "required" # you can change this
versionRange = "[${footlib_version},)" # you can change this
ordering = "NONE" # you can change this
side = "BOTH"
```
# Why use this mod
- To use Utils to remove some repetitive code
- To make simpler and less code
- To increase performance because of there being less code to index
- To save storage
- To use my mods ONLY public API.
If using a local .jar then remove the repo block and use implementation files(filepath)
But if building the file manually then do NOT turn on caching, it breaks the gradlew env.