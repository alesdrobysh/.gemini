

# Gemini CLI Custom Commands

A curated collection of powerful, opinionated custom commands for [Gemini CLI](https://github.com/google-gemini/cli) designed to enhance developer productivity, automate code analysis, enforce standards, and streamline Git workflows.

## 📦 Installation

1. Ensure you have [Gemini CLI](https://github.com/google-gemini/cli) installed and configured.
2. Place the TOML files in your commands directory. Gemini CLI automatically discovers commands from `commands/*.toml` files in these locations:

```bash
# Global installation (available across all projects)
mkdir -p ~/.gemini/commands
cp -r commands/* ~/.gemini/commands/

# Local installation (scoped to a specific repository)
mkdir -p .gemini/commands
cp -r commands/* .gemini/commands/
```

3. Restart Gemini CLI or reload your session to apply the changes.

## 🚀 Usage

Invoke commands directly in the Gemini CLI terminal using the command name (without the `.toml` extension), followed by any required arguments.

```bash
# Run an accessibility audit on the current directory
gemini a11y-audit

# Generate a concise PR description comparing against main
gemini pr-summary main

# Rewrite an Enzyme test to React Testing Library
gemini rtl-rewrite src/components/Button.test.tsx
```

## 📋 Command Reference

### 🔍 Code Analysis & Auditing
| Command | Description | Usage |
|---|---|---|
| `a11y-audit` | Comprehensive WCAG compliance audit with fix recommendations. | `a11y-audit <path>` |
| `code-consistency-audit` | Finds stylistic inconsistencies (e.g., mixed `async/await` vs `.then`). | `code-consistency-audit <src-dir>` |
| `complexity-report` | Calculates cyclomatic complexity and highlights maintainability issues. | `complexity-report <src-dir>` |
| `tech-debt-report` | Scans for `TODO`, `FIXME`, `HACK` markers and generates a prioritized report. | `tech-debt-report <src-dir>` |
| `responsive-audit` | Audits responsive design across breakpoints with actionable suggestions. | `responsive-audit` |

### 🐙 Git & Workflow Automation
| Command | Description | Usage |
|---|---|---|
| `branch` | Creates a git branch from a Jira ticket ID and title. | `branch <ticket_id> <title>` |
| `bug-origin-finder` | Traces git history to identify the commit that likely introduced a bug. | `bug-origin-finder <file> --prompt "description"` |
| `commit-message-linter` | Audits the last 50 commits for Conventional Commits compliance. | `commit-message-linter` |
| `git-blame-summary` | Identifies key contributors and summarizes code block history. | `git-blame-summary <file>` |
| `git-churn-report` | Identifies high-churn files over the last 90 days. | `git-churn-report` |
| `pr-size-analyzer` | Analyzes PR history to report on size, files touched, and review time. | `pr-size-analyzer` |
| `pr-summary` | Generates a concise PR description summarizing changes vs a target branch. | `pr-summary <default-branch>` |
| `refactor-candidate-finder` | Finds large, old, frequently changed files prime for refactoring. | `refactor-candidate-finder` |

### 🧪 Testing & Quality
| Command | Description | Usage |
|---|---|---|
| `test-gen` | Auto-generates Jest or Vitest tests for a source file. | `test-gen <source-file> [--framework=jest\|vitest]` |
| `rtl-rewrite` | Rewrites Enzyme-based React tests to React Testing Library (RTL) in TypeScript. | `rtl-rewrite <test-file-or-diff>` |
| `linus` | Performs a brutal, highly technical code review (Diff or GitLab MR mode). | `linus` or `linus <mr-url>` |

### 🧠 Planning & Knowledge Management
| Command | Description | Usage |
|---|---|---|
| `plan` | Investigates the codebase and creates a strategic implementation plan. | `plan "your goal here"` |
| `ask` | Read-only Q&A about the codebase using search/read tools. | `ask "your question"` |
| `knowledge-silo-detector` | Finds files/modules dominated by a single contributor. | `knowledge-silo-detector <src-dir>` |
| `team-contribution-map` | Maps team members to application modules based on git history. | `team-contribution-map` |

### 🛠️ Utilities & Conversion
| Command | Description | Usage |
|---|---|---|
| `deps-upgrade` | Analyzes dependencies, reviews changelogs, and produces safe upgrade plans. | `deps-upgrade [package-name]` |
| `pwa-convert` | Converts an existing SPA into a Progressive Web App with service workers. | `pwa-convert` |

## ⚙️ Configuration & Notes
- **Read-Only by Default**: Most audit and analysis commands are strictly read-only and output structured reports to `stdout`.
- **File Modifications**: Commands like `rtl-rewrite` and `deps-upgrade` may write to disk. They will confirm the output path upon completion.
- **Framework Detection**: `test-gen` automatically infers your testing framework (Jest/Vitest) by inspecting `package.json` and config files. If unsure, pass `--framework=<name>`.
- **Dual-Mode Reviews**: The `linus` command intelligently switches between standard Git diff analysis and GitLab Merge Request review based on the provided argument.
- **Constraints**: Commands respect repository boundaries and will not execute network calls or run arbitrary code unless explicitly designed to do so.

## 🤝 Contributing
Pull requests are welcome! If you've created a useful Gemini CLI command, fork this repository, add your `.toml` file to the `commands/` directory, and submit a PR.

## 📄 License
This project is licensed under the MIT License.
