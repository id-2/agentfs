# AgentFS - AI Assistant Guide

This document provides comprehensive information about the AgentFS codebase structure, development workflows, and conventions specifically designed for AI assistants working on this project.

## Project Overview

AgentFS is a filesystem designed specifically for AI agents. It provides a SQLite-based storage system that combines three essential components:

1. **Virtual Filesystem** - POSIX-like filesystem with Unix inode design
2. **Key-Value Store** - Simple storage for agent state and context
3. **Tool Call Audit Trail** - Debugging and analysis of agent tool invocations

**Status:** ALPHA - Use only for development, testing, and experimentation.

## Repository Structure

```
agentfs/
├── agentfs/              # Rust CLI binary
│   ├── src/
│   │   └── main.rs      # Main CLI entry point
│   ├── tests/           # Integration tests
│   └── Cargo.toml       # Rust dependencies
│
├── sandbox/             # Reverie-based sandbox library
│   ├── src/
│   │   ├── lib.rs       # Library exports
│   │   ├── sandbox/     # Sandbox implementation
│   │   ├── syscall/     # System call handling
│   │   └── vfs/         # Virtual filesystem layer
│   └── Cargo.toml
│
├── sdk/                 # Multi-language SDKs
│   ├── typescript/      # TypeScript/JavaScript SDK
│   │   ├── src/
│   │   │   ├── index.ts      # Main exports
│   │   │   ├── filesystem.ts # Filesystem API
│   │   │   ├── kvstore.ts    # Key-value API
│   │   │   └── toolcalls.ts  # Tool calls API
│   │   ├── tests/       # Vitest test suite
│   │   ├── examples/    # Usage examples
│   │   │   ├── filesystem/
│   │   │   ├── kvstore/
│   │   │   └── toolcalls/
│   │   └── package.json
│   │
│   └── rust/            # Rust SDK
│       ├── src/
│       └── Cargo.toml
│
├── .github/
│   └── workflows/       # CI/CD pipelines
│       ├── rust.yml     # Rust CI (format, clippy, test)
│       └── typescript.yml # TypeScript CI (build, test)
│
├── README.md            # Project overview
├── MANUAL.md            # User manual (CLI + SDK docs)
├── SPEC.md              # SQLite schema specification
└── CONTRIBUTING.md      # Contributor guide
```

## Technology Stack

### Rust Components (agentfs, sandbox, sdk/rust)

