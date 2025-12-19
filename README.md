# AGENTS.md Templates

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Templates](https://img.shields.io/badge/templates-4-green.svg)
![Lines](https://img.shields.io/badge/lines-~150-yellow.svg)

Standardized, concise AGENTS.md templates for R, Python, Rust, and Go projects (~120-180 lines each).

## Quick Start
```bash
# Copy template for your language
curl -O https://raw.githubusercontent.com/[username]/agents-md-templates/main/templates/Python.md
mv Python.md AGENTS.md

# Edit and customize
vim AGENTS.md
```

## Templates

- **[R](templates/R.md)** - devtools, usethis, roxygen2, testthat/tinytest
- **[Python](templates/Python.md)** - uv, ruff, pytest, mypy
- **[Rust](templates/Rust.md)** - cargo, clippy, fmt
- **[Go](templates/Go.md)** - golangci-lint, go test, goimports

## What's Included

Each template (~150 lines) includes:
- ✅ Quick Start commands (copy-paste ready)
- ✅ File structure overview
- ✅ Common commands with examples
- ✅ Code patterns with working code
- ✅ Full development cycle command
- ✅ PR checklist
- ✅ Project-specific notes section

## Examples

Real-world examples from production projects:
- **[statlingua (R)](examples/r-statlingua/AGENTS.md)** - LLM-powered statistical explanations
- **[xleak (Rust)](examples/rust-xleak/AGENTS.md)** - Terminal Excel viewer with TUI

## Tool Comparison

| Task | R | Python | Rust | Go |
|------|---|--------|------|-----|
| Format | `styler::style_pkg()` | `ruff format .` | `cargo fmt` | `go fmt ./...` |
| Lint | `lintr::lint_package()` | `ruff check .` | `cargo clippy` | `golangci-lint run` |
| Test | `devtools::test()` | `pytest` | `cargo test` | `go test ./...` |

See [full comparison](docs/comparison.md)

## Why AGENTS.md?

[AGENTS.md](https://agents.md/) is the emerging standard for guiding AI coding assistants. It's like a README for agents - a predictable place to provide context and instructions for tools like:
- GitHub Copilot
- Cursor
- Aider
- Zed
- Claude Code

## Customization

See [customization guide](docs/customization-guide.md) for:
- Placeholder replacement
- Common additions (env vars, deployment, etc.)
- Tips for maintaining your AGENTS.md

## Contributing

Found a better pattern? See an improvement? PRs welcome!

1. Open an issue describing the change
2. Keep templates under 200 lines
3. Test all commands work
4. Include rationale

## License

MIT License - see [LICENSE](LICENSE)

## Credits

Inspired by the [agents.md](https://agents.md/) standard.
