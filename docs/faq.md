# iTOL-MCP 常见问题（FAQ）

## 目录

- [如何确认安装与注册成功？](#如何确认安装与注册成功)
- [上传失败如何排查？](#上传失败如何排查)
- [导出失败如何排查？](#导出失败如何排查)
- [上传、删除和导出需要订阅与 API Key 吗？](#上传删除和导出需要订阅与-api-key-吗)
- [被限流或返回 5xx 怎么办？](#被限流或返回-5xx-怎么办)
- [导出 PDF 为空白或文件过小？](#导出-pdf-为空白或文件过小)
- [如何轮换 API Key？API Key 会泄露吗？](#如何轮换-api-keyapi-key-会泄露吗)
- [工作区找不到我的文件？](#工作区找不到我的文件)
- [树文件支持哪些格式？](#树文件支持哪些格式)
- [模板生成报「缺少数据行」或「缺少必需列」？](#模板生成报缺少数据行或缺少必需列)
- [文件读取提示过大？](#文件读取提示过大)
- [模板校验未通过怎么办？](#模板校验未通过怎么办)
- [streamable-http 能暴露公网吗？](#streamable-http-能暴露公网吗)
- [可以离线运行示例吗？](#可以离线运行示例吗)
- [更多帮助](#更多帮助)

## 如何确认安装与注册成功？

1. 终端执行 `itol-mcp --help`（或 `python -m itol_mcp --help`）确认命令存在；
2. 在 MCP 客户端中调用 `itol_server_info`，检查返回的 `version`、`workspace_dir` 与
   `api_key_configured`；
3. 调用 `itol_health_check`，检查 5 项 `checks`（依赖、工作区可写、iTOL 端点可达、API Key、
   模板注册表）；`healthy: true` 表示全部为 `OK`。

## 上传失败如何排查？

上传工具返回 `success=false` 时，`message` 已对服务端响应做中文映射，可按关键词排查：

| 报错关键词 | 含义与处理 |
|-----------|-----------|
| `未找到 iTOL API Key` | 未配置密钥：使用 `itol_config_set_api_key`、环境变量 `ITOL_API_KEY` 或工具参数 `api_key` |
| `标准版订阅` / `SUBSCRIPTION` | 批量上传需要有效的 iTOL 标准版订阅，检查账户订阅状态 |
| `API Key 无效` / `UNAUTHORIZED` / `INVALID API KEY` / `APIKEY` | API Key 错误或已轮换，重新写入最新 Key |
| `上传文件格式不合法` / `EXTENSION` / `FORMAT` / `FILE` | 检查树文件扩展名与模板格式；ZIP 内树文件须为 `.tree` / `.tree.txt` / `.jplace` 等合法树文件名 |
| `指定的对象不存在` / `NOT FOUND` | `tree_id` 或项目名有误 |
| `上传文件过大` / `SIZE` / `LARGE` | 精简树规模或模板数据集后重试 |
| `服务器繁忙或超时` / `BUSY` / `TIMEOUT` | 稍后重试，并保持调用间隔数秒 |
| `单次上传文件数超过上限（50）` | ZIP 内树 + 模板文件总数超过 `max_upload_files`（默认 50），分批上传 |
| `iTOL 服务器返回空响应` | 检查模板格式或稍后重试；若持续失败确认订阅状态 |
| `响应中未找到 SUCCESS 标记` | 响应中没有 `SUCCESS: <tree_id>`，检查模板格式与 `projectName` 后重试 |

> 提示：ZIP 内模板按文件名排序决定数据集应用顺序；树文件会在 ZIP 内统一规范为
> `.tree` / `.nwk` / `.nexus` / `.jplace` 结尾。

## 导出失败如何排查？

| 报错/现象 | 含义与处理 |
|-----------|-----------|
| `不支持的导出格式` | 可选：`pdf` / `svg` / `png` / `tiff` / `eps` / `newick` / `nexus` / `phyloxml` |
| `iTOL 导出返回空内容` | 树可能尚未渲染完成，设置 `wait`（如 `wait=10`）或稍后重试 |
| `iTOL 返回错误页` | iTOL 返回了 HTML 错误页，检查 `tree_id` 是否正确 |
| `导出内容过小` | 内容小于该格式最小体积阈值（如 PDF < 500 B），可能为错误页或树未就绪 |
| `dpi 需在 10–2400 之间` / `display_mode 可选` | 检查导出参数范围（`display_mode`：1 矩形/2 环形/3 无根） |

导出不需要订阅，也不需要 API Key；如持续失败，可用 `itol_query_status` 探测树就绪状态
（注意每次探测消耗一次导出配额）。

## 上传、删除和导出需要订阅与 API Key 吗？

- **上传**：需要 iTOL 标准版订阅 + 有效 API Key；
- **删除树/项目**：需要 iTOL 标准版订阅 + 有效 API Key，且操作不可恢复；
- **导出与状态探测**：不需要订阅，也不需要 API Key。

## 被限流或返回 5xx 怎么办？

- 客户端会自动重试（`429/500/502/503/504` 与网络错误，默认最多重试 3 次、指数退避）；
- **重试 POST 上传前会记录 WARNING**：iTOL 无幂等键，重试可能导致重复建树，请核对项目列表；
- 工具描述内置「两次调用间隔数秒」提示；导出可用 `wait` 参数主动等待（上限 120 秒）；
- 若持续失败：降低调用频率，避免并发批量请求，并减少高频 `itol_query_status` 探测。

## 导出 PDF 为空白或文件过小？

- 树可能尚未渲染完成：增大 `wait`（如 `wait=10` 或 `wait=30`）后重试；
- 导出响应已做「最小体积」校验（PDF 500 B、PNG 200 B、SVG 100 B 等），过小会直接报错而非落盘；
- 确认 `tree_id` 正确，必要时用 `itol_query_status` 探测（会消耗一次导出配额）。

## 如何轮换 API Key？API Key 会泄露吗？

轮换步骤：

1. 登录 iTOL 账户页（<https://itol.embl.de/userInfo.cgi>）生成新 Key；
2. 调用 `itol_config_set_api_key` 写入新 Key，或终端执行 `itol-mcp --set-api-key`；
3. 旧 Key 在 iTOL 侧失效；如曾写入环境变量或配置文件，请同步更新。

安全性说明：

- 工具返回值与异常消息不包含密钥明文；日志过滤器会将常见密钥形态替换为 `***REDACTED***`；
- 密钥仅随请求发往 `https://itol.embl.de`；
- 密钥文件默认权限为 600；`strict_permissions=true` 时权限过宽将拒绝读取；
- 请勿在对话中复述密钥；怀疑泄露时请立即轮换，步骤见 [security.md](security.md#密钥泄漏与漏洞应急)。

## 工作区找不到我的文件？

- 所有文件工具只访问工作区白名单内的路径（默认 `<cwd>/.itol_mcp_workspace/`，可由
  `ITOL_MCP_WORKSPACE`、`workspace_dir` 或 `--workspace` 指定）；
- 调用 `itol_workspace_list` 可查看工作区当前目录与文件列表（单层，可指定 `subdir`）；
- 请将数据放入 `<workspace>/data/` 等子目录，或使用 `itol_file_write` 写入，或直接通过
  `tree` / `taxonomy` / `table` 等内联文本参数传入；
- 若提示「路径越界」，说明目标路径不在工作区内（或通过符号链接指向工作区外）。

## 树文件支持哪些格式？

- 解析支持 **Newick** 与 **Nexus**（如 `.nwk` / `.newick` / `.tre` / `.tree` / `.nxs` / `.nexus` / `.nex`）；
- 上传时 ZIP 内树文件名会自动归一化：若不以 `.tree` / `.nwk` / `.nexus` / `.jplace` 结尾则追加 `.tree`，
  `.tree.txt` / `.nwk.txt` / `.nexus.txt` 会去掉 `.txt` 后缀；
- 建议先在 `itol_validate_inputs` 中校验括号平衡、多根、负分支长度与重复末端名。

## 模板生成报「缺少数据行」或「缺少必需列」？

- 「缺少数据行」：模板类型需要至少一行数据，请检查 `data_rows` / `table_file` / 分类表是否为空；
- 「缺少必需列」：数据行键名与类型要求不符，可用 `itol_template_types` 查询该类型的
  `required_columns`（完整表见 [templates.md](templates.md#类型总表)）；
- 使用快捷入口时注意必填参数：如 heatmap 需要 `columns`、simple_bar/gradient/symbols 需要 `column`、
  binary/multi_bar/pie_chart 需要 `columns`、boxplot 需要 `min/q1/median/q3/max`、connections 需要 `connections`、tree_ops 需要 `kind` 与 `data_rows`。

## 文件读取提示过大？

- `itol_file_read` 仅用于预览，上限 1 MB（`head_lines` 默认 200，最大 5000）；超过时请改用工作区直连或拆分处理；
- 其他工具读取工作区文件受 `max_file_bytes`（默认 50 MB）限制；
- 表格文件过大可通过精简列/行后重试，或在外部预处理后写入工作区。

## 模板校验未通过怎么办？

- 查看 `itol_template_validate` 返回的 `checks` 中 `CRITICAL` 项：常见原因包括首行头部非法、
  非法分隔符、非法色值、数据集类型缺少 `DATA` 行、数据行列数不一致；
- `WARN` 项（如未声明 `SEPARATOR`、ID 与树不匹配）不会使 `valid=false`，但建议修正；
- 生成模板后建议带 `tree_file` 再校验一次，确认数据行 ID 与树末端 100% 匹配。

## streamable-http 能暴露公网吗？

- 默认绑定 `127.0.0.1:8731`（仅本机）；服务端不内置公网鉴权；
- 如需远程访问，请自行接入反向代理（HTTPS + 身份认证）并配置速率限制。

## 可以离线运行示例吗？

可以。`examples/01_quick_figure.py` 与 `examples/02_publication_style.py` 完全离线运行（不调用 iTOL 网络 API），
使用 `examples/data/` 的合成数据，在 `examples/output/` 生成模板与校验结果：

```bash
python examples/01_quick_figure.py
python examples/02_publication_style.py
```

## 更多帮助

- 工具完整参考：[tools.md](tools.md)
- 模板类型参考：[templates.md](templates.md)
- 配置与客户端注册：[configuration.md](configuration.md)
- 安全策略：[security.md](security.md)
- 文档索引：[README.md](README.md)
- 问题反馈：<https://github.com/ZengZichao/iTOL-MCP/issues>（安全漏洞请勿公开提问，按 [SECURITY.md](../SECURITY.md) 私下报告）