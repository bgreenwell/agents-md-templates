# AGENTS.md for [Project Name]

[Brief one-line description]

**Tech Stack:** Python >= 3.11, uv, ruff, pytest, [key packages]

## Quick Start

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Setup
uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv pip install -e ".[dev]"

# Run
pytest
ruff check --fix . && ruff format .
```

## File Structure

```
project/
├── src/[package]/       # Source code
│   ├── __init__.py
│   ├── main.py
│   └── core/
├── tests/               # Tests with conftest.py
├── pyproject.toml       # Config and dependencies
├── uv.lock              # Locked dependencies
└── README.md
```

## Common Commands

```bash
# Dependencies
uv add [package]              # Add runtime dependency
uv add --dev [package]        # Add dev dependency
uv sync --upgrade             # Update all
uv pip list                   # List installed

# Testing
pytest                        # All tests
pytest -v                     # Verbose
pytest -x                     # Stop on first failure
pytest -k "pattern"           # Match pattern
pytest --cov=src --cov-report=html  # Coverage

# Code quality
ruff check .                  # Check
ruff check --fix .            # Fix auto-fixable
ruff format .                 # Format
ruff format --check .         # Check format only
mypy src/                     # Type check

# Full cycle
ruff check --fix . && ruff format . && mypy src/ && pytest
```

## Code Style

- **Style:** PEP 8, 88 char lines (Black-compatible)
- **Format:** `ruff format .`
- **Lint:** `ruff check --fix .`
- **Type hints:** Required on public functions

**pyproject.toml config:**
```toml
[tool.ruff]
line-length = 88
target-version = "py311"

[tool.ruff.lint]
select = ["E", "W", "F", "I", "N", "UP", "B"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

## Common Patterns

**Function with types:**
```python
from typing import Optional

def function(arg: str, limit: Optional[int] = None) -> bool:
    """Brief description.
    
    Args:
        arg: Description
        limit: Optional limit
        
    Returns:
        Success status
        
    Raises:
        ValueError: When invalid input
    """
    if not arg:
        raise ValueError("arg cannot be empty")
    return True
```

**Error handling:**
```python
# Good - specific with context
if not os.path.exists(path):
    raise FileNotFoundError(f"File not found: {path}")

# Custom exceptions
class ValidationError(Exception):
    """Raised when validation fails."""
    pass
```

**Test pattern:**
```python
import pytest

def test_function():
    result = function("input")
    assert result is True

def test_error_case():
    with pytest.raises(ValueError):
        function("")

@pytest.fixture
def sample_data():
    return {"key": "value"}

def test_with_fixture(sample_data):
    assert "key" in sample_data
```

## Development Workflow

**Commits:** Conventional format (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`)

**Branching:** `feature/[name]`, `fix/[name]`, `docs/[name]`

**PR Checklist:**
- [ ] Tests pass: `pytest`
- [ ] Formatted: `ruff format .`
- [ ] No lint errors: `ruff check .`
- [ ] Types pass: `mypy src/`
- [ ] Coverage maintained (>80%)
- [ ] Docstrings on public functions

## Coding Conventions

- Use type hints on all public functions
- Prefer composition over inheritance
- Keep functions small and focused
- Use early returns to reduce nesting
- Import order: stdlib, third-party, local
- [Add project-specific conventions]

## Project-Specific Notes

[Add special instructions, env vars, APIs, deployment, etc.]
