# Contributing to Symphony

Thank you for your interest in contributing to Symphony! This guide covers the
development workflow for the **Rust implementation** (GitHub Issues + Claude Code CLI).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Development Setup](#development-setup)
- [Building and Testing](#building-and-testing)
- [Code Style](#code-style)
- [Submitting Changes](#submitting-changes)
- [Issue and PR Conventions](#issue-and-pr-conventions)
- [License](#license)

## Prerequisites

- **Rust 1.75+** — install via [rustup](https://rustup.rs/)
- **Git**
- **GitHub CLI (`gh`)** — optional but recommended for PR workflows

Install the required Rust components:

```bash
rustup component add rustfmt clippy
```

## Development Setup

1. **Fork and clone** the repository:

   ```bash
   git clone https://github.com/<your-username>/cc-symphony.git
   cd cc-symphony
   ```

2. **Build** the project:

   ```bash
   cd rust
   cargo build
   ```

3. **Verify** everything works:

   ```bash
   cargo test
   ```

## Building and Testing

All Rust commands should be run from the `rust/` directory.

### Build

```bash
# Default features
cargo build

# With optional HTTP server feature
cargo build --features http-server
```

### Test

```bash
# Run all tests (default features)
cargo test

# Run tests with the http-server feature
cargo test --features http-server

# Run a specific test
cargo test <test_name>
```

### Feature Flags

| Feature          | Description                          |
|------------------|--------------------------------------|
| `github-issues`  | GitHub Issues tracker (default)      |
| `github-projects`| GitHub Projects tracker              |
| `http-server`    | HTTP server via Axum (optional)      |

## Code Style

We enforce consistent style through **rustfmt** and **clippy**. CI will reject
PRs that fail either check.

### Format

```bash
cargo fmt --check   # verify formatting
cargo fmt           # auto-format
```

### Lint

```bash
# Default features
cargo clippy -- -D warnings

# All features
cargo clippy --features http-server -- -D warnings
```

### Guidelines

- Follow standard Rust naming conventions (`snake_case` for functions/variables,
  `CamelCase` for types).
- Keep public API surfaces documented with `///` doc comments.
- Prefer returning `Result` over panicking.
- Write unit tests alongside the code they test (in `#[cfg(test)]` modules).

## Submitting Changes

1. **Create a branch** from `main`:

   ```bash
   git checkout -b my-feature main
   ```

2. **Make your changes** — keep commits focused and atomic.

3. **Run checks locally** before pushing:

   ```bash
   cargo fmt --check
   cargo clippy -- -D warnings
   cargo test
   ```

4. **Push** your branch and open a pull request against `main`:

   ```bash
   git push origin my-feature
   gh pr create
   ```

5. Fill in the **PR template** (Context, TL;DR, Summary, Alternatives, Test Plan).

6. Address review feedback. Once approved, the PR will be merged.

## Issue and PR Conventions

### Issues

- Use clear, descriptive titles.
- Include steps to reproduce for bug reports.
- Label issues appropriately (e.g., `bug`, `enhancement`, `documentation`).

### Pull Requests

- Keep PRs small and focused on a single concern.
- Reference related issues (e.g., `Closes #42`).
- Fill in all sections of the PR template:
  - **Context** — why the change is needed (≤ 240 chars)
  - **TL;DR** — what changed in plain language (≤ 120 chars)
  - **Summary** — bullet-point details
  - **Alternatives** — what else was considered
  - **Test Plan** — how to verify the change
- Ensure CI passes (build, tests, clippy) before requesting review.

### Commit Messages

- Use the imperative mood: "Add feature" not "Added feature".
- Keep the subject line under 72 characters.
- Reference issues when relevant: `Fix login timeout (#15)`.

## License

Symphony is licensed under the [Apache License 2.0](LICENSE). By contributing,
you agree that your contributions will be licensed under the same terms.

See [NOTICE](NOTICE) for additional attribution information.
