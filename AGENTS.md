# AGENTS.md

This file provides guidance to AI coding agents when working with the Curvine codebase.

## Project Overview

**Curvine** is a high-performance distributed cache system written in Rust. It serves as an acceleration layer in front of object storage services (S3, OSS, GCS, Azure Blob, HDFS), providing POSIX-compatible filesystem access via FUSE mount, HDFS protocol support, and S3-compatible gateway access.

### Name Origin

The name "Curvine" derives from "Curvature Engine" - a fictional spacecraft accelerator from the novel *The Three-Body Problem*, symbolizing extreme performance.

### Key Capabilities

- **Multi-Cloud Storage**: Supports S3, Alibaba OSS, Azure Blob, GCS, Tencent COS, HDFS
- **POSIX Semantics**: Full filesystem compatibility via custom FUSE implementation
- **S3/HDFS Protocols**: Compatible with existing AI/ML and big data ecosystems
- **Multi-Tier Caching**: Memory, SSD, and HDD cache tiers
- **Raft Consensus**: Metadata durability and high availability for master nodes
- **Zero-Copy I/O**: Uses `splice`/pipe for efficient data transfer
- **Kubernetes Native**: CSI driver and Fluid integration for cloud-native deployments

## Technology Stack

### Core Technologies

| Component | Technology |
|-----------|------------|
| Language | Rust 1.86+ (toolchain pinned to 1.92.0) |
| Async Runtime | Tokio |
| RPC Framework | Custom `orpc` (zero-copy, pipe-based) |
| Consensus | Raft (raft-rs crate) |
| Metadata Storage | RocksDB |
| Web Framework | Axum 0.7 (workspace), Axum 0.8 (S3 gateway) |
| Protocol Buffers | prost |
| Build System | Cargo + Make + shell scripts |

### Storage Backend Support (UFS)

UFS (Underlying Filesystem) backends are compile-time Cargo features:

| Backend | Feature Flag | Notes |
|---------|--------------|-------|
| Amazon S3 | `opendal-s3` | Default backend |
| Alibaba OSS | `opendal-oss` | Via OpenDAL |
| Azure Blob | `opendal-azblob` | Via OpenDAL |
| Google Cloud Storage | `opendal-gcs` | Via OpenDAL |
| Tencent COS | `opendal-cos` | Via OpenDAL |
| HDFS (native) | `opendal-hdfs` | Requires JNI/JDK |
| WebHDFS | `opendal-webhdfs` | No JNI required |
| OSS-HDFS | `oss-hdfs` | JindoSDK-based |

### Language Bindings

- **Java SDK**: JNI-based, built with Maven (JDK 1.8+)
- **Python SDK**: PyO3-based bindings
- **Go**: CSI driver for Kubernetes

## Project Structure

