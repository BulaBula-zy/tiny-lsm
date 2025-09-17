# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Tiny-LSM is an educational C++20 project implementing a key-value database with LSM-tree storage engine. The project is partly compatible with Redis RESP protocol and can replace redis-server for basic operations.

Key components:
- **LSM Engine** (`include/lsm/engine.h`, `src/lsm/engine.cpp`): Core LSM-tree implementation with transaction support
- **MemTable** (`include/memtable/`, `src/memtable/`): In-memory storage using skip lists
- **SST** (`include/sst/`, `src/sst/`): Sorted String Tables for persistent storage
- **WAL** (`include/wal/`, `src/wal/`): Write-Ahead Logging for durability
- **Redis Wrapper** (`include/redis_wrapper/`, `src/redis_wrapper/`): RESP protocol compatibility layer
- **Transactions** (`include/lsm/transaction.h`): MVCC with isolation levels (Read Uncommitted, Read Committed, Repeatable Read)

## Build System and Commands

The project uses **xmake** as the build system. All commands should be run from the repository root.

### Essential Commands

```bash
# Build the entire project
xmake

# Run example program
xmake run example

# Run specific tests
xmake run test_lsm
xmake run test_skiplist
xmake run test_memtable

# Run all tests
xmake run-all-tests

# Run Redis-compatible server
xmake run server

# Install shared library
xmake install --root lsm_shared

# Build in different modes
xmake f -m debug    # Debug mode (adds LSM_DEBUG define)
xmake f -m release  # Release mode  
xmake f -m coverage # Coverage mode (adds --coverage flags)
```

### Python SDK

```bash
cd sdk
./build_python_sdk.sh
```

### Testing and Coverage

```bash
# Run coverage analysis
./test_coverage.sh
```

This script:
1. Cleans build directory
2. Configures for coverage mode
3. Runs all tests
4. Generates coverage report in `coverage-report/`

## Architecture

### Core Data Flow
1. **Writes**: Data goes to MemTable (skip list) → WAL for durability → SST files when MemTable is full
2. **Reads**: Check MemTable first → Search SST files in level order
3. **Compaction**: Background process merges SST files across levels to optimize storage

### Key Classes
- `LSM`: High-level interface for key-value operations
- `LSMEngine`: Core engine managing MemTable, SST files, and compaction
- `MemTable`: In-memory storage backed by skip lists
- `SST`: Immutable sorted files with block-based storage and bloom filters
- `TranContext`: Transaction context with MVCC support
- `RedisWrapper`: RESP protocol implementation

### Configuration
Configuration is managed via `config.toml` with sections for:
- `[lsm.core]`: Memory limits, block sizes, level ratios
- `[lsm.cache]`: Block cache settings
- `[redis]`: Redis compatibility prefixes and separators
- `[bloom_filter]`: Bloom filter parameters

### File Organization
```
include/           # Header files organized by component
src/              # Implementation files mirroring include structure
test/             # Unit tests for each component
example/          # Example programs
server/           # Redis-compatible server implementation
sdk/              # Python SDK and bindings
```

## Development Notes

### Testing
Individual component tests are available as separate targets (e.g., `test_block`, `test_sst`). Use `xmake run-all-tests` to run the complete test suite.

### Redis Compatibility
The server implements a subset of Redis commands. Supported operations are documented in the README. Command implementations are in `src/redis_wrapper/redis_wrapper.cpp`.

### Transaction Isolation
The system supports MVCC transactions with configurable isolation levels. Default is Repeatable Read. Each operation includes a transaction ID for versioning.