# Curvine 架构分析文档

## 目录

1. [系统概述](#1-系统概述)
2. [整体架构](#2-整体架构)
3. [核心组件详解](#3-核心组件详解)
4. [数据流分析](#4-数据流分析)
5. [关键技术决策](#5-关键技术决策)
6. [性能优化策略](#6-性能优化策略)
7. [部署架构](#7-部署架构)

---

## 1. 系统概述

### 1.1 什么是 Curvine

**Curvine** 是一个用 Rust 编写的高性能分布式缓存系统，设计目标是作为对象存储（S3、OSS、GCS、Azure Blob、HDFS）的前置加速层。它提供了 POSIX 兼容的文件系统访问、HDFS 协议支持和 S3 兼容的网关接口。

**命名由来**："Curvine" 源自《三体》中的"曲率引擎"，象征着极致的性能。

### 1.2 核心能力

| 能力 | 描述 |
|------|------|
| 多云存储支持 | S3、Alibaba OSS、Azure Blob、GCS、Tencent COS、HDFS |
| POSIX 语义 | 通过自定义 FUSE 实现提供完整的文件系统兼容性 |
| S3/HDFS 协议 | 兼容现有的 AI/ML 和大数据生态系统 |
| 多级缓存 | 内存、SSD、HDD 三级缓存策略 |
| Raft 共识 | 元数据持久化和高可用性 |
| 零拷贝 I/O | 使用 `splice`/pipe 实现高效数据传输 |
| Kubernetes 原生 | CSI 驱动和 Fluid 集成 |

---

## 2. 整体架构

### 2.1 架构概览

```mermaid
graph TB
    subgraph 客户端层
        A1[Rust API]
        A2[FUSE Mount]
        A3[Java/Python SDK]
        A4[S3 客户端]
    end

    subgraph 服务层
        B1[Master 节点<br/>元数据管理]
        B2[Worker 节点<br/>数据存储]
        B3[S3 Gateway]
        B4[Web UI]
    end

    subgraph 存储层
        C1[内存缓存]
        C2[SSD 缓存]
        C3[HDD 存储]
        C4[底层 UFS<br/>S3/OSS/HDFS]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B3
    B3 --> B1
    B1 --> B2
    B2 --> C1
    B2 --> C2
    B2 --> C3
    B2 --> C4
    B4 --> B1
```

### 2.2 技术栈

| 组件 | 技术 |
|------|------|
| 编程语言 | Rust 1.92+ |
| 异步运行时 | Tokio |
| RPC 框架 | 自定义 `orpc`（零拷贝、基于 pipe） |
| 共识算法 | Raft（raft-rs crate） |
| 元数据存储 | RocksDB |
| Web 框架 | Axum 0.7/0.8 |
| 协议缓冲区 | prost |
| 构建系统 | Cargo + Make |

---

## 3. 核心组件详解

### 3.1 Workspace 结构

```
curvine/
├── orpc/                   # 自定义异步 RPC 框架
├── curvine-common/         # 共享类型和核心抽象
├── curvine-server/         # Master 和 Worker 节点实现
├── curvine-client/         # 客户端库
├── curvine-ufs/            # 底层文件系统抽象（OpenDAL）
├── curvine-fuse/           # FUSE 文件系统层（Linux only）
├── curvine-s3-gateway/     # S3 兼容网关（Linux only）
├── curvine-web/            # Web 管理 API + React 前端
├── curvine-cli/            # `cv` 命令行工具
├── curvine-libsdk/         # JNI 绑定和多语言 SDK
├── curvine-tests/          # 集成测试和基准测试
└── curvine-csi/            # Kubernetes CSI 驱动（Go）
```

### 3.2 Master 节点架构

#### 3.2.1 JournalSystem（日志系统）

`JournalSystem` 是 Master 节点的中央协调器，位于 `curvine-server/src/master/journal/journal_system.rs`。

```mermaid
graph TB
    subgraph JournalSystem
        JS[JournalSystem]
        RJ[MetaRaftJournal<br/>RaftJournal<RocksLogStorage, JournalLoader>]
        MF[MasterFilesystem]
        WM[WorkerManager]
        MM[MountManager]
        QM[QuotaManager]
        JM[JobManager]
    end

    JS --> RJ
    JS --> MF
    JS --> WM
    JS --> MM
    JS --> QM
    JS --> JM
```

**核心职责**：
- 协调所有元数据操作
- 管理 Raft 共识状态
- 处理 Worker 注册和心跳
- 管理挂载点和配额

#### 3.2.2 MasterFilesystem（文件系统）

`MasterFilesystem` 位于 `curvine-server/src/master/fs/master_filesystem.rs`，处理所有文件系统元数据操作。

**关键组件**：
- **FsDir**: 内存中的 inode 树（`InodeFile`、`InodeDir`）
- **RocksInodeStore**: 基于 RocksDB 的持久化存储
- **WorkerManager**: 管理 Worker 节点和块放置策略

**Worker 放置策略**（`curvine-server/src/master/fs/policy/`）：
- `LoadBasedWorkerPolicy`: 基于负载的选择
- `RoundRobinWorkerPolicy`: 轮询策略
- `RandomWorkerPolicy`: 随机策略
- `LocalWorkerPolicy`: 本地优先策略

#### 3.2.3 Raft 共识实现

```mermaid
graph LR
    A[Client Request] --> B[Raft Journal]
    B --> C{Leader?}
    C -->|Yes| D[Append Log Entry]
    C -->|No| E[Forward to Leader]
    D --> F[Replicate to Followers]
    F --> G[Majority ACK?]
    G -->|Yes| H[Apply to State Machine]
    G -->|No| I[Retry/Error]
    H --> J[Return Success]
```

**关键抽象**（`curvine-common/src/raft/`）：
- `RaftJournal<A, B>`: Raft 日志同步包装器
- `LogStorage` trait: 日志存储抽象
- `AppStorage` trait: 应用状态存储抽象
- `RocksLogStorage`: 基于 RocksDB 的生产级实现

**快照机制**：
- 完整序列化 inode 树 + 块映射
- 支持增量备份和恢复
- 通过 `JournalLoader` 重放日志

### 3.3 Worker 节点架构

#### 3.3.1 BlockActor（块管理器）

`BlockActor` 位于 `curvine-server/src/worker/block/block_actor.rs`，是 Worker 节点的核心组件。

```rust
pub struct BlockActor {
    client: MasterClient,           // 与 Master 通信
    store: BlockStore,              // 本地块存储
    executor: Arc<GroupExecutor>,   // 任务执行器
    report_blocks: Arc<DashMap<i64, BlockReportInfo>>, // 待报告块
}
```

**职责**：
1. 向 Master 注册 Worker
2. 定期报告块信息（心跳）
3. 接受 Master 指令删除块数据

#### 3.3.2 存储层

**存储策略**（`curvine-server/src/worker/storage/policy.rs`）：

```rust
pub enum StoragePolicy {
    Memory,     // 纯内存存储
    SSD,        // SSD 存储
    HDD,        // HDD 存储
    MemSSD,     // 内存 + SSD 分级
    SSDHDD,     // SSD + HDD 分级
    MemSSDHDD,  // 三级存储
}
```

**数据目录结构**：
```
data_dir/
├── dataset/
│   ├── block_001/
│   ├── block_002/
│   └── ...
├── tmp/
└── meta/
```

#### 3.3.3 读写处理器

| 处理器 | 文件 | 职责 |
|--------|------|------|
| `ReadHandler` | `handler/read_handler.rs` | 处理块读取请求 |
| `WriteHandler` | `handler/write_handler.rs` | 处理块写入请求 |
| `BatchWriteHandler` | `handler/batch_write_handler.rs` | 批量写入优化 |
| `BlockHandler` | `handler/block_handler.rs` | 块生命周期管理 |

#### 3.3.4 复制管理

`WorkerReplicationManager` 处理异步块复制：
- 跨 Worker 数据冗余
- 故障恢复时的数据迁移
- 负载均衡时的数据重分布

### 3.4 客户端架构

#### 3.4.1 CurvineFileSystem

`CurvineFileSystem` 是直接集群客户端，位于 `curvine-client/src/file/curvine_filesystem.rs`。

```mermaid
sequenceDiagram
    participant Client
    participant Master
    participant Worker1
    participant Worker2

    Client->>Master: 1. Get block locations
    Master-->>Client: Block map
    Client->>Worker1: 2. Read block 1
    Client->>Worker2: 3. Read block 2 (parallel)
    Worker1-->>Client: Block 1 data
    Worker2-->>Client: Block 2 data
```

#### 3.4.2 UnifiedFileSystem

`UnifiedFileSystem` 包装 `CurvineFileSystem`，提供透明回退到 UFS 的能力：

```mermaid
graph TD
    A[Client Read] --> B{Cache Hit?}
    B -->|Yes| C[Read from Worker]
    B -->|No| D[Dispatch UFS Load Job]
    D --> E[Worker fetches from UFS]
    E --> F[Client reads from Worker]
```

#### 3.4.3 块 I/O 实现

**读取路径**：
- `BlockReaderLocal`: 本地短路读取（同节点）
- `BlockReaderRemote`: 远程 Worker 读取
- `FsReaderParallel`: 并行块获取

**写入路径**：
- `BlockWriterLocal`: 本地写入
- `BlockWriterRemote`: 远程写入
- `BatchBlockWriter`: 批量写入优化

### 3.5 RPC 框架（orpc）

`orpc` 是自定义的异步 RPC 框架，位于 `orpc/src/`。

```mermaid
graph TB
    subgraph RpcFrame
        H[Header<br/>固定长度]
        B[Protobuf Body<br/>可选]
        D[Raw Data Payload<br/>可选/零拷贝]
    end

    subgraph 特性
        Z[零拷贝传输<br/>splice/pipe]
        M[多路复用]
        F[流量控制]
        T[超时管理]
    end
```

**关键模块**：
- `orpc::message`: 消息定义
- `orpc::frame`: 帧协议
- `orpc::client`: 客户端实现
- `orpc::server`: 服务器实现
- `orpc::sync`: 同步原语（ArcRwLock、StateCtl）

### 3.6 FUSE 实现

`curvine-fuse` 是自定义 FUSE 实现，不依赖 libfuse。

**架构层次**：
```
curvine-fuse/
├── raw/              # 底层 FUSE ABI
│   ├── fuse_abi.rs   # FUSE 协议定义
│   └── fuse_pure.rs  # 纯 Rust FUSE 实现
├── session/          # FUSE 会话管理
│   ├── fuse_session.rs
│   └── channel/      # 内核通信
└── fs/               # 文件系统逻辑
    ├── curvine_file_system.rs
    └── state/        # 文件句柄状态管理
```

**支持的 FUSE 操作**：
- 文件操作：create, open, read, write, release
- 目录操作：mkdir, rmdir, readdir, lookup
- 元数据：getattr, setattr, rename, link, symlink
- 扩展属性：setxattr, getxattr, listxattr

### 3.7 S3 Gateway

`curvine-s3-gateway` 提供 S3 兼容的对象存储接口。

```mermaid
graph LR
    A[S3 Client] --> B[S3 Gateway]
    B --> C[Auth Middleware]
    C --> D[SigV2/SigV4 验证]
    D --> E[Route Handler]
    E --> F[CurvineFileSystem]
```

**支持的 S3 API**：
- Bucket 操作：CreateBucket, DeleteBucket, ListBuckets
- Object 操作：PutObject, GetObject, DeleteObject, ListObjects
- 分段上传：CreateMultipartUpload, UploadPart, CompleteMultipartUpload
- 访问控制：支持 SigV2 和 SigV4 签名

---

## 4. 数据流分析

### 4.1 读取流程

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Master
    participant W as Worker
    participant U as UFS

    C->>M: 1. getFileInfo(path)
    M-->>C: FileStatus (block locations)

    loop 每个 block
        C->>W: 2. readBlock(blockId, offset, len)
        alt Cache Miss
            W->>U: 3a. fetch from UFS
            U-->>W: data
        end
        W-->>C: 3b. data (zero-copy via splice)
    end
```

**零拷贝优化**：
- 使用 `splice` 系统调用在 pipe 和 socket 间传输数据
- 避免用户态/内核态数据拷贝
- 大文件传输性能提升显著

### 4.2 写入流程

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Master
    participant W as Worker

    C->>M: 1. create(path)
    M-->>C: FileStatus

    C->>M: 2. addBlock(fileId)
    M-->>C: LocatedBlock (worker locations)

    C->>W: 3. writeBlock(data)
    W-->>C: ack

    C->>M: 4. completeFile(blocks)
    M-->>C: success
```

**写入优化**：
- 批量写入：`BatchBlockWriter` 合并小写入
- 本地短路：同节点写入跳过网络
- 异步复制：写入成功后后台复制到其他 Worker

### 4.3 元数据操作流程

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Master
    participant R as Raft Layer
    participant S as RocksDB

    C->>M: mkdir(path)
    M->>R: propose entry
    R->>R: replicate to followers
    R-->>M: committed
    M->>S: apply to state machine
    M-->>C: success
```

---

## 5. 关键技术决策

### 5.1 为什么使用 Rust

| 优势 | 说明 |
|------|------|
| 内存安全 | 编译时保证，避免运行时崩溃 |
| 零成本抽象 | 高性能的同时保持代码清晰 |
| 并发安全 | 所有权系统防止数据竞争 |
| 生态系统 | Tokio 异步运行时、prost 协议缓冲区等 |

### 5.2 Raft 共识选择

**为什么选择 Raft**：
- 相比 Paxos 更易理解和实现
- 强一致性保证
- 成熟的 Rust 实现（raft-rs）
- 支持动态成员变更

**Raft 在 Curvine 中的应用**：
- 仅用于元数据（Master 节点）
- 数据存储在 Worker 节点，不涉及 Raft
- 快照机制用于快速恢复

### 5.3 存储后端抽象（UFS）

**设计原则**：
- 通过 feature flag 编译时选择后端
- 使用 OpenDAL 提供统一接口
- 支持自定义后端（如 OSS-HDFS）

**支持的 Backend**：

| Backend | Feature | 实现方式 |
|---------|---------|----------|
| S3 | opendal-s3 | OpenDAL |
| OSS | opendal-oss | OpenDAL |
| GCS | opendal-gcs | OpenDAL |
| Azure Blob | opendal-azblob | OpenDAL |
| COS | opendal-cos | OpenDAL |
| HDFS | opendal-hdfs | OpenDAL + JNI |
| WebHDFS | opendal-webhdfs | OpenDAL |
| OSS-HDFS | oss-hdfs | JindoSDK |

### 5.4 零拷贝 I/O

**实现原理**：
```rust
// orpc 中的零拷贝传输
pub enum DataSlice {
    Empty,
    Buffer(BytesMut),   // 堆内存
    Bytes(Bytes),       // 引用计数内存
    File(FileSlice),    // 文件切片（sendfile）
}
```

**使用场景**：
- 大文件传输
- Worker 间数据复制
- FUSE 读取路径

### 5.5 元数据存储设计

**双层存储**：
1. **内存层**：`FsDir` 维护完整的 inode 树
2. **持久层**：RocksDB 存储 inode 和边关系

**RocksDB Column Families**：
- `CF_INODES`: inode 元数据
- `CF_EDGES`: 目录结构边
- `CF_LOCATION`: 块位置信息
- `CF_BLOCK`: 块元数据

---

## 6. 性能优化策略

### 6.1 缓存策略

**多级缓存架构**：

```mermaid
graph TB
    A[Client] --> B{Client Cache}
    B -->|Miss| C[Worker Memory]
    C -->|Miss| D[Worker SSD]
    D -->|Miss| E[Worker HDD]
    E -->|Miss| F[UFS Backend]
```

**淘汰策略**：
- **LRU** (Least Recently Used): 默认策略
- **LFU** (Least Frequently Used): 高频访问场景
- **ARC** (Adaptive Replacement Cache): 计划中

### 6.2 读写优化

**读优化**：
- 预读取（Read-ahead）
- 并行块读取
- 本地短路读取
- 客户端元数据缓存

**写优化**：
- 批量写入
- 异步刷盘
- 写合并（Write coalescing）
- 本地写入优先

### 6.3 元数据优化

- **Inode 缓存**: 热点目录缓存
- **路径解析优化**: 减少重复查找
- **批量元数据操作**: 减少 RPC 往返

### 6.4 网络优化

- **连接池**: 复用 TCP 连接
- **压缩**: 支持 Snappy/LZ4 压缩
- **流量控制**: 基于令牌桶的限速
- **批处理**: 合并小请求

---

## 7. 部署架构

### 7.1 单节点部署

适合开发和测试：
```
┌─────────────────────────────────────┐
│            Single Node              │
│  ┌─────────┐      ┌──────────────┐  │
│  │ Master  │<---->│    Worker    │  │
│  └─────────┘      └──────────────┘  │
│       ^                             │
│       v                             │
│  ┌─────────┐      ┌──────────────┐  │
│  │  FUSE   │      │ S3 Gateway   │  │
│  └─────────┘      └──────────────┘  │
└─────────────────────────────────────┘
```

### 7.2 生产部署

推荐的多节点部署：
```
┌────────────────────────────────────────────────────────────┐
│                       Master Cluster                        │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                │
│  │Master-1 │<-->|Master-2 │<-->|Master-3 │  (Raft 3节点)   │
│  │ Leader  │    │Follower │    │Follower │                │
│  └─────────┘    └─────────┘    └─────────┘                │
└────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        v                   v                   v
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Worker-1    │  │  Worker-2    │  │  Worker-N    │
│ ┌──┬──┬──┐  │  │ ┌──┬──┬──┐  │  │ ┌──┬──┬──┐  │
│ │Mem│SSD│HDD│  │ │Mem│SSD│HDD│  │ │Mem│SSD│HDD│  │
│ └──┴──┴──┘  │  │ └──┴──┴──┘  │  │ └──┴──┴──┘  │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 7.3 Kubernetes 部署

**CSI 驱动架构**：
```
┌─────────────────────────────────────────────┐
│         Kubernetes Cluster                  │
│                                             │
│  ┌─────────────┐      ┌─────────────────┐  │
│  │  Curvine    │      │  CSI Driver     │  │
│  │  CSI Node   │      │  Controller     │  │
│  └─────────────┘      └─────────────────┘  │
│         │                     │             │
│         v                     v             │
│  ┌─────────────────────────────────────┐   │
│  │         Curvine Cluster              │   │
│  │  (Master + Workers, outside K8s)    │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## 附录：关键文件索引

### Master 节点

| 文件 | 描述 |
|------|------|
| `curvine-server/src/master/journal/journal_system.rs` | JournalSystem 实现 |
| `curvine-server/src/master/fs/master_filesystem.rs` | Master 文件系统 |
| `curvine-server/src/master/meta/fs_dir.rs` | inode 树管理 |
| `curvine-server/src/master/fs/worker_manager.rs` | Worker 管理 |
| `curvine-server/src/master/meta/store/rocks_inode_store.rs` | RocksDB 存储 |

### Worker 节点

| 文件 | 描述 |
|------|------|
| `curvine-server/src/worker/block/block_actor.rs` | BlockActor 实现 |
| `curvine-server/src/worker/block/block_store.rs` | 块存储管理 |
| `curvine-server/src/worker/handler/read_handler.rs` | 读取处理器 |
| `curvine-server/src/worker/handler/write_handler.rs` | 写入处理器 |
| `curvine-server/src/worker/storage/policy.rs` | 存储策略 |

### 客户端

| 文件 | 描述 |
|------|------|
| `curvine-client/src/file/curvine_filesystem.rs` | 客户端文件系统 |
| `curvine-client/src/file/fs_reader_parallel.rs` | 并行读取器 |
| `curvine-client/src/unified/unified_filesystem.rs` | 统一文件系统 |
| `curvine-client/src/block/block_reader.rs` | 块读取器 |
| `curvine-client/src/block/block_writer.rs` | 块写入器 |

### 测试

| 文件 | 描述 |
|------|------|
| `curvine-server/src/test/mini_cluster.rs` | MiniCluster 测试框架 |
| `curvine-tests/tests/` | 集成测试 |

---

*文档版本：2025-03-21*
*适用于 Curvine 版本：main 分支*