- **Language:** Rust (nightly toolchain required)
- **Key Dependencies:**
  - `reverie` - Deterministic execution sandbox (Facebook's Hermit fork)
  - `turso` - SQLite database (version 0.3.2)
  - `tokio` - Async runtime
  - `clap` - CLI argument parsing
  - `anyhow` - Error handling

- **Build System:** Cargo
- **Formatting:** `cargo fmt` (enforced in CI)
- **Linting:** `cargo clippy` (zero warnings policy)

### TypeScript Components (sdk/typescript)

- **Language:** TypeScript 5.3+
- **Runtime:** Node.js 20 or 22
- **Package Manager:** npm 10.9.0
- **Key Dependencies:**
  - `@tursodatabase/database` - SQLite interface (version 0.3.2)

- **Testing:** Vitest 4.0+
- **Build:** TypeScript compiler (tsc)

## Core Concepts

### 1. Agent Filesystem Specification

The filesystem is defined in **SPEC.md** and consists of four main SQL table groups:

**Tool Calls:**
- `tool_calls` - Audit log of tool invocations with parameters, results, and timing

**Virtual Filesystem:**
- `fs_inode` - File/directory metadata (mode, ownership, timestamps)
- `fs_dentry` - Directory entries mapping names to inodes
- `fs_data` - File content stored as BLOBs in chunks
- `fs_symlink` - Symbolic link targets

**Key-Value Store:**
- `kv_store` - Simple key-value pairs with JSON values

**Important Rules:**
- Root directory MUST be inode 1
- All timestamps are Unix epoch (seconds)
- Foreign key constraints MUST be enabled
- Tool calls table is insert-only (no updates/deletes)

### 2. Sandbox Architecture

The sandbox uses **Reverie** (Facebook's deterministic execution framework) to:
- Intercept all system calls
- Translate filesystem operations on `/agent/*` to SQLite queries
- Provide transparent POSIX filesystem interface
- Enable deterministic execution for testing

### 3. CLI Commands

```bash
# Initialize agent filesystem
agentfs init [--force] [FILENAME]

# Run program in sandbox
agentfs run [--strace] [--mount ...] <COMMAND> [ARGS]

# Filesystem operations
agentfs fs ls [PATH]
agentfs fs cat <PATH>
```

## Development Workflows

### Setting Up Development Environment

**For Rust development:**
```bash
# Install nightly Rust
rustup toolchain install nightly

# Install system dependencies (agentfs only)
cd agentfs && scripts/install-deps.sh

# Build
cargo build

# Run tests
cargo test

# Format code
cargo fmt

# Run linter
cargo clippy
```

**For TypeScript development:**
```bash
cd sdk/typescript

# Install dependencies
npm ci

# Build
npm run build

# Run tests
npm test

# Watch mode for development
npm run watch
npm run test:watch
```

### Testing

**Rust Tests:**
- Unit tests: `cargo test` in each workspace
- Integration tests: `agentfs/tests/all.sh`
- CLI tests are bash scripts that verify end-to-end functionality

**TypeScript Tests:**
- Framework: Vitest
- Location: `sdk/typescript/tests/`
- Coverage: `npm run test:coverage`
- UI mode: `npm run test:ui`

### Code Quality Standards

**Rust:**
- All code MUST pass `cargo fmt --check`
- All code MUST pass `cargo clippy` with zero warnings
- All tests MUST pass before merging
- Use `anyhow::Result` for error handling

**TypeScript:**
- Build MUST complete without errors
- All tests MUST pass
- Type definitions MUST be included in published package
- Follow existing code style in `src/`

### CI/CD Pipeline

**Rust CI (rust.yml):**
- Runs on: Ubuntu Latest
- Triggers: Push to main, Pull requests
- Matrix: agentfs, sdk/rust
- Steps:
  1. Format check (`cargo fmt --check`)
  2. Clippy (`cargo clippy -- -D warnings`)
  3. Build (`cargo build --verbose`)
  4. Unit tests (`cargo test --verbose`)
  5. Integration tests (`tests/all.sh` for agentfs)
  6. Feature check (`cargo check --all-features`)

**TypeScript CI (typescript.yml):**
- Runs on: Ubuntu Latest, macOS Latest
- Node versions: 20, 22
- Steps:
  1. Install dependencies (`npm ci`)
  2. Build (`npm run build`)
  3. Run tests (`npm test`)

### Git Workflow

**Branches:**
- `main` - Primary development branch
- Feature branches should follow pattern: `claude/claude-md-*` or similar descriptive names

**Commit Messages:**
- Use clear, concise commit messages
- Describe what changed and why
- Example: "Add support for symbolic links in VFS layer"

**Before Committing:**
```bash
# Rust
cargo fmt
cargo clippy
cargo test

# TypeScript
npm run build
npm test
```

## Key File Reference

### Documentation Files

| File | Purpose | Audience |
|------|---------|----------|
| `README.md` | Project overview, quick start | End users |
| `MANUAL.md` | Complete CLI and SDK documentation | End users, developers |
| `SPEC.md` | SQLite schema specification | Developers, implementers |
| `CONTRIBUTING.md` | Contributor setup | Contributors |
| `CLAUDE.md` | AI assistant guide (this file) | AI assistants |

### Configuration Files

| File | Purpose |
|------|---------|
| `agentfs/Cargo.toml` | CLI binary dependencies |
| `sandbox/Cargo.toml` | Sandbox library dependencies |
| `sdk/rust/Cargo.toml` | Rust SDK dependencies |
| `sdk/typescript/package.json` | TypeScript SDK dependencies |
| `agentfs/rust-toolchain.toml` | Rust toolchain specification |
| `sdk/typescript/tsconfig.json` | TypeScript compiler config |
| `sdk/typescript/vitest.config.ts` | Vitest test configuration |

### Important Source Files

**Rust:**
- `agentfs/src/main.rs` - CLI implementation (16KB)
- `sandbox/src/lib.rs` - Sandbox library exports
- `sandbox/src/vfs/` - Virtual filesystem implementation
- `sandbox/src/syscall/` - System call handlers

**TypeScript:**
- `sdk/typescript/src/index.ts` - Main SDK exports (1.6KB)
- `sdk/typescript/src/filesystem.ts` - Filesystem API (12KB)
- `sdk/typescript/src/kvstore.ts` - Key-value API (2.1KB)
- `sdk/typescript/src/toolcalls.ts` - Tool calls API (7.8KB)

## Common Tasks for AI Assistants

### Adding a New Feature

1. **Understand the specification** - Check SPEC.md for schema constraints
2. **Update the schema if needed** - Modify SPEC.md with new tables/fields
3. **Implement in sandbox** - Add system call handling in `sandbox/src/`
4. **Update SDK** - Add API methods in both Rust and TypeScript SDKs
5. **Add tests** - Unit tests in both SDKs, integration tests in `agentfs/tests/`
6. **Update documentation** - Update MANUAL.md with new functionality
7. **Add examples** - Create example in `sdk/typescript/examples/`

### Fixing a Bug

1. **Reproduce** - Create a test case that demonstrates the bug
2. **Identify layer** - Is it in the CLI, sandbox, or SDK?
3. **Fix** - Make the minimal change to fix the issue
4. **Test** - Ensure the test now passes
5. **Verify** - Run full test suite to avoid regressions

### Improving Documentation

1. **User-facing changes** - Update README.md or MANUAL.md
2. **Developer-facing changes** - Update SPEC.md or CONTRIBUTING.md
3. **Code examples** - Update examples in `sdk/typescript/examples/`
4. **Keep consistent** - Ensure all docs reflect the same version/features

### Responding to Test Failures

**Rust test failures:**
```bash
# Run specific test
cargo test test_name

# Run with output
cargo test -- --nocapture

# Run integration tests
cd agentfs && tests/all.sh
```

**TypeScript test failures:**
```bash
# Run specific test file
npm test -- filesystem.test.ts

# Run in watch mode for debugging
npm run test:watch

# Check with UI
npm run test:ui
```

## Code Patterns and Conventions

### Rust Patterns

**Error Handling:**
```rust
use anyhow::{Result, Context};

fn do_something() -> Result<()> {
    let value = some_operation()
        .context("Failed to perform operation")?;
    Ok(())
}
```

**Async Operations:**
```rust
#[tokio::main]
async fn main() -> Result<()> {
    // Async code here
    Ok(())
}
```

### TypeScript Patterns

**Async/Await:**
```typescript
async function operation(): Promise<void> {
    await agent.ready();
    // Perform operations
}
```

**Error Handling:**
```typescript
try {
    await agent.fs.readFile('/nonexistent');
} catch (error) {
    // Handle ENOENT and other errors
}
```

**JSON Serialization:**
```typescript
// KV store automatically handles JSON serialization
await agent.kv.set('key', { complex: 'object' });
const value = await agent.kv.get('key'); // Returns object
```

## Important Constraints and Gotchas

### Schema Constraints

1. **Root inode is sacred** - Inode 1 MUST always exist and be a directory
2. **Foreign keys required** - `PRAGMA foreign_keys = ON` is mandatory
3. **No orphan inodes** - Every inode (except root) must have at least one dentry
4. **Timestamps are integers** - Unix epoch in seconds, not milliseconds
5. **Mode encoding** - Use octal (e.g., `0o100644`) for file modes

### Sandbox Limitations

1. **System call interception** - Only works on Linux (Reverie requirement)
2. **Determinism** - Some non-deterministic operations may be restricted
3. **Performance** - SQLite queries for every file operation (acceptable trade-off)
4. **Mount point** - `/agent` is hardcoded as the virtual filesystem mount

### SDK Considerations

1. **Initialization** - Always wait for `agent.ready()` or let operations auto-wait
2. **Database locking** - SQLite allows only one writer at a time
3. **Connection closing** - Always call `agent.close()` when done
4. **Path format** - Paths must start with `/` (absolute paths only)
5. **Parent directories** - Automatically created by `writeFile()`

### Testing Considerations

1. **Isolation** - Each test should use a separate database (`:memory:` or temp file)
2. **Cleanup** - Close database connections in test teardown
3. **Timing** - Use Unix timestamps in seconds for tool call testing
4. **Cross-platform** - TypeScript tests run on Ubuntu AND macOS

## Version Information

- **Project Version:** 0.1.0 (alpha)
- **Specification Version:** 0.0
- **Turso Version:** 0.3.2
- **Minimum Node.js:** 20
- **Rust Toolchain:** nightly

## Security Considerations

1. **Not a security sandbox** - AgentFS provides filesystem isolation, not full security
2. **Network access** - Programs can still make network calls
3. **Database protection** - Treat agent.db files as sensitive data
4. **SQL injection** - SDK uses parameterized queries (safe)
5. **Input validation** - Path traversal is handled by the VFS layer

## Performance Notes

1. **SQLite overhead** - Every file operation requires database queries
2. **Chunked storage** - Large files stored in chunks in `fs_data` table
3. **Index usage** - Critical paths are indexed for performance
4. **Transaction batching** - Consider transactions for bulk operations
5. **Snapshotting** - Simply copy the `.db` file (single-file advantage)

## Getting Help

When encountering issues:

1. **Check SPEC.md** - For schema and design decisions
2. **Check MANUAL.md** - For CLI and SDK usage
3. **Check tests** - Examples of correct usage in `tests/` directories
4. **Check examples** - Working code in `sdk/typescript/examples/`
5. **Check CI logs** - See what checks are failing in GitHub Actions

## Quick Reference Commands

```bash
# Development setup
rustup toolchain install nightly
cd sdk/typescript && npm ci

# Run all tests
cd agentfs && ./tests/all.sh
cd sdk/typescript && npm test

# Format and lint
cargo fmt && cargo clippy
npm run build

# Create agent database
agentfs init myagent.db

# Run in sandbox
agentfs run /bin/bash

# Inspect database
agentfs fs ls /
agentfs fs cat /hello.txt

# Build CLI
cd agentfs && cargo build --release
```

## Additional Resources

- **Reverie Documentation:** https://github.com/facebookexperimental/reverie
- **Turso Documentation:** https://github.com/tursodatabase/turso
- **SQLite Documentation:** https://www.sqlite.org/docs.html
- **Vitest Documentation:** https://vitest.dev/

---

**Last Updated:** 2024-11-19
**For:** AI Assistants working on AgentFS
**Maintained By:** AgentFS Contributors
