# SiliconDev Wiki

A desktop app for running, fine-tuning and chatting with LLMs on Apple Silicon, built on Apple's MLX. Everything runs on-device: no cloud, no API keys.

The [documentation site](https://fabriziosalmi.github.io/silicondev/) is thorough, with a guide, nine feature pages, eleven API pages and the development section. This wiki covers the three questions that come before any of it.

## Pages

- **[Which model fits your Mac](Model-Sizing)**: the catalogue read against real RAM, and what happens when you get it wrong
- **[What the agent can do to your machine](Agent-Safety)**: `run_bash`, `edit_file` and `spawn_worker` are real powers, and the approval gate is what stands between them and your filesystem
- **[What fine-tuning will and will not do](Fine-Tuning-Expectations)**: the honest version, before you build a dataset
- **[FAQ](FAQ)**

## Reference

[Getting started](https://fabriziosalmi.github.io/silicondev/guide/getting-started) · [Configuration](https://fabriziosalmi.github.io/silicondev/guide/configuration) · [Architecture](https://fabriziosalmi.github.io/silicondev/guide/architecture) · [Fine-tuning](https://fabriziosalmi.github.io/silicondev/features/fine-tuning) · [Agents](https://fabriziosalmi.github.io/silicondev/features/agents) · [Code workspace](https://fabriziosalmi.github.io/silicondev/features/code-workspace) · [MCP](https://fabriziosalmi.github.io/silicondev/features/mcp) · [API overview](https://fabriziosalmi.github.io/silicondev/api/overview)

## Before you start

**It is macOS on Apple Silicon only.** M1 or later, macOS 13 or newer. No Intel, no Linux, no Windows, and no CUDA: MLX is the engine, so an NVIDIA GPU is of no use here.

**It is pre-v1.0, and says so.** Terminal, Code Workspace and Notes are described by the project as in active development and liable to change between releases. That is a fair warning to take at face value rather than a formality.

**Local does not mean nothing leaves the machine.** Inference, training and your data are local. Downloading a model contacts Hugging Face, the web-search feature contacts a search engine, and an MCP server you add can do whatever it was written to do. See [FAQ](FAQ).
