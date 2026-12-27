# Parity with Toggle Nametags

Upstream: [Greek/ToggleNametags](https://github.com/Greek/ToggleNametags), commit `10b96c4`,
CC0-1.0.

| Upstream | Here |
|---|---|
| Key `-`: hide all name tags | Players, named mobs and item frames within 72 blocks, again each tick |
| Any number of name tags | At most 256, the nearest (limit of `entity_name_tag_set_hidden`) |
| Key `M`: hide the boss bar | The same |
| Key `]`: show your own name tag | The same: Minecraft draws it in third person (`Gpu.set_own_name_tag`) |
| Grey chat message for each key | The same, translatable |
| Settings screen (`/ntconfig`, Mod Menu) | Mod list config button, no command |
| Nametag background opacity, 0 to 1, times 0.25 | The same (`Gpu.set_name_tag_style`). At 1, the default, your own Text Background setting is kept; upstream sets 0.25 |
| Nametag text shadow, off by default | The same |

## Better than the original

| What | Proof |
|---|---|
| Messages are translation keys. Upstream builds them with `Component.literal` (`NametagsToggleListener`) | test "the nametag key hides players and named mobs, and shows them again" |
