[English](README.md) | [简体中文](README.zh-CN.md)

# xxsx Minecraft 模组开发工具集 (`xxsx-mc-dev-toolkit`)

面向多版本 Minecraft 模组开发、美术资产校验、Blockbench 3D 模型审查与发布前静态门禁的公开可复用 CLI 工具集与 Agent Skills 仓库（协议：`AGPL-3.0-only`）。

## 工具与目录结构

- `tools/mcver.py` 与 `tools/mcver_target.py`：多版本工程审计、支持版本矩阵、JPMS 拆包检查、目标版本脚手架与游戏实例 `doctor` 自检。
- `skills/minecraft-modeling-item/scripts/audit_model.py` 与 `tools/render_block_models_preview.py`：3D 方块/物品模型结构审查、UV 比例拉伸检测、单贴图复用检测与等距正交预览渲染。
- `tools/validate_pixel_assets.py`：16×16 基础材料与 32×32 复杂法器像素图标门禁（尺寸、RGBA、二值透明、透明边角留白、色阶深度与 SHA-256 唯一性）。
- `tools/earth_release_gate.py`：发布前全量静态门禁（学识节点图标、3D 模型 UV 畸变、贴图复用、平涂色板、重名 `[LANG-DUP-NAME]`、冗余贴图等）。
- `tools/model_telemetry.py`：子 Agent 模型遥测账本、实测反馈评分与按任务类别的贝叶斯模型推荐器。
- `tools/bb_mcp_client.py`：无弹窗直连 Blockbench MCP 的 HTTP 客户端。
- `skills/` 与 `playbook/MC-DEV-PLAYBOOK.md`：本地化开发、发布、建模与生物工作流技能与通用开发手册。

## 便携路径约定

所有工具默认以当前工作目录作为工作区根，并支持通过 `--root <workspace>` 显式指定，不硬编码本机盘符或用户路径：

```bash
python tools/earth_release_gate.py --root <workspace>
python tools/validate_pixel_assets.py <mod>/textures/item/*.png --size 16
python skills/minecraft-modeling-item/scripts/selftest.py
```

## 治理与合规入口

- [NOTICE.md](./NOTICE.md) — 原创声明、公开规范来源与非官方关联说明
- [CONTRIBUTING.md](./CONTRIBUTING.md) — 贡献规范与双语文档同步约定
- [SECURITY.md](./SECURITY.md) — 安全政策与漏洞反馈方式
- [CHANGELOG.md](./CHANGELOG.md) — 版本变更记录
- [LICENSE](./LICENSE) — GNU AGPLv3
