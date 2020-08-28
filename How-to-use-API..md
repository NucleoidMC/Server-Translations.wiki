Note: this mod doesn't work in dev because of the way it gathers translations from mod files in mods folder.

# Add to your workspace
Add CurseMaven to your dependency repositories
```Gradle
repositories {
    maven {
        url = "https://www.cursemaven.com"
    }
}
```
Then add Server-Translations to your dependencies
```Gradle
dependencies {
    modCompile "curse.maven:server-translations:3044356"
}
```


# Implementing new translation keys
Translation files path should looks this `data/<modid>/lang/<language code>.json`

# Using new translation keys
Simply create a new TranslatableText using the key.