# Architecture

`giteyes` cleanly separates **Git data collection**, **data processing**, and **terminal UI rendering**.

## Components

| Area | Responsibility |
| --- | --- |
| `giteyes/cli.py` | Parses the target repository path and launches the Textual application. |
| `giteyes/app.py` | Composes the dashboard widgets and coordinates data refreshes. |
| `giteyes/sources/` | Defines the data source interface and the local Git implementation. |
| `giteyes/git_data.py` | Converts raw Git repository data into plain, UI-ready structures. |
| `giteyes/widgets/` | Renders commits, activity heatmaps, contributors, and file churn. |
| `tests/` | Covers CLI behavior, data processing, widgets, and Textual app flows. |

## Data Flow

1. The CLI instantiates `LocalGitSource` for the target repository path.
2. The Textual app requests heatmap, commit, contributor, and file hotspot data.
3. `LocalGitSource` reads directly from the local `.git` directory.
4. `git_data.py` transforms Git objects and stats into structured values.
5. Widgets render the transformed data to the terminal.

## Design Principles

- **Local-only:** Rely exclusively on local repository data—no remote API calls.
- **Separation of concerns:** Keep Git parsing and processing decoupled from Textual widgets.
- **Extensible sources:** Implement any future repository sources against the existing data source interface.
- **Reliable testing:** Use throwaway Git repositories and headless UI tests for deterministic coverage.