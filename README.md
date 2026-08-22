# Minecraft-Custom-Death_Player_Sounds
# Custom Death Sounds

> *A Fabric server-side mod that plays a custom, server-wide sound whenever a player dies — fully configurable, per-player assignable, and resource pack powered.*

---

## Overview

Custom Death Sounds is a Fabric mod built for Minecraft 1.21.x servers that transforms the default death experience into something your players will never forget. Instead of the standard silence that follows a death, the server instantly broadcasts a custom sound to every online player — making each death a shared, unforgettable moment for the entire server.

The mod is entirely server-side in its logic. All configuration, sound assignment, and event handling happens on the server. Players receive the sounds through an accompanying resource pack, which the server automatically pushes to every connecting client. No client-side mod installation is required from your players — they simply accept the resource pack prompt and the experience is seamlessly delivered.

The project ships as two components that work together:

- **CustomDeathSounds.jar** — the Fabric mod, installed on the server
- **CustomDeathSounds-RP.zip** — the resource pack, hosted remotely and pushed to clients on join

---

## Features

### Per-Player Sound Assignment
Every player on your server can have their own unique death sound. When that player dies, their assigned sound plays globally for all online players. This creates identity — regulars on your server will start to recognize whose death just happened just from the sound alone. Assignments persist across restarts and are stored in a simple JSON config file.

### Global Playback
When a player dies, the sound does not play only for them or only nearby players. It plays for every single online player simultaneously, at full volume, at their own location. Nobody misses it. The moment a death happens, the entire server knows.

### Default Sound Fallback
You can set a default sound that plays for any player who has not been given a specific assignment. This means every death on your server triggers a sound, even for new or unassigned players. If you prefer silence for unassigned players, simply set the default to `none`.

### Live Config Reload
All configuration changes can be applied without restarting the server. The `/cds-reload` command reloads the JSON config file instantly, picking up any edits to sounds, assignments, volume, pitch, or pack settings while the server stays running.

### Volume and Pitch Control
Global volume (0.1 to 2.0) and pitch (0.5 to 2.0) can be adjusted at any time through commands. These values apply to all sound playback across the entire mod, letting you tune the death sound to sit perfectly in the mix of your server's audio environment.

### Death Announcements
Every death optionally triggers a chat broadcast alongside the sound. The announcement format is fully customizable using Minecraft color codes and supports `%player%` and `%sound%` placeholders, so you can craft exactly the message that fits your server's personality.

### Resource Pack Integration
The server automatically pushes the resource pack to every player on join. Players who decline the pack can be automatically kicked using the `requirePack` setting, ensuring the experience is consistent for everyone on the server. The pack URL and SHA1 hash are validated by Minecraft's client, guaranteeing integrity.

### Sound Library
The mod ships with two built-in sounds:

| ID | Description |
|----|-------------|
| `sounda` | A haunting ambient tone — subtle, eerie, effective |
| `importantd` | A dramatic, attention-grabbing sound — impossible to ignore |

Both are high-quality OGG Vorbis files encoded at 44100 Hz, fully compatible with Minecraft's audio engine.

---

## Requirements

| Component | Version |
|-----------|---------|
| Minecraft | 1.21.x |
| Fabric Loader | 0.19.3 or higher |
| Fabric API | 0.141.6+1.21.11 or compatible |
| Java | 21 |

---

## Installation

### Server Setup

1. Download `CustomDeathSounds.jar` and place it in your server's `mods/` folder
2. Ensure Fabric API is also present in `mods/`
3. Start the server once to generate the default config at `config/customdeathsounds.json`
4. Open `server.properties` and add the following resource pack entries:

```properties
resource-pack=https://github.com/Morvex1/Minecraft-Custom-Death_Player_Sounds/releases/download/minecraft/CustomDeathSounds-RP.zip
resource-pack-sha1=42fcfc52c8f14dfb6a5f7483932cc7888bdfcd73
resource-pack-id=customdeathsounds
require-resource-pack=true
resource-pack-prompt={"text":"Accept the Custom Death Sounds resource pack to play on this server.","color":"gold"}
```

