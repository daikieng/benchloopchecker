# CLAUDE.md - AI Assistant Guide for benchloopchecker

This document provides guidance for AI assistants working on the benchloopchecker project.

## Project Overview

**benchloopchecker** is a Go-based tool for analyzing and checking benchmark loops. The project is licensed under MIT and maintained by Daiki Kubo.

## Repository Structure

```
benchloopchecker/
├── .gitignore          # Go-specific ignore patterns
├── LICENSE             # MIT License
├── CLAUDE.md           # This file - AI assistant guidance
└── (source files)      # Go source files (to be added)
```

## Development Setup

### Prerequisites

- Go 1.21+ (or latest stable version)
- Git

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd benchloopchecker

# Initialize Go module (if not already done)
go mod init github.com/daikieng/benchloopchecker

# Download dependencies
go mod tidy

# Build the project
go build ./...

# Run tests
go test ./...
```

## Code Conventions

### Go Style Guidelines

- Follow the official [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
- Use `gofmt` or `goimports` for formatting
- Run `go vet` to catch common mistakes
- Use meaningful variable and function names
- Keep functions focused and small
- Write table-driven tests where applicable

### File Organization

- Place main package in root or `cmd/` directory
- Put reusable packages in `pkg/` or `internal/`
- Keep test files alongside source files (`*_test.go`)
- Use `internal/` for packages not meant for external import

### Naming Conventions

- Use CamelCase for exported identifiers
- Use camelCase for unexported identifiers
- Acronyms should be all caps (e.g., `HTTPClient`, `URLParser`)
- Interface names should describe behavior (e.g., `Reader`, `Checker`)

## Common Commands

```bash
# Format code
go fmt ./...

# Run linter
go vet ./...

# Run tests with coverage
go test -cover ./...

# Build binary
go build -o benchloopchecker .

# Run benchmarks
go test -bench=. ./...
```

## Testing Guidelines

- Write unit tests for all exported functions
- Use table-driven tests for multiple test cases
- Name test functions as `TestFunctionName_Scenario`
- Use `t.Run()` for subtests
- Include both positive and negative test cases

Example test structure:
```go
func TestChecker_DetectsLoop(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    bool
    }{
        {"empty input", "", false},
        {"simple loop", "for i := 0; i < b.N; i++ {}", true},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // test implementation
        })
    }
}
```

## Git Workflow

### Branch Naming

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI assistant branches: `claude/<session-id>`

### Commit Messages

- Use imperative mood ("Add feature" not "Added feature")
- Keep first line under 72 characters
- Reference issues when applicable

### Before Committing

1. Run `go fmt ./...`
2. Run `go vet ./...`
3. Run `go test ./...`
4. Ensure all tests pass

## AI Assistant Guidelines

### When Working on This Project

1. **Read before editing**: Always read existing files before making modifications
2. **Run tests**: Execute `go test ./...` after making changes
3. **Format code**: Run `go fmt ./...` before committing
4. **Keep changes focused**: Make minimal, targeted changes
5. **Avoid over-engineering**: Don't add unnecessary abstractions

### Code Quality Checks

Before completing any task, verify:
- [ ] Code compiles: `go build ./...`
- [ ] Tests pass: `go test ./...`
- [ ] No vet warnings: `go vet ./...`
- [ ] Code is formatted: `go fmt ./...`

### Common Pitfalls to Avoid

- Don't ignore error returns in Go
- Avoid global state when possible
- Don't use `panic()` for normal error handling
- Remember to close resources (files, connections)
- Use `defer` for cleanup operations

## Dependencies

Dependencies are managed via Go modules (`go.mod`). When adding dependencies:

1. Use `go get <package>` to add new dependencies
2. Run `go mod tidy` to clean up unused dependencies
3. Commit both `go.mod` and `go.sum` files

## Project-Specific Notes

This project focuses on benchmark loop analysis. Key concepts:
- Go benchmark functions use `b.N` for iteration count
- Common patterns to detect: missing `b.ResetTimer()`, allocation in loops
- Static analysis of Go source code may use `go/ast` and `go/parser` packages

## Contact

- Author: Daiki Kubo
- License: MIT
