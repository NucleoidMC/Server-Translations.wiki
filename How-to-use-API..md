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
    modCompile "curse.maven:server-translations:3043737"
}
```


# Implementing new translation keys
It's being done the same way as client side, it's in `assets/<modid>/lang/<language code>.json`

# Sending message to client in their own language
## Sending to all players
```Java
ServerTranslations.sendTranslatedMessageToAll(
   new TranslatableText("translation.key", args), // TranslatableText
   MessageType.CHAT, // MessageType
   Utils.nilUUID(), // UUID
   minecraftServer // MinecraftServer
);
```
## Sending to one player
```Java
ServerTranslations.sendTranslatedMessage(
   new TranslatableText("translation.key", args), // TranslatableText
   MessageType.CHAT, // MessageType
   Utils.nilUUID(), // UUID
   playerEntity // PlayerEntity
);
```
## Getting the translated message for a player
```Java
ServerTranslations.getMessageForPlayer(
   new TranslatableText("translation.key", args), // TranslatableText
   playerEntity // PlayerEntity
); // Returns a LiteralText
```