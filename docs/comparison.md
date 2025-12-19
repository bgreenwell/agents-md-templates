# AGENTS.md Template Comparison

Concise AGENTS.md templates (~150-200 lines) for R, Python, Rust, and Go projects.

## Quick Tool Reference

| Task | R | Python | Rust | Go |
|------|---|--------|------|-----|
| **Format** | `styler::style_pkg()` | `ruff format .` | `cargo fmt` | `go fmt ./...` |
| **Lint** | `lintr::lint_package()` | `ruff check .` | `cargo clippy` | `golangci-lint run` |
| **Test** | `devtools::test()` | `pytest` | `cargo test` | `go test ./...` |
| **Build** | N/A | N/A | `cargo build` | `go build` |
| **Add Dep** | `usethis::use_package()` | `uv add [pkg]` | `cargo add [crate]` | `go get [pkg]` |
| **Clean Deps** | N/A | `uv sync` | `cargo update` | `go mod tidy` |

## Full Dev Cycle Command

**R:**
```bash
Rscript -e 'devtools::document(); devtools::test(); devtools::check()'
```

**Python:**
```bash
ruff check --fix . && ruff format . && mypy src/ && pytest
```

**Rust:**
```bash
cargo fmt && cargo clippy -- -D warnings && cargo test && cargo build --release
```

**Go:**
```bash
go fmt ./... && go vet ./... && golangci-lint run && go test -race ./... && go build
```

## Key Differences

### R
- Package structure (DESCRIPTION, NAMESPACE, man/)
- `devtools::load_all()` for interactive development
- `roxygen2` for documentation generation
- Two testing frameworks: testthat or tinytest

### Python
- Modern tooling: `uv` (fast) and `ruff` (unified linter/formatter)
- Type hints with mypy/pyright
- pyproject.toml configuration
- pytest for testing

### Rust
- Cargo handles everything
- Strict compile-time guarantees
- `anyhow`/`thiserror` for error handling
- No `unwrap()` in production code

### Go
- Clean architecture pattern (cmd/, internal/, pkg/)
- Interface-based dependency injection
- Built-in testing and formatting
- Context for cancellation/timeouts

## Customization Checklist

1. **Replace placeholders:**
   - `[Project Name]`, `[Brief description]`
   - `[key packages/crates/dependencies]`
   - `[repo-url]`, `[package_name]`

2. **Update sections:**
   - File Structure - your actual structure
   - Project-Specific Notes - special instructions

3. **Remove irrelevant sections:**
   - Benchmarks (if not used)
   - Examples (if not needed)
   - Specific tools you don't use

4. **Add if needed:**
   - Database setup/migrations
   - Environment variables
   - API keys configuration
   - Deployment steps

## When to Update

- ✏️ New dependency added
- ✏️ Build/test process changes
- ✏️ Project structure reorganization
- ✏️ New conventions adopted

## Testing Your AGENTS.md

Ask a coding assistant to:
1. Set up the project from scratch
2. Run the full development cycle
3. Add a simple feature
4. Run all checks

All commands should work as written.

## Example Projects

- **R:** [statlingua](https://github.com/bgreenwell/statlingua/blob/main/AGENTS.md)
- **Rust:** [xleak](https://github.com/bgreenwell/xleak/blob/main/AGENTS.md)

## Resources

- [AGENTS.md Official](https://agents.md/)
- [GitHub Blog: Writing Great AGENTS.md](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/)
- Style Guides: [Tidyverse](https://style.tidyverse.org/), [PEP 8](https://peps.python.org/pep-0008/), [Rust API](https://rust-lang.github.io/api-guidelines/), [Effective Go](https://go.dev/doc/effective_go)

---

## Usage

```bash
# Copy template to your project
cp AGENTS_R_concise.md AGENTS.md        # For R
cp AGENTS_Python_concise.md AGENTS.md  # For Python
cp AGENTS_Rust_concise.md AGENTS.md    # For Rust
cp AGENTS_Go_concise.md AGENTS.md      # For Go

# Customize
vim AGENTS.md  # Replace [placeholders] and update sections
```
