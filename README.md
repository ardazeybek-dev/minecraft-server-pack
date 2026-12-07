# minecraft-server-pack

Resource pack for a small Paper 26.1.2 survival server, served through GitHub Pages
so the server can push it to every player via `resource-pack=` in `server.properties`.

Download: https://ardazeybek-dev.github.io/minecraft-server-pack/pack.zip

Current SHA-1: `ca49e8b84599e93b6f4cc7d198ac6226c1b78f8a` (copy it into `resource-pack-sha1`).

## Contents

| Part | Source | License |
|---|---|---|
| Elytra chestplate models | [Elytra Chestplates](https://modrinth.com/datapack/elytra-chestplates), v1.6.0 | MIT |

The pack is unmodified except for `pack.mcmeta`. Resource pack format 84.

## Server setup

Paste these lines into `server.properties` and restart the server:

```properties
resource-pack=https://ardazeybek-dev.github.io/minecraft-server-pack/pack.zip
resource-pack-sha1=ca49e8b84599e93b6f4cc7d198ac6226c1b78f8a
require-resource-pack=false
```

Set `require-resource-pack=true` to kick players who decline the pack.

## Updating

1. Replace `pack.zip`, commit and push.
2. Put the new SHA-1 (`sha1sum pack.zip`) into `resource-pack-sha1` in `server.properties`.

## Pitfalls

- The server sends a single resource pack, so every pack that needs client textures has to be merged into this one zip.
