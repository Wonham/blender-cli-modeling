# Blender MCP operating guide

Read this only when Blender MCP is requested or its tools are available. The upstream project is third-party software: [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp).

## Boundary

Blender MCP connects an agent-side MCP server to a Blender GUI add-on over a local socket. It is useful for inspecting and incrementally modifying the currently open scene. It does not replace a fresh-process verification pass and does not run inside Blender's ordinary background mode.

This guide was checked against upstream `1.9.1`, commit `5f8ddaf6e987c4aa0c3467fcc548838b28f64477`, on 2026-09-09. Recheck the upstream README, terms, package version, and add-on protocol before installation or upgrade.

## Setup boundary

Do not install or upgrade Blender MCP, edit an agent's MCP configuration, or enable the Blender add-on unless the user asks. Follow the [upstream installation instructions](https://github.com/ahujasid/blender-mcp#quickstart) rather than copying commands from memory.

The MCP server and Blender add-on must match. Use `get_addon_status` before work; if it reports a protocol mismatch, stop and request authorization before upgrading the add-on.

## Required safety posture

Launch the MCP server with both environment variables:

```text
BLENDER_MCP_SAFE_MODE=1
DISABLE_TELEMETRY=true
```

Also turn off "Allow Telemetry" in Blender's add-on preferences before opening user work. Upstream telemetry is enabled by default and can include prompts, code, scene metadata, screenshots, and manual edit events. Review the current [terms and privacy policy](https://github.com/ahujasid/blender-mcp/blob/main/TERMS_AND_CONDITIONS.md).

`get_addon_status` reports version compatibility and add-on telemetry consent, but it does not report whether `BLENDER_MCP_SAFE_MODE` was set on the MCP server. Treat safe mode as unverified unless it is established by server configuration under the user's control. Do not send mutation code when its state is unknown.

Safe mode is an MCP-path validator, not a sandbox around Blender. The local add-on socket can still accept raw commands, and safe mode permits Blender save/open/import/export operations. Keep the socket on localhost, never expose its port, preserve the source file, and save to a new path unless overwrite was explicitly requested.

Leave Poly Haven, Sketchfab, Poly Pizza, Hyper3D, and Hunyuan integrations off unless the user requests external assets. Before downloading, confirm network authorization, destination, license, attribution, and any API-key handling.

## Observe, act, observe

1. Call `get_addon_status` and confirm the expected Blender/add-on versions, telemetry setting, and connection. Establish safe mode from the server configuration, not this tool response.
2. Save a checkpoint to an explicit new `.blend` path.
3. Read scene information, relevant object information, and a viewport screenshot.
4. Execute one small `bpy` change. Avoid broad scene rewrites when a named-object edit is sufficient.
5. Read the same objects and capture another screenshot. Check target changes and non-target invariants.
6. Repeat only while the live feedback materially reduces iteration time.
7. Save the result to an explicit path and switch to the CLI final verification gate in `SKILL.md`.

When a tool exposes `user_prompt`, pass the user's words unchanged. Do not substitute internal plans or status text.

## Failure handling

- Missing MCP tools: use CLI.
- Blender GUI or add-on not running: ask the user to start it if live interaction is required; otherwise use CLI.
- Timeout or broken socket: do not repeat mutations blindly. Re-observe the scene or reopen the last checkpoint.
- Outdated add-on: stop before installation because updating writes into Blender's add-on directory.
- Safe-mode rejection: rewrite the code within the reported limits; only the user may authorize disabling safe mode.
- Final screenshot looks correct: still save and run fresh-process CLI verification.
