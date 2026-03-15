# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Curvine is a high-performance distributed cache system written in Rust. It sits in front of object storage (S3, OSS, GCS, Azure Blob, HDFS) and provides POSIX, HDFS, and S3-compatible access via a FUSE mount, client library, or gateway. The system uses a master-worker architecture with Raft consensus for metadata durability.

## Build Commands

```bash
# Build all modules (release mode, default UFS: opendal-s3)
make build

# Build core only (server + client + cli)
make build ARGS="-p core"

# Build in debug mode
make build ARGS="-d"

# Build with specific UFS backends
make build ARGS="--ufs opendal-s3 --ufs opendal-oss"

# Build with HDFS (requires JNI/JDK)
make build-hdfs

# Format code (clippy --fix + cargo fmt)
make format

# Run arbitrary cargo commands
make cargo ARGS="test --verbose"

# Check build environment dependencies
make check-env
```

Build output goes to `build/dist/`. Build script is `build/build.sh` (accepts the same flags as `ARGS`).

UFS backends are compile-time Cargo features. Available: `opendal-s3`, `opendal-oss`, `opendal-gcs`, `opendal-azblob`, `opendal-cos`, `opendal-hdfs`, `opendal-webhdfs`, `oss-hdfs`.

## Testing

```bash
# Run tests for a specific crate
cargo test -p curvine-server
cargo test -p curvine-common
cargo test -p curvine-client
cargo test -p orpc

# Run a single test by name
cargo test -p curvine-server -- inode_test

# Run integration tests (require a running cluster; use MiniCluster for in-process)
cargo test -p curvine-tests

# Run S3 gateway tests
cargo test -p curvine-s3-gateway

# Regression test server (web portal at http://localhost:5002/result)
python3 curvine-tests/regression/build-server.py
```

Most integration tests in `curvine-tests/tests/` use `MiniCluster` (defined in `curvine-server/src/test/mini_cluster.rs`) to spin up an in-process master+worker cluster. FUSE tests (`fuse_test.rs`) require a real running cluster and `--privileged` mode when containerized.

## Code Style / Linting

The pre-commit script (`build/pre-commit.sh`) runs:
```bash
cargo clippy --release --fix --all-targets --allow-dirty --allow-staged --allow-no-vcs -- --deny warnings --allow clippy::uninlined-format-args
cargo fmt
```

Clippy warnings are treated as errors. The `clippy::uninlined-format-args` lint is explicitly allowed.

## Commit Convention

All commits must follow Conventional Commits with a mandatory issue ID:
```
<type>[optional scope]: <description> (#issue-id)
```
Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`, `revert`.

## Architecture

### Workspace Crates

| Crate | Role |
|---|---|
| `orpc` | Custom async RPC framework; foundational layer used by all other crates. Owns networking, framing, metrics, logging, sync primitives, and the pipe-based zero-copy I/O. |
| `curvine-common` | Shared types, config structs (TOML-based `ClusterConf`), Raft implementation (`RaftJournal`, `RaftNode`), RocksDB wrappers, filesystem traits (`FileSystem`, `Reader`, `Writer`), and protobuf-generated state types. |
| `curvine-server` | Master and Worker node implementations (both run from the same binary). |
| `curvine-client` | Client-side filesystem logic. |
| `curvine-ufs` | Underlying Filesystem (UFS) abstraction with pluggable OpenDAL-based backends. |
| `curvine-fuse` | FUSE filesystem layer (Linux-only). Custom FUSE implementation (no libfuse userspace dependency beyond kernel API). |
| `curvine-s3-gateway` | S3-compatible object gateway (Axum 0.8, independent of workspace Axum version). Linux-only; compiled into `curvine-server` via `cfg(target_os = "linux")`. |
| `curvine-web` | Axum-based web management API + React frontend (built separately with npm). |
| `curvine-cli` | `cv` command-line tool. |
| `curvine-libsdk` | JNI-based Java SDK + Python bindings. Built with Maven for the Java JAR. |
| `curvine-tests` | Integration tests (`MiniCluster`) and benchmarks (`curvine-bench` binary). |

### Master Node (curvine-server/src/master/)

- **`JournalSystem`**: The central coordinator. Wraps Raft (`MetaRaftJournal = RaftJournal<RocksLogStorage, JournalLoader>`), `MasterFilesystem`, `WorkerManager`, `MountManager`, `QuotaManager`, and `JobManager`.
- **`MasterFilesystem`**: Handles all filesystem metadata operations. Delegates to `FsDir` (inode tree) and `WorkerManager` (block placement).
- **`FsDir`**: In-memory inode tree with inode types `InodeFile` and `InodeDir`. Persisted via `RocksInodeStore`.
- **Worker placement policies**: `LoadBasedWorkerPolicy`, `RoundRobinWorkerPolicy`, `RandomWorkerPolicy`, `LocalWorkerPolicy` (in `master/fs/policy/`).
- **Journal**: Raft log entries encode metadata mutations; `JournalLoader` replays them as `AppStorage`. Snapshots serialize the full inode tree + block map.

### Worker Node (curvine-server/src/worker/)

- **`BlockActor`**: Manages local block storage. Blocks can reside in memory, SSD, or HDD tiers (`StoragePolicy`).
- **Read/Write handlers**: `ReadHandler`, `WriteHandler`, `BatchWriteHandler` implement the block data protocol on top of `orpc` frames.
- **Replication**: `WorkerReplicationManager` handles asynchronous block replication between workers.

### Client (curvine-client/src/)

- **`CurvineFileSystem`**: Direct Curvine cluster client. Contacts master via RPC for metadata, then contacts workers directly for block data.
- **`UnifiedFileSystem`**: Wraps `CurvineFileSystem` with transparent fallback to UFS (underlying object storage) for cache misses.
- **Block I/O**: `BlockReader`/`BlockWriter` have local (short-circuit, same-node) and remote variants. Parallel reader (`FsReaderParallel`) supports concurrent block fetching.

### Data Flow

Read: Client → Master (get block locations) → Worker(s) (stream block data, zero-copy via `splice`/pipe)

Write: Client → Master (allocate blocks) → Worker(s) (stream data) → Master (complete file)

Cache miss (UnifiedFileSystem): Client → Master (miss) → UFS load job dispatched → Worker fetches from UFS → Client reads from worker

### Key Abstractions

- **`FileSystem` trait** (`curvine-common/src/fs/filesystem.rs`): Implemented by `CurvineFileSystem`, `UnifiedFileSystem`, and test stubs.
- **`AppStorage` / `LogStorage` traits** (`curvine-common/src/raft/storage/`): Raft storage abstraction. `RocksLogStorage` is the production implementation.
- **`RpcMessage` / `RpcFrame`** (`orpc/src/`): Custom binary protocol. Header + optional protobuf body + optional raw data payload (for zero-copy block transfer).
- **`MiniCluster`** (`curvine-server/src/test/mini_cluster.rs`): Spins up N masters + M workers in-process for integration tests. Used extensively in `curvine-tests/tests/` and `curvine-server/tests/`.

### Configuration

TOML-formatted. Main file: `etc/curvine-cluster.toml` (copied to `build/dist/conf/`). Config is parsed into `ClusterConf` which contains `MasterConf`, `WorkerConf`, `ClientConf`, `JournalConf`, `FuseConf`, `UfsConf`, and `JobConf`.
