# Feasibility: co-op for friends with a Rust backend

Checked 22 December 2026 by reading public source code and project sites. Nothing has been run in the game yet. The likelihoods are judgements, not measurements.

## Answer

| Goal | Likelihood | Why |
|---|---|---|
| Play together without playtest access | High | Existing plugins already do it |
| Rust service that runs and looks after an always-on world | High | Ordinary process, file and web work outside the game |
| Our own C# netcode from scratch | Low to moderate | SE2 Online is about 110,000 lines of C# and still gets frequent stability fixes |
| The game server itself rewritten in Rust | Very low | See below |

## Why the game server cannot be Rust

The server is not just a message relay. It simulates ships, physics, power, inventories, terrain and NPCs, using Keen's C# code and the Havok physics library. The data sent to players is written by the game's own C# serializers. A Rust server would have to reimplement all of that and match it again after every update.

So a copy of Space Engineers 2 has to run the world, with a C# plugin inside it.

## What makes it possible at all

- Even single player runs a client and a server inside one process, with replication between them.
- The retail game has a multiplayer switch, `GameFeatureConfig.MultiplayerEnabled`. Two smaller community mods turn it on and use Keen's unfinished netcode. SE2 Online uses its own netcode.
- Keen's EULA permits free multiplayer plugins and player-hosted servers, if every player owns the game and no game files are redistributed.

## Proposed design

1. **In the game (C#):** the SE2 Online plugin (source available, free use only), unmodified at first. Patch or fork it only where play sessions show a need.
2. **Outside the game (Rust):** one service on the hosting PC. It starts and stops the world, restarts it after a crash, takes rolling save backups, reports who is online and flags version mismatches after updates.
3. **Not planned:** a Rust relay for game traffic. The plugin already connects through Steam or directly, so a relay adds delay without a clear benefit.

## Risks

- **Game updates** can break the plugin until its author fixes it. Mitigation: hold updates, keep backups.
- **Version support is unclear.** The SE2 Online site says 4.0; its latest code has tests against 4.1.1.97. Check against the installed game first.
- **Stability.** The mod's own site warns that its beta can crash or lose saves. Play in a copy of the world.
- **Server files.** SE2 Online's ready-made server download bundles Keen's runtime. The EULA says every server must run from a lawful installation and bars redistributing game files, so ours should use an installed copy of the game.
- **Official co-op** for 4 players is due in early 2027 and could make this unnecessary.

## First test

Two players on the current plugin, in a new world, for 30 minutes: join, walk, build on the same ship, fly it with the other player aboard, mine, save, quit and rejoin. If that holds up, the Rust service is worth building. If not, the notes show what to fix first.

## Sources

- https://github.com/yellow5111/SE2Online (version 0.18.27, commit 25b861d)
- https://se2.online/
- https://github.com/HerrDrobot/Space-Engineers-2-Coop-Mod
- https://github.com/HerrDrobot/Space-Engineers-2-Together
- https://github.com/KeenSoftwareHouse/Se2PrototypeHubandSkill
- https://2.spaceengineersgame.com/eula/
