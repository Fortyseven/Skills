---
name: hue-control
description: Control Philips Hue lights via the huectrl.py CLI tool. Use this skill whenever the user mentions lights, Hue, smart lighting, turning lights on/off, brightness, color, scenes, rooms, or any smart home lighting request — even if they phrase it casually like "brighten the room" or "set a mood" or "check my lights". Always use this skill for Hue light operations; do not attempt to call the Hue API directly.
allowed-tools: bash
---

# Hue Light Control

Control Philips Hue lights using `/home/fortyseven/dev/huectrl/huectrl.py`.

## How to run commands

All commands run from the project directory using `uv`:

```bash
cd /home/fortyseven/dev/huectrl && uv run python huectrl.py <command> [args]
```

The script uses a cached `.hue_cache.json` for read commands and connects live for write commands. A valid pairing key must exist (run `--pair` once if not paired).

## Commands reference

### Read commands (use cache)

These read from cache. Do NOT add `--refresh` unless the user explicitly asks to refresh or says something like "give me the current status" or "fetch fresh data":

```bash
uv run python huectrl.py lights          # List all lights with status
uv run python huectrl.py lights --refresh # Force fresh fetch from bridge
uv run python huectrl.py rooms           # List all rooms
uv run python huectrl.py scenes          # List all scenes
uv run python huectrl.py groups          # List grouped lights
```

### Write commands (always live)

```bash
# Turn a light on/off
uv run python huectrl.py set <light_id_or_name> --on
uv run python huectrl.py set <light_id_or_name> --off

# Set brightness (0-100)
uv run python huectrl.py set <light_id_or_name> --brightness 50

# Set color (hex, with or without #)
uv run python huectrl.py set <light_id_or_name> --color ff00ff

# Combine properties
uv run python huectrl.py set <light_id_or_name> --on --brightness 80 --color 00ff00

# Affect all lights
uv run python huectrl.py set --all --off
uv run python huectrl.py set --all --brightness 30

# Recall a scene (by ID or name substring)
uv run python huectrl.py recall <scene_id_or_name>
uv run python huectrl.py recall rain     # matches "It's Raining"
```

## Output format

### Lights output

```
  [1] Living Room Lamp  on=true  brightness=75%  color=#ffcc00
  [2] Bedroom Strip     on=false  brightness=0%
```

- `[N]` = light ID (use this or the name for `set` commands)
- `on` = power state
- `brightness` = 0-100%
- `color` = hex color (only shown if the light supports color)

### Rooms/Scenes output

```
  [1] Living Room
  [2] Bedroom
```

- `[N]` = ID, followed by the name

## Best practices

1. **List before acting**: Run `lights` first to see available lights and their IDs, then use the ID or name for `set` commands.
2. **Light matching**: The `set` command accepts exact IDs, or substring matches against IDs or names (case-insensitive). "bedroom" will match "Bedroom Strip".
3. **Use `--all` for bulk**: When turning all lights on/off or setting a global brightness, use `set --all` instead of targeting individual lights.
4. **Trust the cache — do NOT use `--refresh`**: Read commands use cache and that is the desired default. Only add `--refresh` when the user explicitly asks for a refresh or live data. Never add it "just to be safe" or "to make sure the data is current" — the cache is fine.
5. **Scene recall is flexible**: `recall` accepts scene IDs or any substring of the scene name. "rain" will find "It's Raining".
6. **Report back clearly**: After performing an action, summarize what was done to the user in natural language (e.g., "Turned off the Living Room Lamp" rather than echoing raw CLI output).

## Troubleshooting

- **"No key found"**: The bridge hasn't been paired. Tell the user to press the link button on the bridge, then run `uv run python huectrl.py --pair`.
- **"No bridges discovered"**: The bridge might be offline or on a different network. Try specifying `--ip <bridge_ip>`.
- **"Light not found"**: Run `lights` to see available light IDs and names, then retry.
- **"skipped (not supported)"**: Some lights don't support color. Try brightness or on/off only.
