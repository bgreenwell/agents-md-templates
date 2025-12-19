# AGENTS.md for [Project Name]

[Brief one-line description]

**Tech Stack:** Go >= 1.21, [key packages like gin, gorm, cobra, etc.]

## Quick Start

```bash
# Setup
go mod download

# Build and test
go build
go test ./...
go fmt ./...
golangci-lint run

# Run
go run main.go [args]
```

## File Structure

```
project/
├── cmd/
│   └── app/
│       └── main.go      # Entry point
├── internal/            # Private code
│   ├── handler/        # HTTP/gRPC handlers
│   ├── service/        # Business logic
│   ├── repository/     # Data access
│   └── model/          # Domain models
├── pkg/                # Public libraries
├── api/                # API definitions (proto, openapi)
├── test/               # Test fixtures
├── go.mod              # Module definition
├── go.sum              # Checksums
└── Makefile            # Build automation
```

**Architecture:** Clean/Hexagonal (handler → service → repository)

## Common Commands

```bash
# Build
go build                         # Build binary
go build -o bin/app ./cmd/app   # Specific output
GOOS=linux GOARCH=amd64 go build  # Cross-compile

# Test
go test ./...                    # All tests
go test -v ./...                 # Verbose
go test -race ./...              # Race detector
go test -cover ./...             # Coverage
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out # View coverage
go test -run TestName ./...      # Specific test
go test -bench=. ./...           # Benchmarks

# Code quality
go fmt ./...                     # Format
goimports -w .                   # Format + organize imports
go vet ./...                     # Static analysis
golangci-lint run                # Comprehensive lint
golangci-lint run --fix          # Auto-fix

# Dependencies
go get package@version           # Add/update dependency
go get -u ./...                  # Update all
go mod tidy                      # Clean up deps
go mod download                  # Download deps
go mod vendor                    # Vendor deps (optional)

# Full cycle
go fmt ./... && go vet ./... && golangci-lint run && go test -race ./... && go build
```

## Code Style

- **Style:** Effective Go conventions
- **Format:** `go fmt ./...` or `goimports -w .`
- **Lint:** `golangci-lint run`
- **Naming:** `MixedCaps` (no underscores), -er suffix for interfaces

**golangci-lint (.golangci.yml):**
```yaml
linters:
  enable:
    - gofmt
    - goimports
    - govet
    - errcheck
    - staticcheck
    - gosimple
    - ineffassign
    - unused
```

## Common Patterns

**HTTP Handler:**
```go
type Handler struct {
    service Service
}

func (h *Handler) HandleUser(w http.ResponseWriter, r *http.Request) {
    user, err := h.service.GetUser(r.Context(), id)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    json.NewEncoder(w).Encode(user)
}
```

**Service Layer:**
```go
type Service struct {
    repo Repository
}

func (s *Service) GetUser(ctx context.Context, id string) (*User, error) {
    return s.repo.FindByID(ctx, id)
}
```

**Error Handling:**
```go
import "fmt"

func Process(id string) error {
    data, err := fetch(id)
    if err != nil {
        return fmt.Errorf("failed to fetch %s: %w", id, err)
    }
    return nil
}

// Check error types
if errors.Is(err, ErrNotFound) { }
var validationErr *ValidationError
if errors.As(err, &validationErr) { }
```

**Table-Driven Tests:**
```go
func TestFunction(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    int
        wantErr bool
    }{
        {"valid", "test", 4, false},
        {"empty", "", 0, false},
        {"error", "bad", 0, true},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Function(tt.input)
            if (err != nil) != tt.wantErr {
                t.Errorf("error = %v, wantErr %v", err, tt.wantErr)
            }
            if got != tt.want {
                t.Errorf("got %v, want %v", got, tt.want)
            }
        })
    }
}
```

**Context Usage:**
```go
func Process(ctx context.Context, data string) error {
    // Check cancellation
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }
    
    // Pass context downstream
    return downstream(ctx, data)
}
```

## Development Workflow

**Commits:** Conventional format (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`)

**Branching:** `feature/[name]`, `fix/[name]`, `refactor/[name]`

**PR Checklist:**
- [ ] Formatted: `go fmt ./...`
- [ ] Imports organized: `goimports -w .`
- [ ] No vet warnings: `go vet ./...`
- [ ] No lint issues: `golangci-lint run`
- [ ] Tests pass: `go test -race ./...`
- [ ] No ignored errors
- [ ] Documentation on public APIs

## Coding Conventions

- Use interfaces for dependency injection
- Always check errors (don't ignore)
- Add context to errors with `fmt.Errorf("...: %w", err)`
- Use context for cancellation/timeouts
- Keep functions small and focused
- One package per directory
- Pass large structs as pointers
- [Add project-specific conventions]

## Makefile Example

```makefile
.PHONY: build test lint fmt

build:
	go build -o bin/app ./cmd/app

test:
	go test -v -race ./...

lint:
	golangci-lint run

fmt:
	go fmt ./...
	goimports -w .

check: fmt lint test
```

## Project-Specific Notes

[Add special instructions, env vars, database setup, deployment, etc.]
