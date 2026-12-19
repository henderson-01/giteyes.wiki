# Installation and Usage

## Requirements

- **Python** 3.12 or later
- **[uv](https://docs.astral.sh/uv/)**
- A **full local clone** of a Git repository

## Run Without Installing

You can run `giteyes` directly with `uvx`:

```bash
uvx --from git+https://github.com/henderson-01/giteyes giteyes /path/to/your/repo
```

## Install Permanently

```bash
uv tool install git+https://github.com/henderson-01/giteyes
```

If the `giteyes` command is not found afterward, update your shell configuration and open a new terminal:

```bash
uv tool update-shell
```

## Usage

Run `giteyes` from inside any local Git repository:

```bash
giteyes
```

Or pass a specific repository path:

```bash
giteyes /path/to/other-repo
```

## Dashboard Controls

| Key | Action |
| --- | --- |
| `r` | Refresh repository data |
| `q` | Quit |

## Important Note on Partial Clones

Always use a **full clone**. Partial clones can omit Git objects that `giteyes` expects and may trigger unexpected remote network access.