5. Restart the server

Players will automatically receive the resource pack prompt when they join. If `require-resource-pack=true` is set, players who decline will be disconnected.

### No Client Installation Required

Players do not need to install anything. The resource pack is delivered automatically by the server on every join.

---

## Configuration

The config file lives at `config/customdeathsounds.json` and is created automatically on first run.

```json
{
  "playerSounds": {},
  "defaultSound": "sounda",
  "volume": 1.0,
  "pitch": 1.0,
  "announceDeath": true,
  "announceFormat": "§c☠ §f%player% §7has died. §8[%sound%]",
  "resourcePackUrl": "https://github.com/Morvex1/Minecraft-Custom-Death_Player_Sounds/releases/download/minecraft/CustomDeathSounds-RP.zip",
  "resourcePackHash": "42fcfc52c8f14dfb6a5f7483932cc7888bdfcd73",
  "requirePack": true,
  "sounds": {
    "importantd": "customdeathsounds:importantd",
    "sounda": "customdeathsounds:sounda"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `playerSounds` | object | Map of player name (lowercase) to sound ID |
| `defaultSound` | string | Sound ID for unassigned players. Use `"none"` to disable |
| `volume` | float | Global playback volume (0.1 – 2.0) |
| `pitch` | float | Global playback pitch (0.5 – 2.0) |
| `announceDeath` | boolean | Whether to broadcast a chat message on death |
| `announceFormat` | string | Chat message format. Supports `%player%` and `%sound%` |
| `resourcePackUrl` | string | Direct download URL for the resource pack |
| `resourcePackHash` | string | SHA1 hash of the resource pack zip |
| `requirePack` | boolean | Kick players who decline the resource pack |
| `sounds` | object | Map of sound ID to Minecraft sound event identifier |

---

## Commands

All commands require operator level 2 or the `customdeathsounds.admin` permission node.

| Command | Description |
|---------|-------------|
| `/cds-help` | Show all available commands |
| `/cds-set <player> <sound>` | Assign a death sound to a player |
| `/cds-remove <player>` | Remove a player's custom sound assignment |
| `/cds-clear` | Remove all player sound assignments |
| `/cds-list` | List all current player assignments |
| `/cds-check <player>` | Check a specific player's assigned sound |
| `/cds-sounds` | List all available sound IDs |
| `/cds-test <sound>` | Play a sound globally right now (for testing) |
| `/cds-testplayer <player>` | Simulate that player's death sound |
| `/cds-volume <0.1-2.0>` | Set the global playback volume |
| `/cds-pitch <0.5-2.0>` | Set the global playback pitch |
| `/cds-announce [on\|off]` | Toggle or set death chat announcements |
| `/cds-reload` | Reload the config file without restarting |

---

## Resource Pack Structure

The resource pack follows standard Minecraft resource pack conventions:

```
CustomDeathSounds-RP.zip
├── pack.mcmeta
└── assets/
    └── customdeathsounds/
        ├── sounds.json
        └── sounds/
            └── custom/
                ├── sounda.ogg
                └── importantd.ogg
```

The `sounds.json` registers the sound events under the `customdeathsounds` namespace, pointing to the OGG files. The pack is compatible with all Minecraft 1.21.x resource pack formats (formats 34 through 61).

---

## How It Works

When a player dies, the server's `AFTER_DEATH` event fires. The mod looks up the dead player's name in the config, resolves their assigned sound (or falls back to the default), then iterates over every online player and plays the sound at their location using a `playSound` packet. This ensures every player hears it at full volume regardless of where they are in the world.

The resource pack is required because sound files live client-side in Minecraft. The server can tell a client to play a sound event by name, but the client must have the actual audio file in a loaded resource pack for the event to produce any audio. The pack is pushed automatically on join via `server.properties`, so players always have it before they could possibly die.

---

## Credits

Developed by **Dark Foul**  
Contributors: **LKA3H**, **MLK3**

---

## License

This project is released for free use on Minecraft servers. You may modify the resource pack and config to suit your server. Redistribution of the mod jar should credit the original author.
