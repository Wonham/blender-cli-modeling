<div align="center">

# Blender CLI Modeling

**让智能体通过 Blender CLI 和 `bpy` 完成可复现、可验证的三维建模工作**

An Agent Skill for reproducible and verifiable Blender automation

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-4B5563?style=flat-square)](./SKILL.md)
[![Blender](https://img.shields.io/badge/Blender-5.2_LTS-E87D0D?style=flat-square&logo=blender&logoColor=white)](https://www.blender.org/)
[![Platform](https://img.shields.io/badge/Platform-macOS-000000?style=flat-square&logo=apple&logoColor=white)](./references/blender-5.2-macos.md)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](./LICENSE)

[中文](#中文说明) · [English](#english)

</div>

## 中文说明

`blender-cli-modeling` 是一套面向智能体的 Blender 命令行工作流。它通过 Blender 自带的 Python 环境运行 `bpy`，让智能体能够创建、修改、渲染和导出三维场景，并对结果进行独立复查。

使用时，你无需部署常驻服务或安装 Blender 插件。每项任务使用独立、可审阅的 Python 脚本，生成的 `.blend` 文件和渲染结果也会经过实际验证。

### 它能做什么

- 使用 `bpy` 创建或修改 Blender 场景
- 在后台模式下渲染图片、动画或导出模型
- 自动寻找常见 macOS Blender 安装位置
- 将 Python 异常正确传递为非零退出码
- 重新打开生成的 `.blend` 文件，检查对象、材质、灯光和相机
- 检查渲染文件是否存在、尺寸是否正确，并在需要时进行视觉复核

### 为什么使用这套工作流

Blender 自动化脚本即使正常退出，也可能留下错误的场景。这个 Skill 把验证放进标准流程：先检查输出文件，再用新的 Blender 进程重新打开场景，最后核对关键状态。这样得到的结果更容易复现，也更方便审阅。

## 快速开始

### Codex

```zsh
git clone https://github.com/Wonham/blender-cli-modeling.git \
  ~/.codex/skills/blender-cli-modeling
```

重启 Codex，然后在任务中调用 `$blender-cli-modeling`。

### 其他智能体环境

将仓库克隆到智能体使用的 Skills 目录，并把仓库根目录注册为一个 Agent Skill。该环境需要能够读取根目录下的 `SKILL.md`，并允许执行本地 shell 脚本。

不同智能体平台的安装入口可能不同。本仓库提供通用的 Skill 指令与脚本，当前经过完整验证的集成环境是 Codex、macOS Apple Silicon 和 Blender 5.2 LTS。

## 调用方式

智能体会为具体任务编写独立的 `bpy` 脚本，再通过统一的包装器交给 Blender 执行：

```zsh
SKILL_DIR="$HOME/.codex/skills/blender-cli-modeling"

"$SKILL_DIR/scripts/run_blender.sh" \
  --python /absolute/path/create_scene.py -- \
  /absolute/path/render.png \
  /absolute/path/scene.blend
```

如果 Blender 安装在非标准位置，可以显式指定可执行文件：

```zsh
export BLENDER_CLI_BIN="/absolute/path/to/Blender.app/Contents/MacOS/Blender"
```

## 标准工作流

1. 检查输入文件，明确输出路径，并保留原始 `.blend` 与素材文件。
2. 编写最小化的任务脚本，只实现本次建模或修改目标。
3. 通过 `scripts/run_blender.sh` 启动 Blender 自带的 Python 环境。
4. 将任何非零退出码或 Python 异常视为失败。
5. 检查输出文件，并在新的 Blender 进程中重新打开场景。
6. 核对关键对象和渲染设置；视觉结果重要时，还要查看最终图片。

## 默认安全参数

包装器会自动加入以下 Blender 参数：

```text
--background --factory-startup --disable-autoexec --python-exit-code 1
```

它们分别用于后台执行、隔离用户启动配置、禁止自动运行场景内脚本，以及让 Python 异常返回明确的失败状态。

## 环境要求

- 支持 `SKILL.md` 工作流的智能体环境
- macOS 与 `zsh`
- Blender

当前验证环境为 macOS Apple Silicon 与 Blender 5.2 LTS。其他 Blender 版本或操作系统需要重新检查可执行文件路径、渲染引擎标识和命令行参数。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   └── blender-5.2-macos.md
└── scripts/
    ├── run_blender.sh
    └── smoke_scene.py
```

- [`SKILL.md`](./SKILL.md) 定义工作流、验证要求和常见问题处理方式。
- [`run_blender.sh`](./scripts/run_blender.sh) 负责寻找 Blender 并使用安全参数启动它。
- [`smoke_scene.py`](./scripts/smoke_scene.py) 用于检查新安装或 Blender 版本变化，不作为真实项目模板。
- [`blender-5.2-macos.md`](./references/blender-5.2-macos.md) 记录当前已验证环境的细节。

## English

`blender-cli-modeling` is an Agent Skill for creating, editing, rendering, exporting, and verifying Blender scenes through the Blender CLI and `bpy`.

It uses small, task-specific Python scripts instead of a persistent add-on or service. The workflow treats verification as part of the job: generated files must exist, saved scenes should reopen in a fresh Blender process, and visual outputs should be inspected when appearance matters.

The repository follows the `SKILL.md` format and can be integrated with agent environments that support local skills and shell execution. Codex on macOS Apple Silicon with Blender 5.2 LTS is the currently verified setup.

## License

[MIT](./LICENSE)
