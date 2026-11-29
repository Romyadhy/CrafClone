# CrafClone

A Minecraft-like voxel game written from scratch in one C++17 file, on top of
[raylib](https://www.raylib.com/). Infinite procedural terrain, chunk meshing, survival
mechanics — no engine, no asset pipeline, no game framework.

![CrafClone](docs/screenshot.png)

## What it does

- **Infinite terrain** — value-noise heightmap, caves, trees, bedrock floor, and four biomes
  (plains, forest, desert, snow) chosen from a temperature/wetness noise pair, so the ground
  changes as you walk. Chunks generate and recycle around the player.
- **Chunk meshing** — one mesh per 16×16×96 chunk, exposed faces only, vertex ambient
  occlusion baked into vertex colours.
- **Player physics** — gravity, jump, AABB collision resolved per axis, fly mode for building.
- **Building** — DDA voxel raycast, break with per-block mining time, place, 8 block types.
- **Items and tools** — 36-slot inventory, drops with gravity and pickup, pickaxe/axe/shovel
  with a 4× speed bonus and durability, 3×3 crafting grid.
- **Survival** — health and hunger, fall damage with an invulnerability window, apples from
  leaves, death screen and respawn, and mobs: passive wanderers plus hostiles that chase you
  from 12 blocks, hit on contact, and die in two sword-less punches.
- **Feel** — day/night cycle, distance fog, procedural audio, break particles, held-item view,
  pause menu with persisted settings.

## Build

Requires CMake ≥ 3.16 and a C++17 compiler.

```bash
# Arch
sudo pacman -S raylib
# Debian / Ubuntu
sudo apt install libraylib-dev
# macOS
brew install raylib

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/bin/CrafClone
```

On Windows, raylib is vendored in `libs/raylib` — configure and build as above, no extra
install needed.

## Controls

| Input | Action |
|---|---|
| `W A S D` | Move |
| `Space` | Jump (fly up while flying) |
| `Left Ctrl` | Fly down while flying |
| `F` | Toggle fly |
| `Mouse` | Look |
| `LMB` (hold) | Mine / hit a mob |
| `RMB` | Place block / eat food |
| `1`–`9`, wheel | Select hotbar slot |
| `E` | Inventory + crafting |
| `C` | Toggle creative mode |
| `F5` | Save world |
| `F11` | Toggle fullscreen |
| `Esc` | Pause menu |

Gamepad is supported: left stick moves, right stick looks, RT mines, LT places, A jumps,
Y opens the inventory, LB/RB cycle the hotbar.

## Verify

```bash
./build/bin/CrafClone -selftest   # correctness checks, exit 0 = pass
./build/bin/CrafClone -bench      # streaming performance, writes bench.png
```

`world.dat` (block edits) and `settings.txt` are written next to the binary at runtime and are
not tracked by git.

## Documentation

[`DOCUMENTATION.md`](DOCUMENTATION.md) walks through the whole implementation section by
section — why each piece is built the way it is, what was simplified on purpose, and where the
known ceilings are. If you want to learn from the code rather than just run it, start there.

## License

MIT — see [LICENSE](LICENSE). raylib is zlib-licensed; see `libs/raylib/LICENSE`.
