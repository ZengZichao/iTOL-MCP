# iTOL-MCP

> ⚠️ **Unofficial project**: this is an independent community implementation with **no affiliation to
> iTOL / EMBL**, and is not an official MCP server. The iTOL trademark and platform belong to their
> respective owners; when using iTOL services, please comply with their [Terms of Service](https://itol.embl.de/help.cgi#terms).

iTOL-MCP packages [iTOL](https://itol.embl.de/) (Interactive Tree Of Life) phylogenetic-tree
visualization as a standard [MCP](https://modelcontextprotocol.io/) (Model Context Protocol)
server. AI assistants can automate the complete pipeline — **tree inspection → taxonomy /
monophyly analysis → iTOL annotation template generation → batch upload → export** — through
**33 tools, 3 help resources, and 2 guided prompts**.

- Version: 0.1.0 · Python ≥ 3.11 · License: MIT
- Runtime dependencies: `mcp==2.3.0`, `dendropy`, `pandas`, `PyYAML`, `httpx`, `pydantic`
- Docs: [中文 README](README.md) · [English README](README_EN.md) · [Documentation index (Chinese)](docs/README.md)

## Contents

- [Feature Overview](#feature-overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Example Workflow](#example-workflow)
- [Example Data & Scripts](#example-data--scripts)
- [Documentation](#documentation)
- [Development & Testing](#development--testing)
- [Security Highlights](#security-highlights)
- [License & Citation](#license--citation)

## Feature Overview

| Group | Tools | Capability |
|-------|-------|------------|
| A Workspace & Files | 1–3 | Directory listing, preview read, atomic text write (workspace whitelist, 1 MB preview limit, sensitive-path protection) |
| B Tree Analysis | 4–5 | Newick / Nexus parsing and statistics; validation matrix for trees, taxonomy tables, and FASTA sequences (PASS / WARN / ERROR / CRITICAL) |
| C Taxonomy | 6–8 | GTDB / embedded / NCBI / auto / mixed taxonomy extraction and table normalization, monophyly detection, conditional styling |
| D Templates | 9–24 | Registry of 32 iTOL annotation template types, unified generator, 12 shortcuts, batch bundle, and template validation |
| E iTOL API | 25–30 | ZIP batch upload, 8 export formats, one-step upload-and-export, tree/project deletion, tree readiness probe |
| F System | 31–33 | Server info, health check, API key configuration |

- **Resources (3)**: `itol://help/template-types`, `itol://help/batch-api`, `itol://help/palettes`
- **Prompts (2)**: `itol-visualize-workflow`, `itol-publication-style`

## Requirements

- Python ≥ 3.11 (CI covers 3.11 / 3.12 / 3.13)
- **Upload and delete** require an iTOL Standard subscription and an API key; **export** requires
  neither a subscription nor an API key
- Data files must live inside the MCP workspace (default: `<cwd>/.itol_mcp_workspace/`) or be passed
  as inline text arguments

## Installation

```bash
# Install in a Python 3.11+ environment (editable mode recommended)
python -m pip install -e .

# Development dependencies (tests, lint, type checking)
python -m pip install -e ".[dev]"

# Optional: reproduce the environment with micromamba / conda
micromamba env create -f environment.yml && micromamba activate itol-mcp
```

## Quick Start

```bash
# 1) Store your iTOL API key interactively (no echo; only needed for upload/delete)
itol-mcp --set-api-key

# 2) Verify installation and entry point
itol-mcp --help
python -m itol_mcp --help    # equivalent entry point
```

Register the stdio server in an MCP client (e.g. Claude Desktop):

```json
{
  "mcpServers": {
    "itol-mcp": {
      "command": "<absolute path to python 3.11 env>/bin/itol-mcp",
      "args": [],
      "cwd": "<working directory where the default workspace is created>"
    }
  }
}
```

See [docs/configuration.md](docs/configuration.md#mcp-客户端注册) (Chinese) for Claude Code, Cursor,
CatPaw, and `streamable-http` setups.

After registration, call `itol_server_info` and `itol_health_check` to verify the server. For upload
features, make sure `api_key_configured: true` and that all health checks pass.

## Example Workflow

> User: "Take a look at `tree.nwk`, add a color strip by Phylum, then upload and export a 300-dpi PDF."

Tool call sequence (all paths are relative to the workspace root, e.g.
`.itol_mcp_workspace/data/tree.nwk`):

1. `itol_tree_info(tree_file="data/tree.nwk")`
2. `itol_taxonomy_extract(tree_file="data/tree.nwk", format="auto", output="data/tax.csv")`
3. `itol_template_create_color_strip(tree_file="data/tree.nwk", taxonomy_file="data/tax.csv", column="Phylum", output="templates/strip.txt")`
4. `itol_upload_and_export(tree_file="data/tree.nwk", template_files=["templates/strip.txt"], format="pdf", dpi=300, wait=10)`
5. Summarize: `tree_id`, iTOL webpage link, and local PDF path.

Every tool returns the unified structure `{success, message, data, warnings, files}`; on failure
`success=false` and `message` gives a human-readable reason.

## Example Data & Scripts

The repository ships synthetic data (`examples/data/`) and two **fully offline** end-to-end scripts
(no iTOL network calls):

| Script | What it demonstrates | Output directory |
|--------|----------------------|------------------|
| `examples/01_quick_figure.py` | 32-tip tree stats, Genus-level monophyly checks (mono / para / poly), conditional styling, taxonomy-driven `color_strip` and `binary` templates, template validation | `examples/output/01_quick_figure/` |
| `examples/02_publication_style.py` | 130-tip publication-style template set: multi-column heatmap, simple bar, gradient, phylum color strip, branch coloring, LBCA macro-taxon styling, template validation | `examples/output/02_publication_style/` |

```bash
python examples/01_quick_figure.py
python examples/02_publication_style.py
```

- `examples/data/`: `synthetic_32tips.nwk`, `synthetic_32tips_taxonomy.csv`,
  `synthetic_130tips.nwk`, `synthetic_130tips_taxonomy.csv`, `synthetic_130tips_traits.csv`
- `examples/scripts/generate_synthetic_data.py`: regenerates the synthetic data
- `examples/output/` is a generated directory and is ignored by git

## Documentation

Detailed documentation is currently available in Chinese under [`docs/`](docs/README.md):

| Document | Contents |
|----------|----------|
| [docs/README.md](docs/README.md) | Documentation index and reading paths |
| [docs/configuration.md](docs/configuration.md) | Installation, CLI flags, configuration precedence, environment variables, API key, MCP client setup, connectivity checks |
| [docs/tools.md](docs/tools.md) | Complete reference for 33 tools, 3 resources, 2 prompts, plus end-to-end examples |
| [docs/templates.md](docs/templates.md) | 32 template types, required columns, parameter whitelist, palettes, template file format |
| [docs/security.md](docs/security.md) | API key, path, network, input validation, and logging privacy safeguards |
| [docs/faq.md](docs/faq.md) | FAQ and troubleshooting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributing workflow, dev setup, tests, and documentation conventions |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting and supported versions |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [CITATION.cff](CITATION.cff) | Citation metadata |

## Development & Testing

```bash
python -m pip install -e ".[dev]"
python -m pytest -q                                # all tests
python -m coverage run -m pytest -q                # with coverage
python -m coverage report --fail-under=85          # 85% coverage gate
python -m ruff check src tests examples           # lint and import order
python -m mypy src/itol_mcp                       # type checking
```

CI runs ruff, mypy, and pytest (coverage ≥ 85%) on Python 3.11 / 3.12 / 3.13. See
[CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## Security Highlights

- **API key channels**: tool argument `api_key` > environment variable `ITOL_API_KEY` > key file
  (default `~/.config/itol-mcp/.itolapi.key`, written with mode 600); keys never enter logs and are
  never sent to non-iTOL domains;
- **Workspace whitelist**: every resolved path must stay inside the workspace (symlinks resolved
  via realpath); hidden files and sensitive paths are rejected on write; text writes are atomic;
- **Network & response checks**: HTTPS only to `itol.embl.de`, unified timeouts, exponential backoff
  on 429/5xx, and HTML-error-page / minimum-size checks for exported files;
- See [docs/security.md](docs/security.md) for details; report vulnerabilities privately per
  [SECURITY.md](SECURITY.md).

## License & Citation

- License: [MIT](LICENSE); third-party notices and attribution are in [NOTICE](NOTICE)
- Citation: if this software helps your research, please cite it via [CITATION.cff](CITATION.cff)