```
curvine/
├── Cargo.toml              # Workspace root configuration
├── Makefile                # Main build orchestration
├── rust-toolchain.toml     # Rust version pinning (1.92.0)
├── rustfmt.toml            # Code formatting rules
├── clippy.toml             # Linting configuration
├── package.json            # Node.js dependencies for commitlint
├── commitlint.config.js    # Commit message validation
│
├── orpc/                   # Custom async RPC framework
│   └── src/
│       ├── lib.rs          # Frame protocol, networking
│       ├── metrics.rs      # RPC metrics collection
│       ├── log/            # Logging infrastructure
│       └── sync/           # Synchronization primitives
│
├── curvine-common/         # Shared types and core abstractions
│   ├── src/
│   │   ├── fs/             # Filesystem traits (FileSystem, Reader, Writer)
│   │   ├── raft/           # Raft consensus implementation
│   │   │   ├── storage/    # LogStorage, AppStorage traits
│   │   │   └── rocks/      # RocksDB-based implementations
│   │   ├── conf.rs         # ClusterConf, TOML configuration
│   │   └── proto/          # Protobuf definitions
│   └── proto/              # .proto files (master, worker, raft, etc.)
│
├── curvine-server/         # Master and Worker node implementations
│   └── src/
│       ├── bin/            # Binary entry points
│       ├── master/         # Master node logic
│       │   ├── fs/         # Filesystem metadata operations
│       │   │   └── policy/ # Worker placement policies
│       │   ├── journal/    # Raft journal management
│       │   └── worker_manager.rs
│       ├── worker/         # Worker node logic
│       │   ├── block/      # Block storage management
│       │   ├── handler/    # Read/Write/Batch handlers
│       │   └── replication.rs
│       └── test/           # MiniCluster for integration tests
│
├── curvine-client/         # Client library
│   └── src/
│       ├── fs/             # CurvineFileSystem, UnifiedFileSystem
│       ├── reader/         # BlockReader implementations
│       └── writer/         # BlockWriter implementations
│
├── curvine-ufs/            # Underlying Filesystem abstraction
│   └── src/
│       └── backend/        # OpenDAL-based backend implementations
│
├── curvine-fuse/           # FUSE filesystem layer (Linux only)
├── curvine-s3-gateway/     # S3-compatible object gateway (Linux only)
├── curvine-web/            # Web management API + React frontend
│   └── webui/              # React-based web UI
│
├── curvine-cli/            # `cv` command-line tool
├── curvine-libsdk/         # JNI bindings and language SDKs
│   ├── java/               # Maven-based Java SDK
│   ├── python/             # Python bindings
│   └── src/                # Rust JNI code
│
├── curvine-tests/          # Integration tests and benchmarks
│   ├── tests/              # Integration test files
│   ├── src/bin/            # curvine-bench binary
│   └── regression/         # Regression test server
│
├── curvine-csi/            # Kubernetes CSI driver (Go)
│   ├── pkg/                # Go packages
│   └── deploy/             # Kubernetes manifests
│
├── curvine-docker/         # Docker build configurations
│   ├── compile/            # Compilation images (Rocky9, Ubuntu22, etc.)
│   ├── deploy/             # Runtime deployment images
│   └── fluid/              # Fluid (Kubernetes) integration images
│
├── build/                  # Build scripts and utilities
│   ├── build.sh            # Main build script
│   ├── pre-commit.sh       # Code formatting and linting
│   ├── check-env.sh        # Environment validation
│   ├── bin/                # Runtime shell scripts
│   └── tests/              # Test scripts
│
├── etc/                    # Configuration templates
│   └── curvine-cluster.toml
│
└── .github/workflows/      # CI/CD pipelines
```

## Build Commands

### Prerequisites

- **GCC**: 10+
- **Rust**: 1.86+ (see rust-toolchain.toml)
- **Protobuf**: 3.x
- **Maven**: 3.8+ (for Java SDK)
- **LLVM**: 12+
- **FUSE**: libfuse2 or libfuse3 dev packages
- **JDK**: 1.8+ (OpenJDK or Oracle)
- **npm**: 9+ (for web UI)
- **Python**: 3.7+

### Quick Build

```bash
# Build all modules (release mode, default UFS: opendal-s3)
make build

# Build core only (server + client + cli)
make build ARGS="-p core"

# Build in debug mode
make build ARGS="-d"

# Build with specific UFS backends
make build ARGS="--ufs opendal-s3 --ufs opendal-oss"

# Build with HDFS support (requires JNI/JDK)
make build-hdfs

# Build with WebHDFS support only
make build-webhdfs
```

### Code Quality

```bash
# Format code (clippy --fix + cargo fmt)
make format

# Run arbitrary cargo commands
make cargo ARGS="test --verbose"

# Check build environment dependencies
make check-env
```

### Build Output

Build artifacts are placed in `build/dist/`:
- `bin/` - Shell scripts for cluster management
- `lib/` - Compiled binaries
- `conf/` - Configuration files
- `webui/` - Web interface (if built)

### Docker Builds

