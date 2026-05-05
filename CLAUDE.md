# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
go test ./...                           # Run all tests
go test -run ^TestAlpha$                # Validate alphabetical ordering in README
go test -run ^TestStaleRepository$      # Audit stale repos (requires GITHUB_TOKEN)
go run main.go                          # Generate static site to out/
```

`GITHUB_TOKEN` env var is required for stale repository checks and PR quality validation. The generated `out/` directory is not committed.

## Architecture

`README.md` is the single source of truth for the curated list. `main.go` parses it and generates a static site.

- **`main.go`**: Reads `README.md`, fetches GitHub metadata per entry, and renders category pages via templates in `tmpl/` to `out/`.
- **`pkg/markdown`**: Converts README Markdown to HTML using `goldmark`.
- **`pkg/slug`**: Generates URL slugs for category page filenames.
- **`main_test.go`**: Validates README structure — alphabetical order per category, link format (`* [Name](url) - Description.`), description ends with period.
- **`stale_repositories_test.go`**: Queries GitHub API to detect archived/inactive repos and opens GitHub issues for them.
- **`maturity_test.go`**: Quality checks on listed packages.

Netlify deploys the `out/` directory on pushes to `main`. CI workflows in `.github/workflows/` run tests and PR quality validation automatically.

## List Editing Rules

- One item per PR; alphabetical order within categories is mandatory.
- Descriptions must be concise, non-promotional, and end with a period.
- Categories need at least 3 entries.
- Required quality bar: open source license, `go.mod`, at least one `vX.Y.Z` release, active maintenance, ≥80% test coverage for non-data packages (≥90% for data packages).
