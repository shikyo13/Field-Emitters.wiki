## Choose the file for your game

Download **Field Emitters 1.6.11** for the Minecraft version and loader your instance already uses. In multiplayer, put the matching mod on the server and on every player's client. [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/field-emitters/files) · [Modrinth versions](https://modrinth.com/mod/field-emitters/versions)

| Minecraft | Available loaders | Java |
| --- | --- | --- |
| 1.21.1 | NeoForge 21.1.206 or later in 21.1, Forge 52.1.0 or later in 52, or Fabric Loader 0.16.14 or later | 21 |
| 1.20.1 | Forge 47.4.10 or later in 47, or Fabric Loader 0.16.14 or later | 17 |

1. Put the matching Field Emitters JAR in the instance's `mods` folder, or install it through your modpack launcher.
2. On Fabric, also install **Fabric API** and **Forge Config API Port** for the same Minecraft version. Field Emitters already includes ZeroMods Core and, on Fabric, the Team Reborn Energy library. [Fabric API](https://modrinth.com/mod/fabric-api) · [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port)
3. Add a mod that can supply energy, unless your server has set the field cost to zero. You need a generator or charged cell with a compatible output. Connect it to an emitter base or rail.
4. Start the game. Look for **Field Emitter** in the creative inventory, or use the [crafting recipes](https://github.com/shikyo13/Field-Emitters/wiki/Crafting-recipes) in survival.

## Upgrade an existing world

1. Stop the game and server. Back up the world and configuration together.
2. Replace the old Field Emitters JAR on the server and all clients. Keep only one copy, even if the older file has a shorter name.
3. Start the world. Your networks and settings convert automatically. Check an existing field with the tuner before reopening the server. To roll back, restore the backup and the old mod files.

## Read the energy display

Open **Overview**. **Stored** is the energy available to the network. **Needs** is how much it uses each game tick while running. Compatible power cables can feed any connected member. A lever or redstone block only switches the field.

At the default cost, each projected block uses **2 FE per tick**. A five-block-high wall with five open blocks between its posts has 25 projected blocks and uses **50 FE/t**. A 20-block span measured from base to base has 19 open blocks and uses **190 FE/t**. If **Stored** keeps falling even while the generator runs, compare the generator's output with **Needs**.

## Change energy settings for a world

1. Start the game or server once to generate the config, then close the world or stop the server before editing.
2. On Forge, open `<world>/serverconfig/fieldemitters-server.toml`. On Fabric and NeoForge, open `config/fieldemitters-server.toml` in the instance or server folder.
3. Edit the setting in the relevant section and reopen the world. In multiplayer, the server's settings apply to everyone.

| Setting | Default | What it changes |
| --- | --- | --- |
| `energyPerCellTick` | 2 | Energy used per projected block each tick. Set to 0 for fields that run without a generator. |
| `emitterCapacity` | 100000 | Energy each emitter or rail can store. |
| `emitterTransferRate` | 10000 | Maximum energy one emitter or rail accepts per tick. |

By default, posts and opposing rails connect up to **20 blocks** apart, measured between the blocks. Change `fields.maxConnectionDistance` in the server file to allow 2–128 blocks. Longer fields use more power. The separate client setting `fieldRenderDistance` in `config/fieldemitters-client.toml` controls how far away you can see fields. The default is 128 blocks. Both ends of a link still need loaded chunks.
