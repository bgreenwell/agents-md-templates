# AGENTS.md for [Project Name]

[Brief one-line description]

**Tech Stack:** R >= 4.1.0, [key packages]

## Quick Start

```bash
# Install dev tools
Rscript -e 'install.packages(c("devtools", "usethis", "roxygen2"))'

# Load package for development
Rscript -e 'devtools::load_all()'

# Run tests
Rscript -e 'devtools::test()'

# Check package
Rscript -e 'devtools::check()'
```

## File Structure

```
project/
├── R/                    # R source code
├── man/                  # Generated docs (don't edit directly)
├── tests/                # Tests (testthat/ or tinytest/)
├── inst/                 # Installed files
├── data/                 # Package data
├── DESCRIPTION           # Package metadata
├── NAMESPACE             # Auto-generated
└── README.md
```

## Common Commands

```bash
# Development cycle
Rscript -e 'devtools::load_all()'      # Load package
Rscript -e 'devtools::document()'      # Update docs
Rscript -e 'devtools::test()'          # Run tests
Rscript -e 'devtools::check()'         # Full check

# Add dependencies
Rscript -e 'usethis::use_package("dplyr")'
Rscript -e 'usethis::use_package("testthat", "Suggests")'

# Create files
Rscript -e 'usethis::use_r("function_name")'
Rscript -e 'usethis::use_test("function_name")'

# Code quality
Rscript -e 'styler::style_pkg()'       # Format
Rscript -e 'lintr::lint_package()'     # Lint
```

## Testing

**testthat:**
```bash
Rscript -e 'devtools::test()'
Rscript -e 'testthat::test_file("tests/testthat/test-file.R")'
Rscript -e 'covr::report()'
```

**tinytest:**
```bash
Rscript -e 'tinytest::build_install_test()'
Rscript -e 'tinytest::run_test_dir("inst/tinytest")'
```

## Code Style

- **Style:** Tidyverse (snake_case, `<-` for assignment, 80 char lines)
- **Format:** `styler::style_pkg()`
- **Lint:** `lintr::lint_package()`

**Roxygen documentation:**
```r
#' Brief description
#'
#' @param x Description
#' @return Description
#' @export
#' @examples
#' function_name(1:10)
function_name <- function(x) {
  # implementation
}
```

## Common Patterns

**Adding a function:**
1. `usethis::use_r("module_name")`
2. Write function with roxygen comments
3. `devtools::document()`
4. `devtools::test()`

**Error handling:**
```r
if (!is.numeric(x)) {
  stop("`x` must be numeric, not ", class(x)[1])
}

stopifnot(
  "`n` must be positive" = n > 0
)
```

**S3 method:**
```r
#' @export
generic_function <- function(x, ...) {
  UseMethod("generic_function")
}

#' @export
generic_function.class_name <- function(x, ...) {
  # implementation
}
```

## Development Workflow

**Commits:** Conventional format (`feat:`, `fix:`, `docs:`, etc.)

**PR Checklist:**
- [ ] `devtools::check()` passes
- [ ] Tests pass and coverage maintained
- [ ] Documentation updated
- [ ] Code formatted with `styler`
- [ ] No `lintr` warnings

## Coding Conventions

- Functions are pure when possible
- Use explicit returns
- Validate inputs with informative errors
- Side effects only when necessary
- [Add project-specific conventions here]

## Project-Specific Notes

[Add any special instructions, data locations, API keys setup, etc.]
