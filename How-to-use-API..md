# Implementing new translation keys
It's being done the same way as client side, it's in `assets/<modid>/lang/<language code>.json`

# Sending message to client in their own language
## Sending to all players
Use 
```Java
ServerTranslations.sendTranslatedMessageToAll(
   new TranslatableText("translation.key", args), // TranslatableText
   MessageType.CHAT, // MessageType
   Utils.nilUUID(), // UUID
   minecraftServer // MinecraftServer
);
```
## Sending to one player
Use
```Java
ServerTranslations.sendTranslatedMessage(
   new TranslatableText("translation.key", args), // TranslatableText
   MessageType.CHAT, // MessageType
   Utils.nilUUID(), // UUID
   playerEntity // PlayerEntity
);
```