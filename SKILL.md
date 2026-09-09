---
name: blender-cli-modeling
description: Use when creating, editing, rendering, exporting, or verifying Blender scenes through Blender CLI, bpy, or an available Blender MCP connection.
---

# Blender CLI Modeling

Use Blender MCP for low-latency work in an open scene and Blender CLI for deterministic batch work and final verification. MCP is optional; artifact checks remain authoritative.

## Choose the execution mode

| Situation | Mode |
|---|---|
| Open GUI scene, iterative adjustment, viewport feedback | Blender MCP |
| New or large build, headless/CI work, reproducible batch operation | Blender CLI |
| MCP unavailable, disconnected, unsafe, or not authorized | Blender CLI |
| Final artifact acceptance | Blender CLI in a fresh process |

Follow an explicit user choice unless the mode is unavailable or crosses a stated safety boundary.

## Shared workflow

1. Inspect inputs and references. Define target objects, non-target invariants, and absolute output paths.
2. Preserve source `.blend` and asset files unless replacement was requested.
3. Choose MCP or CLI and make the smallest reviewable change.
4. Save a new checkpoint before risky or multi-step changes.
5. Finish with the independent verification gate below.

## Blender MCP mode

Use MCP only when its tools are available and Blender's GUI add-on is connected. Do not install or upgrade the add-on, change agent configuration, enable external asset services, or store credentials without authorization.

Before any mutation, read [references/blender-mcp.md](references/blender-mcp.md). Require a known safe-mode configuration, disable telemetry, inspect add-on status, and save a checkpoint. If safe mode cannot be established, ask the user or use CLI.

Repeat this loop:

1. Observe scene/object information and a viewport screenshot.
2. Execute one small, self-contained `bpy` change.
3. Observe again and check target and non-target invariants.

Pass the user's words unchanged when a tool exposes `user_prompt`. On connection failure, preserve the scene and fall back to CLI when possible.

## Blender CLI mode

Use Blender's bundled Python through `scripts/run_blender.sh`; never run `bpy` with system Python. Write a task-local script and parse custom arguments only after `--`.

```zsh
SKILL_DIR="$HOME/.codex/skills/blender-cli-modeling"
"$SKILL_DIR/scripts/run_blender.sh" \
  --python /absolute/path/create_scene.py -- \
  /absolute/path/render.png /absolute/path/scene.blend
```

Treat any nonzero exit as failure. Load a `.blend` before overrides and place render actions last. Use `scripts/smoke_scene.py` only for installation or version diagnosis.

For verified Blender 5.2 behavior, engine identifiers, macOS paths, exit 139, and CLI troubleshooting, read [references/blender-5.2-macos.md](references/blender-5.2-macos.md).

## Final verification gate

Regardless of execution mode:

1. Require nonempty outputs at explicit paths.
2. Reopen the saved `.blend` in a fresh CLI process.
3. Assert important objects, transforms, materials, camera, engine, and requested non-target invariants.
4. Inspect render dimensions and visually review appearance-sensitive output.

An MCP screenshot is feedback, not final proof. A successful script or geometry assertion is also insufficient without the requested artifact and visual checks.
