# Voxim

> [!WARNING]
> **Work in progress.** Voxim is a personal project and nowhere near a playable game. This README describes the ideas behind it and the technical answers I found for them so far. Where something is only an idea, it says so.

A medieval, post-apocalyptic multiplayer action RPG that runs in the browser. Something broke the old world; you survive in what is left. The game is not a story you are told but an ecosystem you live in: a handful of simple systems that feed each other until the world feels alive.

![In game: a grove with named NPCs, HUD and minimap](docs/screenshots/game-grove.jpg)

![In game: bandits close in at a crossroads while a trader stands by](docs/screenshots/game-bandits.jpg)

---

## Why I built this

Voxim is not a serious product. It is an attempt, and I had several reasons to make it:

- **The perfect game in my head.** I have been a gamer all my life, and the game I want to play does not exist. This is my try at it.
- **Web technology at its limit.** I wanted to find out what WebTransport, WebGL and a modern browser can carry today.
- **Somewhere between a browser game and a full game.** Not a small canvas game, not a client you install, but a real 3D world that opens in a tab.
- **A system, not just a game.** I did not want to design levels and quests by hand. I wanted to build a virtual world that keeps living on its own.
- **A few minds above the crowd.** Most NPCs run on behaviour trees. A few elevated ones, kings and rulers, are meant to get a language model behind them: they receive the state of their world and decide whether to go to war with another city or stop trading with you. Those decisions are not random, they have a reason, and they actually change the world.
- **All art from data.** No hand-made 3D models. Terrain, trees, characters, weapons and props are generated from data and grammars, procedural enough that no two look the same. The technique works at its core: thousands of generated trees, each turned and varied, and generated bodies and weapons. It does not look finished yet, but it is all data.

---

## The idea

Survival pressure makes you gather. Gathering feeds crafting, crafting feeds fighting, fighting makes you build, building attracts NPCs, NPCs need food and beds, food needs farms, farms need tools, tools need ore. And round it goes.

Nothing on top of that is scripted. Economies, factions and politics should follow from the pressure the systems create and from how players and NPCs respond to it. The design goal is **emergence from composition**: few rules, combined freely.

The project has two halves, and this README keeps them apart:

