# Research: modding Space Engineers 2

Checked 22 December 2026. SE2 is in alpha and this dates quickly.

## Two ways to mod

| | Content mod | Code plugin ("prototype") |
|---|---|---|
| Can change | Blocks, models, sounds, voxels, skyboxes, definitions | Almost anything, in C# |
| Tools | VRAGE3 Mod HUB and Editor (Steam > Tools > "Space Engineers 2 - ModSDK"), Blender add-on | .NET SDK 9+, Harmony, Keen's starter project |
| Shared through | Steam Workshop | GitHub or directly. Not Workshop or mod.io |
| Survives updates | Not checked | Often breaks |

There is no official gameplay code API yet. On 30 November Keen said a ModAPI is targeted for "the coming months". Networking code therefore has to be a plugin for now.

## Plugin basics (from Keen's starter project)

- A plugin is a public class implementing `Keen.VRage.Core.Plugins.IPlugin`, loaded with `SpaceEngineers2.exe "-plugins:<path>.dll"`.
- It targets .NET 9, references the installed game DLLs in place, and patches methods with Harmony.
- Keep all code that touches the game in one folder, so an update means fixing that folder only.
- Single player already runs a client session and a server session in one process. Movement, power and production are simulated on the server side; rendering, UI and input are on the client.
- Building and testing needs Windows and the Steam version of the game.

## Rules (EULA sections 2, 3, 5 and 9A)

- Allowed: decompiling Keen-owned managed code to make plugins, free sharing, multiplayer plugins and player-hosted servers.
- Every player needs a lawful copy, and the server owner must allow the plugin. No use on Keen-operated servers.
- Not allowed: redistributing game files, assemblies or decompiled source; tampering with third-party tech such as Havok or FMOD; cheating or malware; earning money without a written agreement.
- SE1 vanilla blocks may be ported to SE2. SE1 DLC content may not.

This is a summary, not legal advice. Read the EULA before publishing.

## Official multiplayer

- A free public playtest went live around 11 December 2026: one host plus up to 3 friends, as a separate Steam app with access granted in waves. Workshop mods download on join. Plugin support is not stated.
- 4-player co-op is on the roadmap for early 2027.
- Full multiplayer has no date. Dedicated servers are planned for later.

## Existing community multiplayer mods

- **SE2MP**: open beta with player-hosted worlds and dedicated servers. Its site says 21 of 25 tracked features work, and that mined terrain does not sync to joiners. A critic's blog says it is closed source and charges for server hosting; not independently confirmed.
- **Space Engineers 2 Together** (HerrDrobot): alpha, targets host plus 3 clients.
- **SE2 Online** (yellow51; the ATLAS-0321 repo is an older copy): free, source available, actively updated, with co-op hosting and dedicated servers. Its licence allows changes and free sharing but bars charging money. See [feasibility.md](feasibility.md).
- **SE2-Tether** (Blean69): its repo could not be read.

## Implications

1. Basic 4-player co-op would compete with an official version due within months.
2. Gaps Keen has not dated: more than 4 players, dedicated servers, persistent worlds, admin tools.
3. A mod adding gameplay on top of official co-op avoids writing netcode, but depends on the playtest or release accepting plugins.

## Sources

- https://2.spaceengineersgame.com/space-engineers-2-alpha-vertical-slice-1-5-modding/
- https://2.spaceengineersgame.com/prototypes/
- https://blog.marekrosa.org/2026/11/space-engineers-2-prototypes-make-the-game-your-own/
- https://github.com/KeenSoftwareHouse/Se2PrototypeHubandSkill
- https://2.spaceengineersgame.com/eula/
- https://2.spaceengineersgame.com/roadmap-2/
- https://2.spaceengineersgame.com/public-multiplayer-playtest/
- https://support.keenswh.com/spaceengineers2/pc/announcement/space-engineers-2-alpha-public-multiplayer-playtest
- https://se2mp.com/
- https://yellow51.dev/blog/space-engineers-2-multiplayer-mod
- https://github.com/HerrDrobot/Space-Engineers-2-Together
- https://github.com/yellow5111/SE2Online
- https://github.com/Blean69/SE2-Tether
