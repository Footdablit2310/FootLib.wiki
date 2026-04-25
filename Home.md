# How to use this mod (this is a Util + API mod)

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