- **[Engineering](#engineering)**: how a world this size is served, generated and kept consistent.
- **[Game design](#game-design)**: what the player does and why it should feel the way it does.

Each half lists what is already built (with the technical solution) first, then the ideas that are not built yet.

---

## Engineering

### Built

**One process per tile.**
The world is cut into tiles of 512 × 512 units, and each tile runs in its own server process. Around them sit a few services that scale on different axes: a gateway for login and routing (it steps out of the data path after the handshake), a coordinator for world level state, an atlas service that bakes the world, and a separate AI service so a slow model can never stall a game tick. Tile servers are stateless on disk: a fresh container with the same tile id restores itself from Postgres. Tiles register with a heartbeat and are evicted when it stops.
*Deno, TypeScript, Postgres, Docker Compose. See [ARCHITECTURE.md](ARCHITECTURE.md).*

**Edges first: neighbours that never talk to each other.**
Two adjacent tiles are generated independently, on different servers, yet the path at their border lines up. The trick is to decide everything shared on the world map first. A gate's position on a shared edge comes from a hash of that edge's identity, so both sides compute the same offset without asking each other. Rivers are described per tile as an entry and an exit point, by the same rule. The voxel surface is displaced by a function of world position only, so there are no visible seams either.

![Atlas: a 5×5 world, coloured by temperature, moisture and altitude, with the gate graph that links neighbouring tiles](docs/screenshots/atlas-world.png)

**Level generation as a typed pipeline.**
Inside a tile, generation is a chain of pure, deterministic stages (`Transformer<In, Out, Params>`). The compiler rejects stages that do not fit together. Every stage draws from its own seed, so tuning a late stage never changes an early one. Refactors are guarded by byte-identical snapshot tests of every preset. The atlas inspector shows each stage with its hash and timing, caches unchanged stages, and lets you swap or reorder them live.

![Level generation for one tile, left to right: noise field, corridor network, terrain, zone graph with named places](docs/screenshots/levelgen-pipeline.png)

**Paths first, rooms emerge.**
The open world should feel like one large dungeon. Junctions are scattered with Poisson-disk sampling, connected by a Delaunay triangulation, thinned to a spanning tree plus a few extra loops, and carved as splines. Rooms then appear where many paths meet: the more connections a junction has, the more likely it becomes a room. Zones get roles from their size and degree (plaza, crossroads, grove, dead end), and wild plateaus above the paths are reachable only by stairs.

![Atlas drill-down into one tile with portals and stair edges](docs/screenshots/atlas-tile.png)

**Four primitives instead of fifty systems.**
Stamina, hunger, poison, dodging and boss waves are the same thing underneath. Gameplay is built from four primitives on one ECS: **Action** (anything that has windup, active and recovery phases), **Resource** (a bounded value with rates and thresholds), **Modifier** (effective value = (base + sum) × product) and **Trigger** (when event X, do Y). A new behaviour is one handler file plus one `register()` call, and every content id is validated at boot.

**Deterministic writes inside a tick.**
Systems write deferred, so no system sees another's writes before the tick ends. An early version applied all sets before all removes and let the last writer win, so two hits in the same tick counted as one. Writes now go into an ordered op log with a deferred read-modify-write (`world.mutate`). The same lesson as event logs versus last-write-wins in any backend.

**An ECS that serialises itself.**
I did not want to hand-write network code for every new feature, so the network layer is generated from the ECS. A component is declared once: its name, its default, whether it is networked, a stable wire id and a binary codec built from a field schema. The compiler refuses a networked component without a wire id. From then on the server finds every networked component on its own, the world tracks which ones changed this tick, and only those go to the clients whose area of interest contains the entity. Add a component, and it replicates. The same codecs also write the save games and carry a player across a tile border, so one description serves the wire, the disk and the handoff. The network stack was written once and keeps working as the game grows. It can still be optimised, but it never has to be rewritten per feature.

**Netcode in the browser over WebTransport.**
Inputs go out at about 60 Hz as unreliable datagrams (UDP-like, over QUIC); state comes back at 20 Hz as binary deltas on a reliable stream, plus position snapshots paged into datagrams that fit under the QUIC MTU. The client predicts and reconciles; the server rewinds targets by the measured round trip when a sword lands. Inputs are hardened against NaN values, forged timestamps and reordered datagrams. Fog of war costs 8 KB per player and tile (256 × 256 bits).

**Crossing a tile border.**
Walking through a gate serialises the whole player, including the item entities they carry and their fog map, hands it to the next tile through the gateway, and rebuilds it there; the client opens a new connection to the new tile. A stable handoff key keeps a player from existing twice. The code path is in place, but it has not yet been played end to end with several tiles running at once.

**Built with AI agents.**
Most of the code was written by AI coding agents working under rules I set and review. `CLAUDE.md` is the contract (refactors replace, never accrete; no shims, no feature flags; data and code change in the same commit). [TICKETS.md](TICKETS.md) holds open work, [CHANGELOG.md](CHANGELOG.md) is the audit trail with commit hashes. Agents run in parallel lanes on separate worktrees, audits are cross-checked by independent reviewers, and a Playwright harness lets an agent play the game: take screenshots, press keys, read world state, and line up client, server and gateway logs on one timeline.

### Ideas, not built yet

- **The whole world in 16 bits per tile.** Each tile summarises which of its four gates are connected internally in one `u16`, and the coordinator builds the world graph from those numbers ("can I get from here to there?") without knowing any tile's interior. The summary is already computed at bake time and collected; the live loop (a tree falls, the tile re-floods, the number changes, the graph updates) is not.
- **Tiles that start on demand.** Today the set of tile servers is fixed; spawning them when players arrive is designed but not built.
- **Generated, then lived in.** The world is baked deterministically from a seed, and player changes are stored on top. What should survive when the world is baked again is an open design question.
- **Rulers with a language model behind them.** Ordinary NPCs stay on behaviour trees; only elevated ones, such as the ruler of a city, consult a model, and only when something happens (a raid, a shortage, a broken treaty). The model gets only the tools a player king would have, such as posting jobs, sending caravans or proposing trade, and the engine validates and executes them. The service exists with mocked answers and a utility-AI fallback; real model calls and city founding are not done.

---

## Game design

### Built

**Directional, real-time combat.**
Your character faces the cursor, attacks arc forward, blocking is directional and flanks hurt. Parrying staggers the attacker and opens a counter window. Attacks telegraph their windup, hits land with hitstop and knockback, and poise decides who staggers. The reference is the weight and timing of Vermintide, not a hotbar rotation.

**A light survival layer.**
Hunger, thirst, stamina and poise are all the same Resource primitive. Day and night change the light and the threat.

**Items are what they are made of.**
A recipe asks for "any wood" or "any metal" and computes the result from the material's properties with a small formula language. The same sword deals 27 damage with an iron blade and 30 with a steel one, because steel is harder, not because a table says so. A new wood is one data file, not a set of duplicated recipes.

**Knowledge is a thing in the world.**
Skills are Lore: knowledge that exists as tomes and scrolls. You internalise it by reading, write it back down to keep it, and recipes themselves are Lore you have to know.

**Death as succession.**
When you die, your heir takes over at the family workbench. Tomes in the family library and gear in the family treasury survive; what you only knew in your head is gone.

**Quests as a key and lock graph.**
Each tile places its points of interest (encounters, boss fights, waves, puzzles) on a dependency graph, so the reward of one opens the next and every tile stays solvable. A stair to a locked plateau is raised into the terrain when you use the right trinket.

**A voxel look that is not Minecraft.**
Everything is voxels, but every vertex is displaced by its world position, so terrain, buildings, items and characters share one organic surface. Bodies, weapons and props are generated from grammars built on four shape words, with a fixed pool of variants per tile so thousands of instances stay cheap to render. NPCs run on the same systems as players and decide with behaviour trees.

### Ideas, not built yet

- **Abilities composed from Lore fragments.** What you can do depends on which pieces of knowledge you hold and how they combine, instead of picking from a menu.
- **Settlements that grow from infrastructure.** Hire wanderers at a workbench; give them food and beds and they stay, neglect them and they leave. Productivity follows from what you built, not from sliders.
- **Cities, trade and politics** that nobody scripts, driven by the city AI above.
- **Corruption.** The catastrophe as an ongoing force that seeps into the land and into you, with the most powerful knowledge in the worst places. An early version was removed and will come back at a different scale.

---

## Running it

You need Docker and Deno. The dev stack starts Postgres, the gateway, coordinator, atlas, one tile server and the client build:

```
deno task compose-fresh
```

The atlas inspector is then at http://localhost:8082, the asset studio at http://localhost:8888.

## Repository map

| Package | What it does |
|---|---|
| `packages/engine` | ECS core: world, components, events, physics math. No game code. |
| `packages/codecs`, `packages/protocol` | Binary codecs and wire messages shared by server and client |
| `packages/content` | Data-driven game definitions loaded from JSON |
| `packages/levelgen`, `packages/atlas` | Typed generation pipeline, world baking, inspector |
| `packages/tile-server` | Authoritative game server for one tile |
| `packages/gateway`, `packages/coordinator` | Login, routing, handoff, world level state |
| `packages/ai-manager` | Model calls for city decisions (mocked) |
| `packages/client`, `packages/devtools` | Browser client (Three.js) and asset studio |

Deeper reading: [Vision.md](Vision.md), [SPEC.md](SPEC.md), [ARCHITECTURE.md](ARCHITECTURE.md), [DESIGN_LANGUAGE.md](DESIGN_LANGUAGE.md).
