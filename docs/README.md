# iTOL-MCP 文档索引

本目录收录 iTOL-MCP 的公开用户文档，面向使用者、集成方与贡献者。所有文档均以当前 `main`
分支实现为准；示例中的路径默认相对于 MCP 工作区根目录（默认 `<cwd>/.itol_mcp_workspace/`）。

## 阅读路线

| 需求 | 推荐文档 |
|------|----------|
| 第一次安装、配置 API Key、接入 MCP 客户端 | [configuration.md](configuration.md) |
| 查询工具参数、返回值、资源与提示 | [tools.md](tools.md) |
| 了解 32 种注释模板类型的必需列与参数 | [templates.md](templates.md) |
| 了解密钥、路径、网络与日志安全措施 | [security.md](security.md) |
| 排查报错与常见问题 | [faq.md](faq.md) |
| 参与开发、测试或贡献文档 | [../CONTRIBUTING.md](../CONTRIBUTING.md) |
| 私下报告安全漏洞 | [../SECURITY.md](../SECURITY.md) |
| 查看版本变更记录 | [../CHANGELOG.md](../CHANGELOG.md) |

## 文档清单

| 文档 | 说明 |
|------|------|
| [configuration.md](configuration.md) | 安装、CLI 参数、配置来源与优先级、环境变量、API Key 三通道、工作区、MCP 客户端注册与连通性验证 |
| [tools.md](tools.md) | 33 个工具（A–F 六组）、3 个帮助资源、2 个引导提示的完整参考与端到端示例 |
| [templates.md](templates.md) | 32 种 iTOL 注释模板类型总表、必需列、参数白名单、配色方案与模板文件结构 |
| [security.md](security.md) | API Key、路径与文件、网络、输入校验、日志隐私、部署建议与密钥泄漏应急 |
| [faq.md](faq.md) | 上传/导出报错、订阅与 API Key、限流、工作区、树格式、模板校验等常见问题 |

## 相关文档

- 根目录 [README.md](../README.md)（中文）与 [README_EN.md](../README_EN.md)（English）：项目概览与快速开始
- [CHANGELOG.md](../CHANGELOG.md)：版本变更记录
- [CITATION.cff](../CITATION.cff)：引用信息

## 文档约定

- 工具参数表中的「默认」列为代码中的默认值；`?` 表示可选参数；
- 标记为「互斥」的参数组只能提供其一，否则工具返回 `success=false`；
- 工具统一返回 `{success, message, data, warnings, files}`；
- 文档只收录面向用户的公开内容；内部开发方案、审阅记录、修复报告、论文手稿等材料不进入本仓库。