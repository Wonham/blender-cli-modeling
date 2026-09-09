# Blender CLI Modeling

A Codex skill for creating, editing, rendering, exporting, and verifying Blender scenes through the Blender CLI and `bpy`.

## Installation

Clone the repository into your Codex skills directory:

```zsh
git clone https://github.com/Wonham/blender-cli-modeling.git ~/.codex/skills/blender-cli-modeling
```

Restart Codex, then invoke the skill as `$blender-cli-modeling`.

## Requirements

- Codex
- Blender (verified with Blender 5.2 LTS on macOS Apple Silicon)
- `zsh`

The wrapper searches common macOS Blender locations and also supports an explicit `BLENDER_CLI_BIN` environment variable.

## Contents

- `SKILL.md`: workflow and operating rules
- `scripts/run_blender.sh`: safe Blender CLI wrapper
- `scripts/smoke_scene.py`: installation smoke test
- `references/blender-5.2-macos.md`: verified Blender 5.2 notes
- `agents/openai.yaml`: Codex UI metadata

## License

MIT
