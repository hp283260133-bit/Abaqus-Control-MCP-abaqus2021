# Abaqus Control MCP

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/downloads/)

[English](README.md) | 中文

> **像聊天一样控制 Abaqus。** 描述你要做的有限元分析——几何、材料、载荷——AI 直接在活跃的 Abaqus/CAE 里执行代码。不用写脚本，不用中转文件，不用开 `noGUI`。

**Abaqus Control MCP** 把 Claude、Cursor 等 MCP 兼容的 AI 工具接入运行中的 Abaqus/CAE。你跟 AI 对话，AI 操控 Abaqus，模型实时变化。

## 关于这个版本

本仓库是 **Abaqus 2021 版**，由 [Peng Huang](https://github.com/hp283260133-bit) 维护，基于上游项目 [Whfkl/Abaqus-Control-MCP](https://github.com/Whfkl/Abaqus-Control-MCP)（MIT
许可，感谢原作者）。这个版本针对很多高校实验室和课题组至今仍在使用的环境做了适配：**Abaqus 2021**（含其内置的 **Python 2.7 GUI 运行时**）与 **Windows** 工作站。相关兼容工作也已回馈上游，见
[Whfkl/Abaqus-Control-MCP#2](https://github.com/Whfkl/Abaqus-Control-MCP/pull/2)。如果你用的是较新的 Abaqus 版本、不需要 2021 支持，上游项目可能更适合你；如果你的许可证、实验室镜像或已验证流程锁定在 Abaqus
2021，这个版本就是为你准备的。

### 为什么选它？

- **实时 GUI 反馈** — 代码跑在你的活跃 Abaqus 窗口里，每建一个零件、每画一次网格都立即可见。

- **零中间文件** — 结果通过 TCP 桥接直接返回，不产生散落一地的 `.py` 和 `.odb`。

- **完整 API 访问** — `mdb`、`session` 和全部 Abaqus Python 模块全部可用，没有沙箱，没有限制。

- **本地隔离** — 桥接只监听 `127.0.0.1:48152`，所有数据不出你的工作站。

## 快速开始

### 1. 前置条件

- 已安装 Abaqus/CAE 且能正常启动图形界面
- MCP 服务器需要 Python 3.10+

### 2. 安装 MCP 服务器

```bash
# 推荐：uv（快速的 Python 包管理器）
uv tool install git+https://github.com/hp283260133-bit/Abaqus-Control-MCP-abaqus2021.git
```

```bash
# 或：pip
pip install git+https://github.com/hp283260133-bit/Abaqus-Control-MCP-abaqus2021.git
```

### 3. 安装 Abaqus 插件

```bash
abaqus-control-setup
```

这条命令会把 GUI 插件（`abaqus_mcp_bridge/gui_plugin.py`）复制到 `~/abaqus_plugins/`，并向 Claude Code 注册 MCP 服务器。可通过 `ABAQUS_MCP_PLUGIN_DIR` 环境变量覆盖目标目录，或加 `--scope skip` 跳过注册。

安装后重启 Abaqus/CAE，再按第 4 步激活插件。

### 4. 启动 Abaqus 插件服务器

1. 在 Abaqus/CAE 中，打开 **Plug-ins → Abaqus-Control-MCP → Start MCP Bridge**。
2. 查看连接状态（默认端口是 `48152`）。

### 5. 配置 MCP 客户端

以 **Claude Desktop** 为例，把下面内容添加到 `claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "abaqus-control": {
      "command": "abaqus-mcp",
      "args": []
    }
  }
}
```

> [!TIP]
> 带截图的分步安装指南和各客户端（Claude Desktop、Cursor、VS Code、Codex）说明，见 [快速开始](#快速开始)。

## 用法

直接说出你的需求，AI 会替你写 Abaqus Python 脚本并执行。

| 你说 | 会发生什么 |
| --- | --- |
| “创建一个 100×50×10mm 的钢板” | AI 生成并运行创建零件的脚本 |
| “在右侧面施加 1000N” | AI 定位该面并施加载荷 |
| “用 5mm 单元划分网格” | AI 布置种子并划分网格 |
| “运行分析并告诉我应力” | AI 提交作业并汇报结果 |

> [!NOTE]
> 如果 Abaqus 正忙（比如正在跑一个耗时作业），MCP 服务器会等待。耗时操作可能需要一点时间——AI 完成后会告诉你。

## 功能

MCP 服务器向 AI 客户端提供以下工具：

### 会话

| 工具 | 说明 |
| --- | --- |
| `start_server` | 启动 Abaqus 插件 HTTP 服务器 |
| `stop_server` | 停止服务器 |
| `check_server` | 检查服务器是否在运行 |
| `list_models` | 列出当前会话中的模型 |
| `list_parts` | 列出模型中的零件 |
| `list_jobs` | 列出分析作业 |

### 执行

| 工具 | 说明 |
| --- | --- |
| `execute_code` | 执行 Abaqus Python 代码 |
| `execute_script` | 执行脚本文件 |
| `execute_multiline` | 执行多行代码 |

### 文件

| 工具 | 说明 |
| --- | --- |
| `read_file` | 从磁盘读取文件 |
| `list_files` | 列出目录中的文件 |
| `create_file` | 创建新文件 |
| `save_screenshot` | 截取 Abaqus 视图 |

> [!TIP]
> 完整工具参考和工作流示例见 [用法](#用法)。

## 架构

```
Claude / Cursor / VS Code / Codex
    ↓ MCP (stdio)
Abaqus Control MCP 服务器
    ↓ HTTP (localhost:48152)
Abaqus/CAE 插件 (Python 2.7)
    ↓
Abaqus 内核
```

## 故障排查

**连不上？**

1. 确认 Abaqus/CAE 里的插件服务器已启动。
2. 检查端口（`48152`）是否被防火墙拦截。
3. 确认你用的 Abaqus 版本正确。

**脚本不执行？**

- 查看 Abaqus 消息区里的报错。
- 确认脚本使用的是 Abaqus Python API（不是标准 Python 3）。

## 文档

都在这份 README 里：

- [快速开始](#快速开始) — Claude Desktop、Cursor、VS Code、Codex 的安装配置
- [用法](#用法) — 工具参考和示例工作流
- [故障排查](#故障排查) — 常见问题和解决方法
- [架构](#架构) — 服务器与插件如何通信
- [English README](README.md) — 英文版 README

## 许可证

MIT — 见 [LICENSE](LICENSE)。