```bash
# Build runtime Docker image from source
make docker-build

# Build compilation Docker image
make docker-build-compile

# Compile in Docker container
make docker-compile

# Build Fluid (Kubernetes) images
make docker-build-fluid
```

### Distribution Packaging

```bash
# Build and create distribution package
make dist

# Create distribution with specific version
RELEASE_VERSION=v1.0.0 make dist
```

## Testing

### Unit Tests

```bash
# Run tests for a specific crate
cargo test -p curvine-server
cargo test -p curvine-common
cargo test -p curvine-client
cargo test -p orpc

# Run a single test by name
cargo test -p curvine-server -- inode_test
```

### Integration Tests

Integration tests use `MiniCluster` (in-process master+worker cluster):

```bash
# Run integration tests
cargo test -p curvine-tests

# Run S3 gateway tests
cargo test -p curvine-s3-gateway
```

**Note:** FUSE tests (`fuse_test.rs`) require a real running cluster and `--privileged` mode when containerized.

### Benchmarks

```bash
# Run benchmarks using curvine-bench binary
cargo run -p curvine-tests --bin curvine-bench -- --help
```

### Regression Tests

```bash
# Start regression test server (web portal at http://localhost:5002/result)
python3 curvine-tests/regression/build-server.py
```

## Code Style Guidelines

### Formatting

Configuration in `rustfmt.toml`:
- Max width: 100 characters
- Tab spaces: 4 (soft tabs)
- Newline style: Unix

### Linting

Configuration in `clippy.toml`:
- `allow-mixed-uninlined-format-args = true`

Pre-commit script (`build/pre-commit.sh`):
```bash
cargo clippy --release --fix --all-targets --allow-dirty --allow-staged --allow-no-vcs -- --deny warnings --allow clippy::uninlined-format-args
cargo fmt
```

**Important:** Clippy warnings are treated as errors. The `clippy::uninlined-format-args` lint is explicitly allowed.

### Commit Convention

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/) with a mandatory issue ID:

```
<type>[optional scope]: <description> (#issue-id)
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`, `revert`

**Examples:**
- ✅ `feat: add user authentication system (#123)`
- ✅ `fix: resolve memory leak in storage worker (#456)`
- ❌ `fix: resolve memory leak` (missing issue ID)
- ❌ `feat: Add new feature (#123)` (subject starts with uppercase)

Validate locally:
```bash
npm install
npm run commitlint
```

## Architecture Details

### Master Node (`curvine-server/src/master/`)

- **`JournalSystem`**: Central coordinator wrapping Raft (`MetaRaftJournal`), `MasterFilesystem`, `WorkerManager`, `MountManager`, `QuotaManager`, and `JobManager`
- **`MasterFilesystem`**: Handles filesystem metadata operations, delegates to `FsDir` and `WorkerManager`
- **`FsDir`**: In-memory inode tree (`InodeFile`, `InodeDir`) persisted via `RocksInodeStore`
- **Worker Placement Policies**: `LoadBasedWorkerPolicy`, `RoundRobinWorkerPolicy`, `RandomWorkerPolicy`, `LocalWorkerPolicy`
- **Journal**: Raft log entries encode metadata mutations; snapshots serialize inode tree + block map

### Worker Node (`curvine-server/src/worker/`)

- **`BlockActor`**: Manages local block storage with tiered storage (`StoragePolicy`)
- **Handlers**: `ReadHandler`, `WriteHandler`, `BatchWriteHandler` implement block data protocol
- **`WorkerReplicationManager`**: Asynchronous block replication between workers

### Client (`curvine-client/src/`)

- **`CurvineFileSystem`**: Direct cluster client (metadata from master, data from workers)
- **`UnifiedFileSystem`**: Wraps `CurvineFileSystem` with UFS fallback for cache misses
- **Block I/O**: `BlockReader`/`BlockWriter` with local (short-circuit) and remote variants
- **`FsReaderParallel`**: Concurrent block fetching for improved throughput

