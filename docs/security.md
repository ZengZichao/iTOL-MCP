# iTOL-MCP 安全策略与防护措施

本文档说明 iTOL-MCP 在 API Key、文件路径、网络通信、输入校验与日志隐私方面的实现措施，
以及部署建议和密钥泄漏应急流程。漏洞报告流程见 [SECURITY.md](../SECURITY.md)。

## 目录

- [API Key 安全](#api-key-安全)
- [路径与文件安全](#路径与文件安全)
- [网络通信安全](#网络通信安全)
- [输入校验与资源限制](#输入校验与资源限制)
- [日志与隐私](#日志与隐私)
- [部署建议](#部署建议)
- [密钥泄漏与漏洞应急](#密钥泄漏与漏洞应急)

## API Key 安全

| 措施 | 实现 |
|------|------|
| 解析优先级 | 工具参数 `api_key` > 环境变量 `ITOL_API_KEY` > 密钥文件 |
| 默认存储位置 | `~/.config/itol-mcp/.itolapi.key`（可用 `ITOL_MCP_KEY_FILE` 或配置项 `key_file` 修改），拒绝写入工作区 |
| 文件权限 | 写入时自动 `chmod 600`；`strict_permissions=true` 时读取检测到 group/other 权限位直接拒绝，否则仅提示 |
| 内容规范 | 单行 UTF-8，去首尾空白后长度 8–128 个字符；含换行、制表符或控制字符拒绝 |
| 生命周期 | `itol_config_set_api_key` 仅在本次调用内存中持有明文；写入后内容不回显 |
| 传输范围 | 密钥仅随上传/删除请求以 POST 表单发往 `https://itol.embl.de`，不随其他域名发送 |
| 日志与返回 | 工具返回值、异常消息不包含密钥；日志层配置 `RedactingFilter`，对常见 `api_key=...` 等形态替换为 `***REDACTED***` |

> 密钥认证失败或怀疑泄露时，请立即在 iTOL 账户页轮换（见[密钥泄漏与漏洞应急](#密钥泄漏与漏洞应急)）。

## 路径与文件安全

- **工作区白名单**：`Workspace.resolve()` 展开 `~`、以工作区根目录解析相对路径，并通过
  `Path.resolve()` 解析符号链接后校验 `is_relative_to(workspace_root)`，越界（含 symlink 逃逸）
  抛出 `WorkspaceError`；
- **写入限制**：`itol_file_write` 与模板/导出写入拒绝隐藏文件（`.` 开头）、`.itolapi.key`、
  `.git`、`.hg`、`.svn`、`__pycache__` 等工作区外路径与敏感文件名；
- **输出路径消毒**：`Workspace.path_for()` 拒绝绝对路径、`~` 开头、控制字符、空/`.`/`..` 路径组件、
  隐藏组件与敏感文件名；外部值（如 `tree_id`）经 `safe_filename_part()` 消毒后才拼入导出文件名；
- **原子写**：文本写入采用同目录临时文件（`mkstemp`，权限 600）+ `os.replace()` 替换，避免半写入；
- **临时文件**：内联树/模板写入系统临时目录（`mkstemp` 默认权限 600），调用结束于 `finally` 中清理；
  ZIP 打包在内存 `BytesIO` 中完成；状态探测导出使用临时目录并自动删除；
- **上传 ZIP 自生成**：服务端只打包自身构造的树与模板文件，不接收或解压外部 ZIP，无 ZIP 解压攻击面。

## 网络通信安全

- **仅 HTTPS 与官方域名**：上传/导出/删除端点均硬编码为 `https://itol.embl.de/...`；请求响应后
  再次校验最终 URL 协议为 `https://` 且主机属于 `itol.embl.de`；
- **超时**：上传/导出等 HTTP 请求默认超时 `timeout=120.0` 秒；健康检查 HEAD 探测超时 5 秒；
  `wait` 等待参数限制在 0–120 秒；
- **重试策略**：对 `429/500/502/503/504` 与 `httpx.HTTPError` 按 `backoff_factor * 2^(n-1)`
  指数退避重试，默认最多重试 3 次（`max_retries=3`）。**重试 POST 上传前记录 WARNING**：
  iTOL 批量接口无幂等键，重试可能重复建树，请核对项目列表；
- **导出响应校验**：拒绝空响应、`text/html` 错误页、短文本错误提示，并按格式校验最小体积
  （pdf 500 B / png 200 B / svg 100 B / tiff 200 B / eps 200 B / newick 50 B / nexus 100 B /
  phyloxml 100 B），避免将错误页当作成果物保存；
- **调用频率**：工具描述提示两次调用间至少间隔数秒；`itol_query_status` 每次调用消耗一次导出配额，
  请谨慎高频探测。

## 输入校验与资源限制

| 输入/场景 | 防护措施 |
|-----------|----------|
| 树文本（`itol_validate_inputs`） | 检测控制字符与双向 Unicode、括号平衡、多根、负分支长度、解析失败、空/重复末端名 |
| 分类表 | 校验 ID 列是否存在、空 ID、重复 ID；表格解析自动嗅探 Tab/逗号分隔符 |
| FASTA 序列 | 校验 FASTA 结构、字母表（DNA/RNA/protein/auto）、长度一致性与非法字符 |
| 模板参数 | `parameters` 键名按类型白名单校验（未知键忽略并 warning）；行内字段数校验；颜色值校验（`#RGB`/`#RRGGBB`/`#RRGGBBAA`/命名色白名单） |
| 文件读取 | `itol_file_read` 预览上限 1 MB；其余文本读取受 `max_file_bytes`（默认 50 MB）限制；非 UTF-8 文本拒绝 |
| 表格行数 | 所有表格解析受 `max_rows`（默认 200,000 行）限制，超限抛出 `WorkspaceError` |
| 上传数量 | 单次上传 ZIP 内文件总数（含树文件）≤ `max_upload_files`（默认 50） |
| 数值范围 | 导出 `dpi` 限制在 10–2400；`display_mode` 仅允许 1/2/3；`format` 仅允许 8 种格式 |

> 说明：内联文本参数未配置独立字节上限，请按实际输入规模控制。

## 日志与隐私

- 日志写入 `<workspace>/logs/itol-mcp.log`，滚动文件处理器 `RotatingFileHandler`（单文件 10 MB，保留 3 个备份）；
- 格式：ISO8601 时间戳、级别、模块名与消息；同时输出到控制台；
- 日志内容包括服务器装配摘要、iTOL 客户端初始化（仅记录密钥来源，不记录明文）、工具失败原因、
  内部异常堆栈、POST 重试警告；**不记录树/模板正文与 API Key 明文**；
- 日志过滤器对 `api_key=...`、`"api_key": "..."`、`key=...` 等常见形态进行脱敏替换；
- 不采集任何遥测数据，不做外联遥测上报。

## 部署建议

- 以最小权限用户运行；在共享机器或 HPC 上使用时，将 `workspace_dir` 限定为私有目录，密钥文件权限保持 600；
- `streamable-http` 模式默认绑定 `127.0.0.1`（仅本机回环），服务端不内置公网鉴权；如需远程访问，
  请通过反向代理提供服务，并在代理层配置 HTTPS、身份认证与速率限制；
- 定期检查 iTOL 账户项目列表，确认无异常上传；
- 将工作区 `.itol_mcp_workspace/`、密钥文件、`.env` 排除在版本控制之外（仓库 `.gitignore` 已包含相关规则）。

## 密钥泄漏与漏洞应急

### API Key 泄漏

1. 立即在 iTOL 账户页（<https://itol.embl.de/userInfo.cgi>）轮换 API Key，使旧密钥失效；
2. 使用 `itol_config_set_api_key` 或 `itol-mcp --set-api-key` 写入新密钥；
3. 检查 iTOL 项目内是否出现非预期上传或修改；
4. 日志中密钥已脱敏，无需清理日志；如曾粘贴到对话或日志系统中，请同步删除相关内容。

### 漏洞报告

请勿就安全问题公开开 issue，请按 [SECURITY.md](../SECURITY.md) 通过 GitHub 私有漏洞报告或邮件私下联系维护者。