# iTOL 注释模板类型参考（32 种）

iTOL-MCP 的模板类型注册表覆盖 **32 种** iTOL 注释模板类型（含别名），与 iTOL 注释文件规范一致。
可在运行时通过工具 `itol_template_types` 或资源 `itol://help/template-types` 查询实时注册表。

## 目录

- [类型总表](#类型总表)
- [参数白名单](#参数白名单)
- [配色方案](#配色方案)
- [模板文件结构](#模板文件结构)
- [通过工具生成模板](#通过工具生成模板)
- [模板校验规则](#模板校验规则)

## 类型总表

| # | type_name（别名） | 头部 | 必需列 | 模板类别 | 说明 |
|---|------------------|------|--------|----------|------|
| 1 | `color_strip`（`colorstrip`） | `DATASET_COLORSTRIP` | `id, value, color` | 数据集 | 末端分类色带 |
| 2 | `heatmap` | `DATASET_HEATMAP` | `id` | 数据集 | 多列数值热图（`id` 后接任意数值列） |
| 3 | `simple_bar`（`simplebar`） | `DATASET_SIMPLEBAR` | `id, bar_height` | 数据集 | 单值柱状图 |
| 4 | `multi_bar`（`multibar`） | `DATASET_MULTIBAR` | `id` | 数据集 | 多值柱状图（`id` 后接多列数值） |
| 5 | `binary` | `DATASET_BINARY` | `id` | 数据集 | 二元存在/缺失矩阵（`id` 后接 0/1 列） |
| 6 | `gradient` | `DATASET_GRADIENT` | `id, value` | 数据集 | 数值连续渐变色带 |
| 7 | `symbols`（`symbol`） | `DATASET_SYMBOL` | `id, type, value, color` | 数据集 | 符号标记 |
| 8 | `pie_chart`（`piechart`） | `DATASET_PIECHART` | `id` | 数据集 | 比例饼图（`id` 后接比例列） |
| 9 | `externalshape`（`external-shape`、`external-shape-bubble`、`external_shape`） | `DATASET_EXTERNALSHAPE` | `id` | 数据集 | 外部形状（方形/圆形/星/三角等） |
| 10 | `text` | `DATASET_TEXT` | `id, text` | 数据集 | 末端文本标注 |
| 11 | `boxplot` | `DATASET_BOXPLOT` | `id, minimum, q1, median, q3, maximum` | 数据集 | 箱线图（五数概括） |
| 12 | `domains` | `DATASET_DOMAINS` | `id, from, to, type` | 数据集 | 蛋白质/功能域架构 |
| 13 | `arrows`（`arrow`） | `DATASET_ARROWS` | `id, position` | 数据集 | 沿分支箭头 |
| 14 | `connections`（`connection`） | `DATASET_CONNECTION` | `id1, id2` | 数据集 | 末端/节点间连接线 |
| 15 | `tanglegram` | `DATASET_TANGLEGRAM` | `id1, id2` | 数据集 | 缠结图连接 |
| 16 | `line_chart`（`linechart`） | `DATASET_LINECHART` | `id, position, value` | 数据集 | 折线图 |
| 17 | `image` | `DATASET_IMAGE` | `id, image_file` | 数据集 | 末端图像 |
| 18 | `alignment` | `DATASET_ALIGNMENT` | `id, alignment` | 数据集 | 序列比对可视化 |
| 19 | `placement` | `DATASET_PLACEMENT` | `id, position, count` | 数据集 | 分支放置信息 |
| 20 | `timescale` | `DATASET_TIMESCALE` | `time_point, label` | 数据集 | 时间轴刻度（不输出 `COLOR` 行） |
| 21 | `meme` | `DATASET_MEME` | `id, start, end, name` | 数据集 | MEME motif 架构 |
| 22 | `manual` | `DATASET_MANUAL` | 无（自由格式） | 数据集 | 手工/自由格式数据集 |
| 23 | `labels` | `LABELS` | `id, label` | 树/标签级注释 | 末端标签替换 |
| 24 | `popup_info` | `POPUP_INFO` | `id, title, content` | 树/标签级注释 | 点击弹窗信息 |
| 25 | `tree_colors` | `TREE_COLORS` | `id, type, color` | 树/标签级注释 | 树枝/标签/内节点着色 |
| 26 | `range` | `DATASET_RANGE` | `id, label, color` | 数据集 | 彩色范围条 |
| 27 | `style` | `DATASET_STYLE` | `id, type, color` | 数据集 | 节点/分支样式覆盖 |
| 28 | `collapse` | `COLLAPSE` | `id` | 树/标签级注释 | 折叠子树 |
| 29 | `prune` | `PRUNE` | `id` | 树/标签级注释 | 修剪末端 |
| 30 | `spacing` | `SPACING` | `id, factor` | 树/标签级注释 | 末端行距 |
| 31 | `treestyle` | `DATASET_TREESTYLE` | `id, type, style` | 数据集 | 分支/标签样式 |
| 32 | `my_dataset`（`mydataset`） | `DATASET_MYDATASET` | `id, value` | 数据集 | 通用数据集模板 |

说明：

- 类型名与别名均不区分大小写；
- `is_dataset=true` 的模板渲染时包含 `DATASET_LABEL`、`COLOR`（支持时）与 `DATA` 行；
- 树/标签级注释（`labels`、`popup_info`、`tree_colors`、`collapse`、`prune`、`spacing`）**不输出**
  `DATASET_LABEL` / `COLOR` / `DATA`，数据行紧随参数行；上传时同样作为独立文件进入 ZIP，按文件名排序决定应用顺序。

## 参数白名单

`parameters` 字典中的键按模板类型白名单校验：白名单内的键写入模板头部，未知键被忽略并在
`warnings` 中提示。所有列表值以逗号连接输出。

**通用参数**（除单独列出的类型外均可用）：
`DATASET_SCALE`、`LEGEND_TITLE`、`LEGEND_SHAPES`、`LEGEND_COLORS`、`LEGEND_LABELS`、
`LEGEND_POSITION`、`DATASET_COLOR`。

| 类型 | 类型专属参数 |
|------|--------------|
| `color_strip` | `STRIP_WIDTH`、`MARGIN`、`BORDER_COLOR`、`HEIGHT_FACTOR`、`COLOR_BRANCHES` |
| `heatmap` | `FIELD_LABELS`、`WIDTH`、`STRIP_WIDTH`、`SHOW_STRIP_LABELS`、`INTERNAL_STRIP_WIDTH`、`BLOCKS`、`MOUSE_OVER`、`GRADIENT`、`COLOR_MIN`、`COLOR_MAX`、`COLOR_MID`、`USE_MID_COLOR` |
| `simple_bar` | `MINIMUM`、`MAXIMUM`、`BAR_WIDTH`、`FILL_FRACTION`、`FILL_COLOR`、`BAR_COLOR` |
| `multi_bar` | `FIELD_LABELS`、`WIDTH`、`COLORS`、`HEIGHT_FACTOR`、`ALIGN_FIELDS`、`FIELD_ALIGN` |
| `binary` | `STRIP_WIDTH`、`COLORS`、`BORDER_COLOR`、`FIELD_LABELS` |
| `gradient` | `STRIP_WIDTH`、`MARGIN`、`COLOR_MIN`、`COLOR_MAX`、`COLOR_MID`、`USE_MID_COLOR` |
| `symbols` | `SIZE`、`SHAPE`、`POSITION`、`SYMBOL_SPACING`、`COLOR` |
| `pie_chart` | `SIZE`、`COLORS`、`SHOW_LABELS`、`ALIGN_LABELS`、`PIE_SIZE` |
| `externalshape` | `TYPE`、`SIZE`、`POSITION`、`SHOW_LABELS`、`SHAPE_TYPE` |
| `text` | `FONT_SIZE`、`FONT_COLOR`、`BACKGROUND_COLOR`、`PADDING_X`、`PADDING_Y` |
| `boxplot` | `WIDTH`、`COLOR`、`EXTREME_VALUE_COLOR`、`EXTREME_SIZE`、`MINIMUM`、`MAXIMUM` |
| `domains` | `STROKE_WIDTH`、`MARGIN`、`USE_MID_LINE`、`GRADIENT`、`DOMAIN_COLORS`、`DOMAIN_LABELS` |
| `arrows` | `HEAD_COLOR`、`BODY_COLOR`、`HEAD_SIZE`、`BODY_SIZE`、`SIZE`、`POSITION` |
| `connections` | `CURVE`、`CURVATURE`、`CONNECTION_TYPE`、`LINE_WIDTH`、`COLOR`、`FORMAT` |
| `tanglegram` | 仅通用参数 |
| `line_chart` | `WIDTH`、`MINIMUM`、`MAXIMUM`、`GROUP_COLORS`、`GROUP_LABELS`、`SHOW_INTERNAL` |
| `image` | `WIDTH`、`HEIGHT`、`X_SHIFT`、`Y_SHIFT` |
| `alignment` | `HEIGHT`、`WIDTH`、`SHOW_NAMES`、`ALIGN_CHARS`、`BAR_BACKGROUND` |
| `placement` | 仅通用参数 |
| `timescale` | `TIMESCALE_LABEL`、`TIMESCALE_AUTO`、`TIMESCALE_EXPONENT_SHIFT`、`TIMESCALE_ALIGN` |
| `meme` | `STROKE_WIDTH`、`MYGENE_STROKE`、`MYGENE_STROKE_WIDTH`、`MYGENE_MARGIN`、`MYGENE_SCALE`、`MYGENE_BGCOLOR`、`MYGENE_FGCOLOR`、`DOMAIN_COLORS` |
| `manual` | 仅通用参数 |
| `labels` | `SHOW_INTERNAL`、`BOLD_LABELS`、`COLOR`、`FONT_SIZE`、`SHOW_LABELS`（无通用参数） |
| `popup_info` | 无 |
| `tree_colors` | `STRIP_WIDTH`、`STRIP_COLOR`、`NODE_FORMAT`、`NODE_SHAPE`、`NODE_SIZE`、`NODE_COLOR` |
| `range` | `RANGE_COLORS`、`EFFICIENCY`、`FILL`、`COLOR`、`STROKE`、`WIDTH` |
| `style` | 仅通用参数 |
| `collapse` / `prune` / `spacing` | 无 |
| `treestyle` | `STYLE`、`WIDTH`、`COLOR` |
| `my_dataset` | 仅通用参数 |

## 配色方案

工具在分类学驱动或数据行自动取色时使用以下 5 套色盲友好调色板（`palette` 参数，默认
`tol_bright`；资源 `itol://help/palettes` 提供同样内容）：

| 方案 | 色值 | 适用 |
|------|------|------|
| `tol_bright` | `#4477AA #EE6677 #228833 #CCBB44 #66CCEE #AA3377 #BBBBBB` | 默认推荐 |
| `tol_vibrant` | `#EE7733 #0077BB #33BBEE #EE3377 #CC3311 #009988 #BBBBBB` | 高对比印刷 |
| `wong` | `#000000 #E69F00 #56B4E9 #009E73 #F0E442 #0072B2 #D55E00 #CC79A7` | 色盲安全（Wong 2011） |
| `okabeito` | `#E69F00 #56B4E9 #009E73 #F0E442 #0072B2 #D55E00 #CC79A7 #000000` | 色盲安全（Okabe & Ito 2008） |
| `ibm` | `#648FFF #785EF0 #DC267F #FE6100 #FFB000` | IBM Design |

类别数超过方案色数时自动循环取色，并在 `warnings` 中提示。也可通过 `colors` 提供显式
`{"类别": "#RRGGBB"}` 映射覆盖自动取色。

颜色值支持 `#RRGGBB`、`#RRGGBBAA`、`#RGB` 及常用命名色（如 `red`、`blue`、`white`、`black`、
`gray`、`orange`、`purple`、`teal`、`navy` 等）；非法色值将报错。

## 模板文件结构

模板文件以 UTF-8、行尾 `\n` 输出。以 `color_strip` 为例：

```text
DATASET_COLORSTRIP
SEPARATOR TAB
DATASET_LABEL Phylum
COLOR #FF0000
STRIP_WIDTH 50
DATA
TaxonA	Proteobacteria	#4477AA
TaxonB	Firmicutes	#EE6677
```

- 第 1 行为模板头部（如 `DATASET_COLORSTRIP`）；
- `SEPARATOR` 可选 `TAB` / `SPACE` / `COMMA`；
- 数据集类型输出 `DATASET_LABEL`、`COLOR`、类型参数与 `DATA` 标记，随后是数据行；
- 树/标签级注释不输出 `DATASET_LABEL` / `COLOR` / `DATA`，例如 `TREE_COLORS`：

```text
TREE_COLORS
SEPARATOR TAB
TaxonA	branch	#228833
```

- 数据列顺序固定（如 `color_strip` 为 `id, value, color`；`boxplot` 为 `id, minimum, q1, median, q3, maximum`），
  额外键按行内顺序追加（如箱线图 `extremes` 列、连接线 `width`/`color`/`line_type`）。

## 通过工具生成模板

### 统一入口

```json
{
  "template_type": "color_strip",
  "tree_file": "data/tree.nwk",
  "taxonomy_file": "data/tax.csv",
  "column": "Phylum",
  "label": "Phylum",
  "palette": "tol_bright",
  "parameters": {"STRIP_WIDTH": 30, "LEGEND_POSITION": 4},
  "output": "templates/phylum_strip.txt"
}
```

数据来源三选一（互斥）：

1. `data_rows`：内联 JSON 数据行；
2. `table_file`：工作区 CSV/TSV 表格（首行表头）；
3. 分类学驱动：`tree`/`tree_file` + `taxonomy`/`taxonomy_file` + `column`（适用于
   `color_strip`、`gradient`、`simple_bar`、`heatmap`、`binary` 等）。

### 快捷入口

12 个快捷工具预绑定了常用参数（完整参数见 [tools.md](tools.md#组-d模板生成工具-924)）：

`itol_template_create_color_strip`、`itol_template_create_heatmap`、
`itol_template_create_simple_bar`、`itol_template_create_multi_bar`、
`itol_template_create_binary`、`itol_template_create_gradient`、
`itol_template_create_symbols`、`itol_template_create_pie_chart`、
`itol_template_create_connections`、`itol_template_create_domains`、
`itol_template_create_boxplot`、`itol_template_create_tree_ops`。

未提供 `output` 时，模板默认输出到 `templates/<type>_<n>.txt`（自动递增编号，不复用已存在文件）。
`itol_template_bundle` 则将多个规格写入 `templates/<bundle_name>/NN_<type>.txt`。

## 模板校验规则

`itol_template_validate` 对模板文本执行以下检查（结果按 `PASS` / `WARN` / `CRITICAL` 分级）：

- 首行是否为合法模板头部（`DATASET_*` 或 `LABELS` / `POPUP_INFO` / `TREE_COLORS` /
  `COLLAPSE` / `PRUNE` / `SPACING`）；
- `SEPARATOR` 是否合法（未声明时 `WARN`，默认按 TAB 解析）；
- `COLOR` / `DATASET_COLOR` 行色值是否合法；
- 数据集类型是否包含 `DATA` 行；
- 数据行列数是否一致；
- 提供树时统计数据行 ID 与树末端标签的匹配度（不匹配为 `WARN`）。

`valid=true` 表示不存在 `CRITICAL` 项。