### Data Flow

**Read Path:**
```
Client → Master (get block locations) → Worker(s) (stream block data, zero-copy via splice/pipe)
```

**Write Path:**
```
Client → Master (allocate blocks) → Worker(s) (stream data) → Master (complete file)
```

**Cache Miss (UnifiedFileSystem):**
```
Client → Master (miss) → UFS load job → Worker fetches from UFS → Client reads from worker
```

### Key Abstractions

- **`FileSystem` trait** (`curvine-common/src/fs/filesystem.rs`): Implemented by `CurvineFileSystem`, `UnifiedFileSystem`
- **`AppStorage` / `LogStorage` traits** (`curvine-common/src/raft/storage/`): Raft storage abstraction
- **`RpcMessage` / `RpcFrame`** (`orpc/src/`): Custom binary protocol with zero-copy payload support
- **`MiniCluster`** (`curvine-server/src/test/mini_cluster.rs`): In-process cluster for integration tests

## Configuration

Configuration uses TOML format. Main file: `etc/curvine-cluster.toml` (copied to `build/dist/conf/`).

Key configuration sections:
- `master` - Master node settings (meta_dir, logging, TTL)
- `journal` - Raft consensus configuration (addresses, journal_dir)
- `worker` - Worker node settings (data_dir, storage tiers, S3 gateway)
- `client` - Client behavior settings
- `fuse` - FUSE mount options
- `s3_gateway` - S3 gateway listen address and performance tuning
- `log` - Global logging configuration

## CI/CD Workflows

GitHub Actions workflows (`.github/workflows/`):

| Workflow | Purpose |
|----------|---------|
| `build.yml` | Main compile and test pipeline |
| `build-compile-image.yml` | Build Docker compilation images |
| `build-runtime-image.yml` | Build runtime Docker images |
| `build-java-sdk.yml` | Build and publish Java SDK |
| `build-csi-image.yml` | Build CSI driver images |
| `build-fluid-image.yml` | Build Fluid integration images |
| `pr-title-check.yml` | Validate PR titles |
| `release.yml` | Release automation |

The CI uses `ghcr.io/curvineio/curvine-compile:latest` as the build container.

## Deployment Options

### Bare Metal / VM

Use shell scripts in `build/dist/bin/`:
```bash
# Start master
bin/curvine-master.sh start

# Start worker
bin/curvine-worker.sh start

# Mount FUSE
bin/curvine-fuse.sh start
```

### Docker

Pre-built images available at `ghcr.io/curvineio/curvine:latest`.

### Kubernetes

- **CSI Driver**: `curvine-csi/` for direct PV provisioning
- **Fluid Integration**: `curvine-docker/fluid/` for dataset caching

## Security Considerations

- Security vulnerabilities should be reported privately to curvine86@gmail.com
- Do not report security issues through public GitHub issues
- Response timeline: Acknowledgment within 5 business days, detailed response within 15 business days
- Follow the principle of least privilege for deployments
- Keep software updated to latest releases

## Development Tips

1. **Use MiniCluster for testing**: Most integration tests use `MiniCluster` to spin up an in-process cluster. See `curvine-server/src/test/mini_cluster.rs`

2. **Feature flags for UFS**: When adding new storage backends, add corresponding feature flags in both `curvine-ufs` and `curvine-client`

3. **FUSE is Linux-only**: The FUSE module and S3 gateway are compiled conditionally with `cfg(target_os = "linux")`

4. **Protocol Buffers**: When modifying `.proto` files, run `cargo build` to regenerate Rust code via `prost-build`

5. **Java SDK Build**: Requires Maven and JDK. Native library (.so/.dll) is copied to `curvine-libsdk/java/native/` before Maven build

6. **Tracing**: The project uses both `log` and `tracing` crates. `orpc` has custom tracing infrastructure in `orpc/src/log/`

## License

Apache License 2.0 - See LICENSE file for details.
