# Development

## Local Setup

Clone the repository and sync dependencies with `uv`:

```bash
git clone https://github.com/henderson-01/giteyes.git
cd giteyes
uv sync
```

Run your local checkout:

```bash
uv run giteyes .
uv run giteyes /path/to/another-repo
```

To test the exact build path an end user gets:

```bash
uvx --no-cache --from . giteyes /path/to/another-repo
```

## Running Tests

Install the development dependencies and run `pytest`:

```bash
uv sync --extra dev
uv run pytest
```

Tests create temporary throwaway Git repositories and use Textual headless UI testing. They do not require network access or alter your global Git configuration.

## Linting & Formatting

Ruff is included as a development dependency:

```bash
uv run ruff check .
uv run ruff format --check .
```

## Contributing

Please read [CONTRIBUTING.md](https://github.com/henderson-01/giteyes/blob/main/CONTRIBUTING.md) before opening a pull request. For major features or architectural changes, open an issue to discuss it first.