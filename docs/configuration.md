# iTOL-MCP 配置与客户端注册

本文档说明安装方式、命令行参数、配置优先级、环境变量、API Key 配置、工作区约定，以及
MCP 客户端的注册与连通性验证。

## 目录

- [环境要求与安装](#环境要求与安装)
- [命令行入口](#命令行入口)
- [配置来源与优先级](#配置来源与优先级)
- [配置文件](#配置文件)
- [环境变量](#环境变量)
- [API Key 三通道](#api-key-三通道)
- [工作区目录](#工作区目录)
- [MCP 客户端注册](#mcp-客户端注册)
- [连通性验证](#连通性验证)

## 环境要求与安装

- Python ≥ 3.11（CI 覆盖 3.11 / 3.12 / 3.13）
- 运行依赖：`mcp==2.3.0`、`dendropy>=4.6,<6.0`、`pandas>=2.0,<4.0`、`PyYAML>=6.0,<7.0`、
  `httpx>=0.28,<1.0`、`pydantic>=2.12,<3.0`

```bash
# 在 Python 3.11+ 环境中安装
python -m pip install -e .

# 开发模式（含测试、lint、类型检查依赖：pytest / pytest-cov / respx / ruff / mypy）
python -m pip install -e ".[dev]"

# 可选：使用 micromamba / conda 复现环境
micromamba env create -f environment.yml
micromamba activate itol-mcp
```

安装完成后会提供两个等价的命令入口：`itol-mcp` 与 `python -m itol_mcp`。

## 命令行入口

`itol-mcp` 支持以下参数（`python -m itol_mcp` 相同）：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--transport {stdio,http}` | `stdio` | 传输方式：`stdio`（供桌面 MCP 客户端注册）或 `http`（streamable-http） |
| `--host ADDRESS` | `127.0.0.1` | HTTP 模式监听地址（仅回环地址，不暴露公网） |
| `--port PORT` | `8731` | HTTP 模式监听端口 |
| `--config PATH` | 当前目录 `itol_mcp.yaml`（如存在） | 指定 YAML 配置文件路径 |
| `--workspace DIR` | 见[配置来源与优先级](#配置来源与优先级) | 指定工作区目录 |
| `--set-api-key` | — | 交互式写入 iTOL API Key（输入不回显）后退出 |
| `--key-file PATH` | `~/.config/itol-mcp/.itolapi.key` | 配合 `--set-api-key` 指定密钥文件路径 |

示例：

```bash
itol-mcp                                   # stdio 启动
itol-mcp --workspace ~/itol_workspace      # 指定工作区
itol-mcp --config ./itol_mcp.yaml          # 指定配置文件
itol-mcp --set-api-key                     # 写入 API Key（默认密钥文件）
itol-mcp --set-api-key --key-file /path/to/.itolapi.key
itol-mcp --transport http --host 127.0.0.1 --port 8731
```

## 配置来源与优先级

### 服务器配置项

`load_config` 按以下顺序合并配置（后者覆盖前者）：

1. **内置默认值**（`ServerConfig`）；
2. **配置文件**：当前目录的 `itol_mcp.yaml`，或 `--config` 指定路径（字段见[配置文件](#配置文件)）；
3. **环境变量 `ITOL_MCP_LOG_LEVEL`**：仅覆盖 `log_level`；
4. **命令行参数**：如 `--workspace`。

### 工作区与密钥文件路径

工作区与密钥文件路径具有独立的解析顺序（环境变量优先）：

| 项目 | 解析顺序（高 → 低） |
|------|--------------------|
| 工作区根目录 | `ITOL_MCP_WORKSPACE` > `workspace_dir`（配置文件或 `--workspace`）> `<cwd>/.itol_mcp_workspace` |
| 密钥文件路径 | `ITOL_MCP_KEY_FILE` > `key_file`（配置文件，默认 `~/.config/itol-mcp/.itolapi.key`） |
| 导出目录 | `export_dir`（配置文件）> `<workspace>/exports` |
| 模板目录 | `template_dir`（配置文件）> `<workspace>/templates` |

> 提示：若同时设置了 `ITOL_MCP_WORKSPACE` 与 `--workspace`，以环境变量为准。

## 配置文件

将仓库中的 [`config.example.yaml`](../config.example.yaml) 复制为 `itol_mcp.yaml`（或 `--config`
指定的任意路径）后按需修改；未提供配置文件时全部使用默认值。未知键不会报错，会被忽略
（保存在 `ServerConfig.extra` 中）。

| 键 | 默认值 | 说明 |
|----|--------|------|
| `workspace_dir` | `null`（回落到 `<cwd>/.itol_mcp_workspace`） | 工作区根目录（启动时自动创建） |
| `key_file` | `null`（回落到 `~/.config/itol-mcp/.itolapi.key`） | API Key 密钥文件路径 |
| `export_dir` | `null`（回落到 `<workspace>/exports`） | 导出文件默认目录 |
| `template_dir` | `null`（回落到 `<workspace>/templates`） | 模板目录预留配置（当前模板工具固定写入 `<workspace>/templates/`，可通过各工具 `output` 参数指定路径） |
| `timeout` | `120.0` | 上传/导出 HTTP 超时（秒） |
| `max_retries` | `3` | 429/5xx 及网络错误的重试次数（指数退避） |
| `backoff_factor` | `1.0` | 指数退避因子 |
| `max_file_bytes` | `52428800` | 单文件读取上限（50 MB） |
| `max_upload_files` | `50` | 单次上传 ZIP 内文件数上限（含树文件） |
| `max_rows` | `200000` | 表格行数上限预留配置（当前版本未在解析时强制截断） |
| `strict_permissions` | `false` | 为 `true` 时，密钥文件权限含 group/other 位将拒绝读取 |
| `log_level` | `INFO` | 日志级别（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |

> 不要在配置文件中写入明文 API Key；密钥请使用三通道（见下文）。

## 环境变量

| 变量 | 说明 |
|------|------|
| `ITOL_API_KEY` | iTOL API Key（密钥通道 2） |
| `ITOL_MCP_WORKSPACE` | 工作区根目录（优先级高于配置文件与 `--workspace`） |
| `ITOL_MCP_LOG_LEVEL` | 日志级别（覆盖配置文件中的 `log_level`） |
| `ITOL_MCP_KEY_FILE` | 密钥文件路径（优先级高于配置文件中的 `key_file`） |

参考示例见 [`.example.env`](../.example.env)。

## API Key 三通道

解析优先级：**工具参数 `api_key` > 环境变量 `ITOL_API_KEY` > 密钥文件**。

1. **工具参数**：调用上传/删除等工具时显式传入 `api_key`（明文仅本次调用内存中持有）；
2. **环境变量**：`export ITOL_API_KEY="..."`；
3. **密钥文件**：默认 `~/.config/itol-mcp/.itolapi.key`（或 `ITOL_MCP_KEY_FILE` / 配置项 `key_file`
   指定），可通过工具 `itol_config_set_api_key` 或命令 `itol-mcp --set-api-key` 写入。

密钥格式要求：单行 UTF-8 文本，去除首尾空白后长度为 8–128 个字符；含换行、制表符或控制字符将拒绝。
写入时自动创建父目录并设置权限 `600`。

- **上传与删除**需要 iTOL 标准版订阅与有效 API Key；
- **导出与状态探测**不需要订阅，也无须配置 API Key；
- 使用 `itol_config_set_api_key` 写入时会使用服务器当前生效的密钥文件路径
  （`ITOL_MCP_KEY_FILE` > 配置项 `key_file` > 默认路径）；命令行 `itol-mcp --set-api-key` 默认写入
  `~/.config/itol-mcp/.itolapi.key`，可用 `--key-file` 覆盖。

## 工作区目录

启动时自动创建以下结构：

```
<workspace>/
├── data/        # 输入树、表格等数据
├── templates/   # 生成的 iTOL 注释模板（默认写入此目录）
├── exports/     # 导出文件（默认写入此目录）
└── logs/        # itol-mcp.log（10 MB × 3 轮转）
```

- 所有工具中的文件路径均**相对于工作区根目录**（或工作区内绝对路径）；
- 路径解析会展开 `~` 并解析符号链接，最终必须位于工作区内，越界将返回 `WorkspaceError`；
- 工作区内文件类别按扩展名推断：`tree` / `table` / `template` / `image` / `other`（目录为 `dir`）；
- 示例素材可通过 `itol_file_write` 写入，或直接复制到工作区目录。

## MCP 客户端注册

### 通用 stdio 配置

```json
{
  "mcpServers": {
    "itol-mcp": {
      "command": "<python 3.11 环境绝对路径>/bin/itol-mcp",
      "args": [],
      "cwd": "<工作目录，工作区默认创建在该目录下>"
    }
  }
}
```

### Claude Desktop（macOS）

配置文件：`~/Library/Application Support/Claude/claude_desktop_config.json`，写入上述 `mcpServers`
结构即可（Windows 位于 `%APPDATA%\Claude\claude_desktop_config.json`）。

### Claude Code（CLI）

```bash
claude mcp add itol-mcp --transport stdio \
  -- "<python 3.11 环境绝对路径>/bin/itol-mcp"
```

### Cursor

项目级文件 `<project>/.cursor/mcp.json`，结构同通用 stdio 配置。

### CatPaw

在 MCP 服务器管理界面新增「本地服务器」：命令填 `<python 环境>/bin/itol-mcp`，参数留空
（stdio），工作目录选择包含数据文件的工作区目录。

### streamable-http（远程/容器）

服务器侧（默认仅监听回环地址）：

```bash
<python 环境>/bin/itol-mcp --transport http --host 127.0.0.1 --port 8731
# 默认服务地址：http://127.0.0.1:8731/mcp
```

客户端注册：

```json
{
  "mcpServers": {
    "itol-mcp": {
      "url": "http://127.0.0.1:8731/mcp"
    }
  }
}
```

> 服务端不内置公网鉴权；如需远程访问，请通过反向代理提供 HTTPS 与鉴权，并在代理层配置速率限制。

## 连通性验证

1. 调用 `itol_server_info` → 确认返回版本、工作区路径与 `api_key_configured`；
2. 调用 `itol_health_check` → 查看 `checks`（依赖 / 工作区可写 / iTOL 端点可达 / API Key / 模板注册表）
   与 `healthy` 总判定；
3. 若 API Key 未配置：调用 `itol_config_set_api_key`，或终端执行 `itol-mcp --set-api-key`；
4. 试跑最小串联（示例数据见 `examples/data/`）：`itol_tree_info` →
   `itol_template_create_color_strip` → `itol_upload_and_export`。

更多排错信息见 [faq.md](faq.md)。