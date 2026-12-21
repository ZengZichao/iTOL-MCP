# iTOL-MCP 工具参考

iTOL-MCP 注册 **33 个工具**（`itol_*`）、**3 个帮助资源**与 **2 个引导提示**，按功能分为 A–F 六组。

## 目录

- [通用约定](#通用约定)
- [组 A：工作区与文件（工具 1–3）](#组-a工作区与文件工具-13)
- [组 B：树分析（工具 4–5）](#组-b树分析工具-45)
- [组 C：分类学（工具 6–8）](#组-c分类学工具-68)
- [组 D：模板生成（工具 9–24）](#组-d模板生成工具-924)
- [组 E：iTOL API（工具 25–30）](#组-eitol-api工具-2530)
- [组 F：系统（工具 31–33）](#组-f系统工具-3133)
- [资源与提示](#资源与提示)
- [对话式端到端示例](#对话式端到端示例)

## 通用约定

- 所有工具返回统一结构：

  ```json
  {"success": true, "message": "...", "data": {}, "warnings": [], "files": []}
  ```

  失败时 `success=false`，`message` 为中文可读原因；受控异常（参数错误、工作区越界、解析失败、
  API 错误等）与未受控异常都会转为该结构化结果，不返回裸异常。
- 参数表中的「必填」列：`是` / `否` / `互斥`（互斥参数组只能提供一个，否则返回 `UsageError`）。
- 「默认」列为代码中的实际默认值；`str?` 等带 `?` 的类型表示可选。
- 文件路径参数均相对于**工作区根目录**（默认 `<cwd>/.itol_mcp_workspace/`），或使用工作区内绝对路径。
- 内联文本与文件参数成对互斥：`tree`/`tree_file`、`taxonomy`/`taxonomy_file`、`table`/`table_file`、
  `template`/`template_file`、`sequence`/`sequence_file`。

---

## 组 A：工作区与文件（工具 1–3）

### 1. `itol_workspace_list`

列出工作区目录内容（单层，不递归）。返回条目 `kind` 可为 `dir/tree/table/template/image/other`。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `subdir` | str? | 否 | `""`（工作区根） | 工作区内相对子目录，如 `data`、`templates`、`exports` |

返回 `data`：`{files: [{name, path, size, kind}], count, workspace_dir, subdir}`（`path` 为绝对路径）。

### 2. `itol_file_read`

读取工作区内文本文件并返回预览（上限 **1 MB**，超过将报错并提示改用工作区直连或拆分处理）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `path` | str | 是 | — | 工作区内相对路径，如 `data/tree.nwk` |
| `head_lines` | int? | 否 | `200` | 预览行数上限（`1–5000`） |

返回 `data`：`{path（绝对路径）, total_lines, content, truncated}`。

### 3. `itol_file_write`

将 UTF-8 文本写入工作区文件（自动创建父目录、临时文件原子替换、文件权限 600）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `path` | str | 是 | — | 工作区内相对路径，如 `data/tree.nwk` |
| `content` | str | 是 | — | 文本内容（UTF-8） |
| `force` | bool? | 否 | `false` | 为 `false` 时目标已存在将报错；为 `true` 时覆盖 |

安全约束：拒绝写入隐藏文件（`.` 开头）、`.itolapi.key`、`.git` 等敏感文件名及工作区外路径。
返回 `data`：`{path, bytes, written}`，并在 `files` 中附带文本预览。

---

## 组 B：树分析（工具 4–5）

### 4. `itol_tree_info`

解析 Newick / Nexus 树并返回统计信息。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` | str? | 互斥① | — | 树文本 |
| `tree_file` | str? | 互斥① | — | 工作区内树文件路径 |

返回 `data`：`format`（`newick`/`nexus`）、`n_tips`、`n_internal`、`n_nodes`、
`has_branch_lengths`、`has_support_values`、`rooted`、`max_depth`、`total_branch_length`、
`tip_preview`（最多 30 个末端名）、`internal_labels_preview`（最多 30 个）、`warnings`。
缺少分支长度、重复末端名、未命名末端会写入 `warnings`；解析失败会给出疑似行号。

### 5. `itol_validate_inputs`

批量为树、分类表、FASTA 序列生成逐项校验矩阵（`PASS` / `WARN` / `ERROR` / `CRITICAL`）。
至少提供 `tree/tree_file`、`taxonomy/taxonomy_file`、`sequence/sequence_file` 三类输入之一。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 树文件 |
| `taxonomy` / `taxonomy_file` | str? | 互斥② | — | 分类表文本 / 文件 |
| `sequence` / `sequence_file` | str? | 互斥③ | — | FASTA 序列文本 / 文件 |
| `alphabet` | str? | 否 | `auto` | 序列字母表：`dna` / `rna` / `protein` / `auto` |
| `id_column` | str? | 否 | `id` | 分类表 ID 列名 |

校验要点：

- **树**：空内容、控制字符/双向 Unicode、括号平衡、多根、负分支长度、解析失败（`CRITICAL`）；
  空末端名、重复末端名（`ERROR`）；
- **分类表**：缺少 ID 列（`CRITICAL`，若存在 `id/name/taxon/tip` 候选列则降为 `WARN`）、空 ID（`ERROR`）、重复 ID（`WARN`）；
- **序列**：非 FASTA、未知字母表（`CRITICAL`）；长度不一致、非字母表字符（`WARN`）。

返回 `data`：`{checks: {tree|taxonomy|sequence: [{level, message}]}, all_passed, alphabet_detected}`；
`all_passed=true` 表示所有检查项均为 `PASS` 或 `WARN`。

---

## 组 C：分类学（工具 6–8）

### 6. `itol_taxonomy_extract`

从树末端名称提取分类学信息，或对已有分类表做结构规范化。两种来源互斥。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 树文件（名称提取模式） |
| `taxonomy` / `taxonomy_file` | str? | 互斥② | — | 分类表文本 / 文件（表格规范化模式） |
| `format` | str? | 否 | `auto` | 名称格式：`gtdb` / `embedded` / `ncbi` / `auto` / `mixed` |
| `taxonomy_levels` | str? | 否 | — | 自定义级别前缀映射 JSON，如 `{"d":"Domain","p":"Phylum"}` |
| `output` | str? | 否 | — | 输出 CSV 路径（工作区内；已存在时覆盖并给出 warning） |

名称提取结果列：`name, d, p, c, o, f, g, s, source_format`；表格规范化模式保留原表列。
返回 `data`：`{n_rows, columns, source_format_detected, preview（前 5 行）, output_file}`。

### 7. `itol_taxonomy_monophyly`

基于树 + 分类表检查指定等级/类群的单系性，状态分为 `mono`（单系）/ `para`（并系）/
`poly`（复系）/ `absent`（树中无成员）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 树文件（必填其一） |
| `taxonomy` / `taxonomy_file` | str? | 互斥② | — | 分类表文本 / 文件（必填其一） |
| `rank` | str | 是 | — | 等级：`Domain` / `Phylum` / `Class` / `Order` / `Family` / `Genus` |
| `taxa` | str? | 否 | — | 逗号分隔的类群名；缺省检查该等级全部类群（排序后最多 200 个） |
| `output` | str? | 否 | — | 结果 CSV 路径（工作区内；存在则覆盖并 warning） |

支持特殊宏类群标识符 `LUCA` / `LACA` / `LBCA` / `ROOT`（通过 `taxa` 指定）。
返回 `data`：`{n_checked, results, summary, output_file}`，其中每条 `results` 含
`group, rank, status, lca_node, member_count, n_tips_in_clade, member_ids（最多 50 个）, missing_ids`；
`summary` 为 `{mono, para, poly, absent}` 计数。CSV 列为
`group, rank, status, lca_node, member_count, n_tips_in_clade, missing_ids`。

### 8. `itol_taxonomy_check_and_style`

单系群判定 → 条件美化：仅当目标类群为单系时生成对应风格的 iTOL 注释模板。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 树文件（必填其一） |
| `taxonomy` / `taxonomy_file` | str? | 互斥② | — | 分类表；缺省时自动从树末端名称按 `auto` 格式提取 |
| `taxon` | str | 是 | — | 目标类群名（支持 `LUCA` / `LACA` / `LBCA` / `ROOT`） |
| `rank` | str? | 否 | `""` | 等级：`Domain` / `Phylum` / `Class` / `Order` / `Family` / `Genus` |
| `action` | str? | 否 | `color_branch` | 美化动作：`color_branch`（分支着色）/ `highlight`（标签高亮）/ `color_strip`（色带）/ `collapse`（折叠） |
| `color` | str? | 否 | `#FF0000` | 颜色（`#RRGGBB` / `#RRGGBBAA` / `#RGB` / 命名色） |
| `strict` | bool? | 否 | `false` | 为 `true` 时非单系类群直接报错；为 `false` 时跳过并说明原因 |
| `output` | str? | 否 | — | 模板输出路径（工作区内；仅生成模板时写入） |

返回 `data`：`{status, action_applied, group_info, skipped_reason, template, template_header,
n_template_rows, color, action, output_file}`。类群为 `absent` 时返回错误。

---

## 组 D：模板生成（工具 9–24）

模板类型、必需列与参数白名单详见 [templates.md](templates.md)。

### 9. `itol_template_types`

查询模板类型注册表（32 种）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `template_type` | str? | 否 | — | 指定类型名或别名时仅返回该类型详情；缺省返回全部 |

返回 `data`：`{types: [{type_name, header, required_columns, aliases, is_dataset, key_parameters}], total}`。
这是资源 `itol://help/template-types` 的机器可读版本。

### 10. `itol_template_create`

统一模板生成入口，32 种模板类型均可用。数据来源三选一（互斥）：`data_rows`、`table_file`、
或「`tree/tree_file` + `taxonomy/taxonomy_file` + `column`」分类学驱动。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `template_type` | str | 是 | — | 模板类型名或别名（见 [templates.md](templates.md)） |
| `data_rows` | list? | 数据源① | — | 内联数据行（对象数组，如 `[{"id": "A", "value": "x"}]`） |
| `table_file` | str? | 数据源② | — | 工作区表格文件（CSV/TSV，自动嗅探分隔符，首行表头） |
| `tree` / `tree_file` | str? | 数据源③ | — | 分类学驱动时的树（用于末端 ID 列表） |
| `taxonomy` / `taxonomy_file` | str? | 数据源③ | — | 分类学驱动时的分类表 |
| `column` | str? | 数据源③ | — | 分类学驱动使用的列名 |
| `label` | str? | 否 | 类型名 | 数据集标签（`DATASET_LABEL`） |
| `color` | str? | 否 | `#ff0000` | 数据集主色（`COLOR`） |
| `separator` | str? | 否 | `TAB` | 分隔符：`TAB` / `SPACE` / `COMMA` |
| `palette` | str? | 否 | `tol_bright` | 自动配色方案：`tol_bright` / `tol_vibrant` / `wong` / `okabeito` / `ibm` |
| `colors` | str? | 否 | — | 显式颜色映射 JSON（`color_strip` / `symbols` 的数据行模式生效） |
| `parameters` | dict? | 否 | `{}` | 类型专属参数（按白名单校验，未知键忽略并 warning） |
| `output` | str? | 否 | `templates/<type>_<n>.txt` | 输出路径（工作区内，自动编号） |
| `force` | bool? | 否 | `false` | 覆盖已存在输出文件 |
| `id_column` | str? | 否 | `id` | 分类表 ID 列名（分类学驱动模式） |

返回 `data`：`{template_type, header, n_rows, label, output}`，`files` 含 `text_preview`（前 40 行）。

### 11–22. 快捷入口（参数预绑定形态）

以下 12 个快捷工具均返回与 `itol_template_create` 相同的结构。

#### 11. `itol_template_create_color_strip`

生成 `DATASET_COLORSTRIP` 色带模板。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree_file` / `tree` | str? | 分类驱动时 | — | 树 |
| `taxonomy_file` / `taxonomy` | str? | 分类驱动时 | — | 分类表 |
| `column` | str? | 分类驱动时 | — | 分类列名 |
| `data_rows` | list? | 数据行时 | — | 行格式 `[{id, value}]`（或含 `color`） |
| `label` | str? | 否 | `color_strip` | 数据集标签 |
| `colors` | str? | 否 | — | 类别 → 颜色 JSON 映射（如 `{"A":"#aa0000"}`） |
| `palette` | str? | 否 | `tol_bright` | 自动配色方案 |
| `strip_width` | int? | 否 | `50` | 色带宽度像素（`STRIP_WIDTH`） |
| `parameters` / `output` / `force` / `id_column` | — | 否 | — | 同统一入口（`id_column` 默认 `id`，`force` 默认 `false`） |

#### 12. `itol_template_create_heatmap`

生成 `DATASET_HEATMAP` 多列数值热图。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与数值列 |
| `columns` | str | 是 | `""` | 逗号分隔的数值列名 |
| `gradient` | str? | 否 | — | 逗号分隔 2–5 个色值定义渐变（写入 `GRADIENT`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口（`force` 默认 `false`） |

#### 13. `itol_template_create_simple_bar`

生成 `DATASET_SIMPLEBAR` 单值柱状图。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与数值列 |
| `column` | str | 是 | `""` | 数值列名 |
| `bar_color` | str? | 否 | `#3c5484` | 柱色（数据集 `COLOR`） |
| `bar_width` | int? | 否 | `50` | 柱宽像素（`BAR_WIDTH`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 14. `itol_template_create_multi_bar`

生成 `DATASET_MULTIBAR` 多值柱状图。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与各数值列 |
| `columns` | str | 是 | `""` | 逗号分隔的多列数值 |
| `field_labels` | str? | 否 | — | 字段标签（逗号分隔 → `FIELD_LABELS`） |
| `colors` | str? | 否 | — | 颜色 JSON 数组或列名 → 颜色对象（写入 `COLORS`） |
| `width` | int? | 否 | `1000` | 总宽（`WIDTH`） |
| `alignment` | str? | 否 | `center` | 对齐：`center` / `left` / `right`（`ALIGN_FIELDS`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 15. `itol_template_create_binary`

生成 `DATASET_BINARY` 二元存在/缺失矩阵。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与各列 |
| `columns` | str | 是 | `""` | 逗号分隔的 0/1 列 |
| `colors` | str? | 否 | — | 两色 JSON 数组（如 `["#ffffff","#000000"]` → `COLORS`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 16. `itol_template_create_gradient`

生成 `DATASET_GRADIENT` 数值连续渐变色带。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与数值列 |
| `column` | str | 是 | `""` | 数值列名 |
| `color_min` / `color_max` | str? | 否 | `#ff0000` / `#0000ff` | 渐变两端色 |
| `use_mid_color` | bool? | 否 | `false` | 是否启用中间色（`USE_MID_COLOR=1`） |
| `color_mid` | str? | 否 | `#ffff00` | 中间色（`COLOR_MID`） |
| `strip_width` | int? | 否 | `25` | 色带宽度像素（`STRIP_WIDTH`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

> 数值归一化规则：0–1 范围内的值原样使用；绝对值大于 1 的值按 `/100` 缩放并截断到 0–1。

#### 17. `itol_template_create_symbols`

生成 `DATASET_SYMBOL` 符号标记模板。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与 `column` |
| `column` | str | 是 | `""` | 类别或数值列 |
| `symbol_type` | str? | 否 | `circle` | 形状：`square` / `circle` / `triangle` / `star` / `right-triangle` / `left-triangle` |
| `colors` | str? | 否 | — | 类别 → 颜色 JSON 映射（`{"A":"#aa0000"}`） |
| `size` | int? | 否 | `30` | 符号尺寸（`SIZE`） |
| `position` | int? | 否 | `0` | 位置参数（`POSITION`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 18. `itol_template_create_pie_chart`

生成 `DATASET_PIECHART` 比例饼图。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与比例列 |
| `columns` | str | 是 | `""` | 逗号分隔的比例列 |
| `colors` | str? | 否 | — | 分片颜色 JSON 数组（`COLORS`） |
| `pie_size` | int? | 否 | `50` | 饼直径像素（`SIZE`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 19. `itol_template_create_connections`

生成 `DATASET_CONNECTION` 连接线模板。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `connections` | list | 是 | — | 连接行：`[{source1, source2, color?, width?, line_type?}]`；兼容 `id1`/`id2` 键名 |
| `parameters` | dict? | 否 | — | 可传 `CURVE`、`CURVATURE`、`CONNECTION_TYPE`、`LINE_WIDTH` 等 |
| `output` / `force` | — | 否 | — | 同统一入口 |

`line_type` 可选 `solid` / `straight`（写入数值 1 / 2）。

#### 20. `itol_template_create_domains`

生成 `DATASET_DOMAINS` 蛋白质/功能域架构模板。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` | list | 是 | — | 行：`[{id, type, start|from, end|to, color?}]`（同 id 多行表示多域） |
| `domain_colors` | str? | 否 | — | 域类型 → 颜色 JSON 映射 |
| `parameters` | dict? | 否 | — | 可传 `STROKE_WIDTH`、`MARGIN`、`USE_MID_LINE` 等 |
| `output` / `force` | — | 否 | — | 同统一入口 |

#### 21. `itol_template_create_boxplot`

生成 `DATASET_BOXPLOT` 箱线图模板（输入为预计算的五数概括）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `data_rows` / `table_file` | — | 数据源 | — | 行含 `id` 与五数列 |
| `min` / `q1` / `median` / `q3` / `max` | str | 是 | `""` | 五数概括对应的列名 |
| `extremes` | str? | 否 | — | 极端值列名（逗号分隔，作为额外列输出） |
| `color` | str? | 否 | `#00ff00` | 箱体颜色（数据集 `COLOR`） |
| `width` | int? | 否 | `1500` | 总宽（`WIDTH`） |
| `parameters` / `output` / `force` | — | 否 | — | 同统一入口 |

#### 22. `itol_template_create_tree_ops`

生成树结构操作模板（四合一）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `kind` | str | 是 | `""` | `collapse` / `prune` / `spacing` / `treestyle` |
| `data_rows` | list | 是 | — | 行格式见下 |
| `tree_file` / `tree` | str? | 否 | — | 可选；提供时校验数据行 ID 与树是否匹配（不匹配仅 warning） |
| `output` / `force` | — | 否 | — | 同统一入口 |

`data_rows` 行格式：`collapse` 为 `[{id, collapse?}]`；`prune` 为 `[{id}]`；`spacing` 为
`[{id, space?}]`；`treestyle` 为 `[{id, style?, type?, width?, color?}]`。

### 23. `itol_template_bundle`

一次生成多个模板并写入 `templates/<bundle_name>/`（文件名 `NN_<type>.txt`，存在则覆盖）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `specs` | list | 是 | — | 模板规格数组，每项为 `itol_template_create` 参数子集（必含 `template_type`） |
| `bundle_name` | str? | 否 | `bundle` | 打包目录名（`templates/<bundle_name>/`） |
| `tree_file` / `tree` | str? | 否 | — | 共享树（供分类学驱动规格复用） |
| `taxonomy_file` / `taxonomy` | str? | 否 | — | 共享分类表 |

单条规格可用字段：`template_type`、`label`、`separator`、`color`、`parameters`、`data_rows`、
`table_file`、`column`、`palette`、`id_column`；规格内数据源优先于共享树/分类表。
返回 `data`：`{n_templates, files}`，`files` 为生成模板的绝对路径列表。

### 24. `itol_template_validate`

校验模板文本或文件是否符合 iTOL 注释文件规范；可选提供树以检查 ID 匹配度。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `template` | str? | 互斥① | — | 模板文本 |
| `template_file` | str? | 互斥① | — | 模板文件路径（工作区内） |
| `tree` / `tree_file` | str? | 互斥② | — | 可选树，用于校验数据行 ID 与树末端匹配度 |

校验项：首行合法头部、`SEPARATOR`、`COLOR`/`DATASET_COLOR` 色值、`DATA` 标记（`DATASET_` 类型必需）、
数据行列数一致性、ID 匹配度。
返回 `data`：`{valid, header, n_data_rows, checks: [{level, message}], matched_ids, unmatched_ids_preview}`；
`valid=true` 表示不存在 `CRITICAL` 项。

---

## 组 E：iTOL API（工具 25–30）

> 上传与删除需要 **iTOL 标准版订阅 + API Key**；导出与状态探测不需要订阅，也无须配置 API Key。
> 所有请求仅通过 HTTPS 发往 `itol.embl.de`。批量接口无幂等键，两次调用间请至少间隔数秒。

### 25. `itol_upload`

将树与模板打包为 ZIP 上传至 iTOL（`batch_uploader`），返回 `tree_id` 与访问链接。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 工作区树文件（必填其一） |
| `templates` | list[str]? | 否 | — | 内联模板文本列表 |
| `template_files` | list[str]? | 否 | — | 工作区模板文件路径列表（可与 `templates` 同时提供） |
| `tree_name` | str? | 否 | 树文件名 | 树显示名 |
| `tree_description` | str? | 否 | — | 树描述 |
| `project_name` | str? | 否 | `tree_name` 或树文件名或 `itol-mcp-upload` | 项目名（iTOL 账户内唯一） |
| `datasets_visible` | str? | 否 | — | 导出阶段参数，上传时忽略并给出 warning |
| `force` | bool? | 否 | `false` | 覆盖同名树（上传时传 `force=1`） |
| `api_key` | str? | 否 | — | 显式 API Key（优先级最高） |

ZIP 规则：树文件在 ZIP 内统一规范为 `.tree` / `.nwk` / `.nexus` / `.jplace` 结尾；
模板按文件名排序后写入（决定 iTOL 数据集应用顺序）；ZIP 内文件总数（含树）≤ `max_upload_files`（默认 50）。
返回 `data`：`{tree_id, webpage, project_name}`，`warnings` 含 iTOL 响应中的非错误提示行。

### 26. `itol_export`

按 `tree_id` 从 iTOL 导出成果物（`batch_downloader`），支持 8 种格式。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree_id` | str | 是 | `""` | iTOL 数字树 ID（为空时报错） |
| `format` | str? | 否 | `pdf` | `pdf` / `svg` / `png` / `tiff` / `eps` / `newick` / `nexus` / `phyloxml` |
| `datasets_visible` | str? | 否 | — | 逗号分隔的数据集索引（0 起），如 `0,2,5` |
| `dpi` | int? | 否 | — | 位图分辨率（`10–2400`） |
| `width` / `height` | int? | 否 | — | 输出画布尺寸 |
| `display_mode` | int? | 否 | — | `1` 矩形 / `2` 环形 / `3` 无根 |
| `extra_params` | dict? | 否 | — | 额外批量导出参数（见资源 `itol://help/batch-api`） |
| `output` | str? | 否 | `exports/<tree_id>.<ext>` | 导出文件保存路径（工作区内） |
| `wait` | int? | 否 | `0` | 导出前等待秒数（限制在 `0–120`） |
| `api_key` | str? | 否 | — | 保留参数（导出不需要 API Key） |

导出响应会校验：空内容、`text/html` 错误页、短文本错误、按格式最小体积
（pdf 500B / png 200B / svg 100B / tiff 200B / eps 200B / newick 50B / nexus 100B / phyloxml 100B）。
返回 `data`：`{tree_id, format, file, bytes}`，`files` 含导出文件条目。

### 27. `itol_upload_and_export`

一步完成「上传 → 等待渲染 → 导出」，参数为 `itol_upload` 与 `itol_export` 的并集。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree` / `tree_file` | str? | 互斥① | — | 树文本 / 工作区树文件（必填其一） |
| `templates` / `template_files` | list[str]? | 否 | — | 模板文本列表 / 模板文件路径列表 |
| `format` | str? | 否 | `pdf` | 导出格式（同 `itol_export`） |
| `wait` | int? | 否 | `10` | 导出前等待秒数（限制在 `0–120`） |
| `output` | str? | 否 | `exports/<tree_id>.<ext>` | 导出路径（工作区内） |
| `datasets_visible` | str? | 否 | — | 数据集显隐（逗号分隔索引） |
| `dpi` / `width` / `height` | int? | 否 | — | 导出尺寸与位图分辨率（`dpi` 10–2400） |
| `display_mode` | int? | 否 | — | `1` 矩形 / `2` 环形 / `3` 无根 |
| `extra_params` | dict? | 否 | — | 额外导出参数 |
| `project_name` / `tree_name` / `tree_description` | str? | 否 | — | 上传元信息 |
| `force` | bool? | 否 | `false` | 覆盖同名树（上传时传 `force=1`） |
| `api_key` | str? | 否 | — | 显式 API Key（上传必需：参数 > 环境变量 > 密钥文件） |

返回 `data`：`{tree_id, webpage, file, bytes}`，`files` 含导出文件条目。

### 28. `itol_delete_tree`

删除单棵树（不可恢复！需要标准版订阅 + API Key）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree_id` | str | 是 | `""` | iTOL 树 ID |
| `api_key` | str? | 否 | — | 显式 API Key |

返回 `data`：`{tree_id, deleted, server_message}`。

### 29. `itol_delete_project`

删除整个 iTOL 项目及其下全部树（不可恢复！需要标准版订阅 + API Key）。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `project_name` | str | 是 | `""` | 项目名（大小写敏感） |
| `api_key` | str? | 否 | — | 显式 API Key |

返回 `data`：`{project_name, deleted, server_message}`。

### 30. `itol_query_status`

以一次 SVG 导出探测树是否已就绪。**每次调用消耗一次导出配额。**

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `tree_id` | str | 是 | `""` | iTOL 树 ID |
| `api_key` | str? | 否 | — | 保留参数（探测不需要 API Key） |

返回 `data`：`{tree_id, status（ready/unknown）, detail}`。

---

## 组 F：系统（工具 31–33）

### 31. `itol_server_info`

返回服务器版本、Python/SDK 版本、传输方式、工作区路径、API Key 是否已配置（仅布尔值）、
可用导出格式与模板类型数量。无参数。

返回 `data`：`{version, python_version, sdk_version, transport, workspace_dir,
api_key_configured, export_formats, template_types_count}`。

### 32. `itol_health_check`

自检以下 5 项并返回 `{checks: [{name, status, detail}], healthy}`（`status` 为 `OK`/`WARN`/`ERROR`，
`healthy=true` 当且仅当全部为 `OK`）：

1. `dependencies`：`mcp`、`dendropy`、`pandas`、`httpx`、`yaml`、`pydantic` 可导入；
2. `workspace_writable`：工作区可写探测；
3. `itol_reachable`：`https://itol.embl.de/help.cgi` HEAD 探测（超时 5s）；
4. `api_key`：API Key 配置状态与密钥文件权限提示；
5. `template_registry`：模板注册表类型数 ≥ 32。

### 33. `itol_config_set_api_key`

将 API Key 写入本机密钥文件（权限 600，内容不回显），用于首次配置或轮换。

| 参数 | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `api_key` | str | 是 | `""` | iTOL API Key（仅本次调用内存中持有） |
| `key_file` | str? | 否 | 当前生效密钥文件 | 密钥文件路径（默认 `~/.config/itol-mcp/.itolapi.key` 或环境变量/配置指定路径） |

返回 `data`：`{key_file, written, hint}`。

---

## 资源与提示

### 资源（3 个，MIME `text/markdown`）

| URI | 名称 | 内容 |
|-----|------|------|
| `itol://help/template-types` | iTOL 模板类型速查 | 32 种模板类型表（类型名、别名、头部、必需列、是否数据集）与参数白名单；机器可读版请调用 `itol_template_types` |
| `itol://help/batch-api` | iTOL 批量接口速查 | `batch_uploader` / `batch_downloader` / `batch_delete` 参数、常见错误中文映射、导出参数与调用约束 |
| `itol://help/palettes` | 配色方案速查 | 5 套色盲友好调色板色值表与使用建议 |

### 提示（2 个）

| 名称 | 标题 | 用途 |
|------|------|------|
| `itol-visualize-workflow` | iTOL 可视化工作流 | 引导完成「核对树 → 分类学/单系群分析 → 生成模板 → 上传 → 导出」端到端流程（含常见错误规避） |
| `itol-publication-style` | 出版物级可视化建议 | 模板组合、色盲友好配色、尺寸/字体/分辨率与文件命名建议、提交前自检清单 |

---

## 对话式端到端示例

> 用户：帮我看看 `tree.nwk`，然后按门着个色带，再上传导出 300 dpi 的 PDF。

调用序列（假定文件位于工作区）：

1. `itol_file_write(path="data/tree.nwk", content="...")`（若树内容在对话中）或
   `itol_tree_info(tree_file="data/tree.nwk")` 先核对树结构；
2. `itol_taxonomy_extract(tree_file="data/tree.nwk", format="auto", output="data/tax.csv")`；
3. `itol_template_create_color_strip(tree_file="data/tree.nwk", taxonomy_file="data/tax.csv", column="Phylum", output="templates/strip.txt")`；
4. `itol_upload_and_export(tree_file="data/tree.nwk", template_files=["templates/strip.txt"], format="pdf", dpi=300, wait=10)`；
5. 向用户汇总：`tree_id`、iTOL 访问链接（`https://itol.embl.de/tree/<tree_id>`）与本地导出文件路径。