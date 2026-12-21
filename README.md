# iTOL-MCP

> ⚠️ **非官方项目**：本项目为社区独立实现，与 iTOL / EMBL 官方无任何关联，亦非官方发布的 MCP 服务。
> iTOL 商标与平台归其版权所有方所有；使用 iTOL 服务请遵守其[服务条款](https://itol.embl.de/help.cgi#terms)。

iTOL-MCP 将 [iTOL](https://itol.embl.de/)（Interactive Tree Of Life）的系统发育树可视化能力封装为标准
[MCP](https://modelcontextprotocol.io/)（Model Context Protocol）服务器。AI 助手可通过 **33 个工具、3 个帮助资源与 2 个引导提示**，完成
「树检查 → 分类学/单系群分析 → iTOL 注释模板生成 → 批量上传 → 导出成果」的全流程自动化。

- 版本：0.1.0 · Python ≥ 3.11 · 许可证：MIT
- 运行依赖：`mcp==2.3.0`、`dendropy`、`pandas`、`PyYAML`、`httpx`、`pydantic`
- 文档：[中文 README](README.md) · [English README](README_EN.md) · [文档索引](docs/README.md)

## 目录

- [功能总览](#功能总览)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [典型工作流](#典型工作流)
- [示例数据与脚本](#示例数据与脚本)
- [文档导航](#文档导航)
- [开发与测试](#开发与测试)
- [安全要点](#安全要点)
- [许可证与引用](#许可证与引用)

## 功能总览

| 分组 | 工具序号 | 能力 |
|------|----------|------|
| A 工作区与文件 | 1–3 | 工作区目录列举、文本文件预览读取、原子写入（工作区白名单、1 MB 预览上限、敏感路径拒绝） |
| B 树分析 | 4–5 | Newick / Nexus 树解析与统计；树、分类表、FASTA 序列的逐项校验矩阵（PASS / WARN / ERROR / CRITICAL） |
| C 分类学 | 6–8 | GTDB / 嵌入式 / NCBI / auto / mixed 分类学提取与表格规范化、单系性检测、单系群条件美化 |
| D 模板生成 | 9–24 | 32 种 iTOL 注释模板类型注册表、统一生成入口、12 个快捷入口、批量打包与规范校验 |
| E iTOL API | 25–30 | ZIP 批量上传、8 种格式导出、一步上传导出、删除树/项目、树就绪状态探测 |
| F 系统 | 31–33 | 服务器信息、健康检查、API Key 配置 |

- **资源（3 个）**：`itol://help/template-types`、`itol://help/batch-api`、`itol://help/palettes`
- **提示（2 个）**：`itol-visualize-workflow`（可视化全流程引导）、`itol-publication-style`（出版物级美化建议）

## 环境要求

- Python ≥ 3.11（CI 覆盖 3.11 / 3.12 / 3.13）
- **上传与删除**功能需要 iTOL 标准版订阅及 API Key；**导出**不需要订阅，也无须配置 API Key
- 待处理的数据文件须放在 MCP 工作区内（默认 `<cwd>/.itol_mcp_workspace/`），或通过内联文本参数传入

## 安装

```bash
# 在 Python 3.11+ 环境中安装（推荐可编辑模式）
python -m pip install -e .

# 需要运行测试 / lint / 类型检查时安装开发依赖
python -m pip install -e ".[dev]"

# 可选：使用 micromamba / conda 复现环境
micromamba env create -f environment.yml && micromamba activate itol-mcp
```

## 快速开始

```bash
# 1) 交互式写入 iTOL API Key（不回显；仅上传/删除需要）
itol-mcp --set-api-key

# 2) 验证安装与命令入口
itol-mcp --help
python -m itol_mcp --help    # 等价入口
```

在 MCP 客户端（如 Claude Desktop）中注册 stdio 服务器：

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

Claude Code、Cursor、CatPaw 及 `streamable-http` 传输的注册方式见
[docs/configuration.md](docs/configuration.md#mcp-客户端注册)。

注册完成后可先调用 `itol_server_info` 与 `itol_health_check` 验证运行状态；若使用上传功能，
请确认 `api_key_configured: true` 且健康检查全部通过。

## 典型工作流

> 用户：帮我看看 `tree.nwk`，按门（Phylum）着个色带，再上传并导出 300 dpi 的 PDF。

LLM 调用序列（以下路径均相对于工作区根目录，例如 `.itol_mcp_workspace/data/tree.nwk`）：

1. `itol_tree_info(tree_file="data/tree.nwk")`
2. `itol_taxonomy_extract(tree_file="data/tree.nwk", format="auto", output="data/tax.csv")`
3. `itol_template_create_color_strip(tree_file="data/tree.nwk", taxonomy_file="data/tax.csv", column="Phylum", output="templates/strip.txt")`
4. `itol_upload_and_export(tree_file="data/tree.nwk", template_files=["templates/strip.txt"], format="pdf", dpi=300, wait=10)`
5. 汇总结果：`tree_id`、iTOL 访问链接与本地 PDF 路径。

所有工具统一返回 `{success, message, data, warnings, files}`；失败时 `success=false`，`message` 为中文可读原因。

## 示例数据与脚本

仓库自带合成数据（`examples/data/`）与两个**完全离线**的端到端示例脚本（不调用 iTOL 网络 API）：

| 脚本 | 演示内容 | 输出目录 |
|------|----------|----------|
| `examples/01_quick_figure.py` | 32 tips 树统计、Genus 级单系性检查（mono / para / poly）、单系群条件美化、分类学驱动的 `color_strip` 与 `binary` 模板、模板规范校验 | `examples/output/01_quick_figure/` |
| `examples/02_publication_style.py` | 130 tips 出版级注释模板组合：多列热图、单值柱状图、渐变条、门水平色带、分支着色与宏类群 LBCA 美化、模板规范校验 | `examples/output/02_publication_style/` |

```bash
python examples/01_quick_figure.py
python examples/02_publication_style.py
```

- `examples/data/`：`synthetic_32tips.nwk`、`synthetic_32tips_taxonomy.csv`、`synthetic_130tips.nwk`、
  `synthetic_130tips_taxonomy.csv`、`synthetic_130tips_traits.csv`
- `examples/scripts/generate_synthetic_data.py`：重新生成上述合成数据
- `examples/output/` 为运行产物目录，已在 `.gitignore` 中排除

## 文档导航

| 文档 | 内容 |
|------|------|
| [docs/README.md](docs/README.md) | 文档索引与阅读路线 |
| [docs/configuration.md](docs/configuration.md) | 安装、CLI 参数、配置优先级、环境变量、API Key、MCP 客户端注册与连通性验证 |
| [docs/tools.md](docs/tools.md) | 33 个工具、3 个资源、2 个提示的完整参考与端到端示例 |
| [docs/templates.md](docs/templates.md) | 32 种模板类型、必需列、参数白名单、配色方案与模板文件结构 |
| [docs/security.md](docs/security.md) | API Key、路径、网络、输入校验与日志隐私等安全措施 |
| [docs/faq.md](docs/faq.md) | 常见问题与故障排查 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献流程、开发环境、测试与文档规范 |
| [SECURITY.md](SECURITY.md) | 漏洞私下报告流程与支持版本 |
| [CHANGELOG.md](CHANGELOG.md) | 版本变更记录 |
| [CITATION.cff](CITATION.cff) | 引用信息 |

## 开发与测试

```bash
python -m pip install -e ".[dev]"
python -m pytest -q                                # 全部测试
python -m coverage run -m pytest -q                # 带覆盖率
python -m coverage report --fail-under=85          # 覆盖率门槛 85%
python -m ruff check src tests examples           # lint 与 import 排序
python -m mypy src/itol_mcp                       # 类型检查
```

CI 在 Python 3.11 / 3.12 / 3.13 上运行 ruff、mypy 与 pytest（覆盖率 ≥ 85%）。贡献指南详见
[CONTRIBUTING.md](CONTRIBUTING.md)。

## 安全要点

- **API Key 三通道**：工具参数 `api_key` > 环境变量 `ITOL_API_KEY` > 密钥文件（默认 `~/.config/itol-mcp/.itolapi.key`，写入时权限 600）；密钥不落日志、不随非 iTOL 域名发送；
- **工作区白名单**：所有路径解析后必须位于工作区内（含符号链接 realpath 校验），拒绝写入隐藏文件与敏感路径，文本写入采用原子替换；
- **网络与响应**：仅通过 HTTPS 访问 `itol.embl.de`，统一超时与 429/5xx 指数退避重试，导出响应做 HTML 错误页与最小体积校验；
- 完整说明见 [docs/security.md](docs/security.md)；发现安全漏洞请按 [SECURITY.md](SECURITY.md) 私下报告。

## 许可证与引用

- 许可证：[MIT](LICENSE)；第三方版权与借鉴说明见 [NOTICE](NOTICE)
- 引用：如本软件对你的研究有帮助，请参考 [CITATION.cff](CITATION.cff)