# Curvine 贡献机会指南

## 目录

1. [项目概述](#1-项目概述)
2. [新手入门](#2-新手入门)
3. [贡献领域](#3-贡献领域)
4. [技术债务与改进](#4-技术债务与改进)
5. [开发规范](#5-开发规范)
6. [社区参与](#6-社区参与)

---

## 1. 项目概述

### 1.1 欢迎贡献

Curvine 是一个开源的高性能分布式缓存系统，我们欢迎各种形式的贡献，包括但不限于：

- 🐛 **Bug 修复** - 修复代码中的错误
- ✨ **新功能** - 添加新的功能特性
- 📚 **文档改进** - 完善文档和示例
- 🧪 **测试增强** - 提高测试覆盖率
- 🔧 **性能优化** - 提升系统性能
- 🌍 **国际化** - 多语言支持
- 📦 **生态集成** - 与其他系统集成

### 1.2 项目技术栈

| 领域 | 技术 | 贡献难度 |
|------|------|----------|
| 核心系统 | Rust, Tokio, Raft | ⭐⭐⭐⭐⭐ |
| 存储引擎 | RocksDB, OpenDAL | ⭐⭐⭐⭐ |
| 文件系统 | FUSE, Linux 内核 | ⭐⭐⭐⭐⭐ |
| 网关 | Axum, S3 协议 | ⭐⭐⭐ |
| Web UI | React, TypeScript | ⭐⭐ |
| 客户端 SDK | JNI, PyO3 | ⭐⭐⭐ |
| 容器化 | Docker, Kubernetes | ⭐⭐⭐ |
| 测试 | Rust 测试, 基准测试 | ⭐⭐⭐ |

---

## 2. 新手入门

### 2.1 快速开始

#### 环境准备

```bash
# 必需依赖
- GCC 10+
- Rust 1.86+
- Protobuf 3.x
- Maven 3.8+
- LLVM 12+
- FUSE 开发包
- JDK 1.8+
```

#### 构建项目

```bash
# 克隆仓库
git clone https://github.com/CurvineIO/curvine.git
cd curvine

# 构建核心模块
make build ARGS="-p core"

# 运行测试
cargo test -p curvine-common
cargo test -p curvine-server
cargo test -p curvine-client

# 格式化代码
make format
```

### 2.2 首个贡献

寻找 `good first issue` 标签的 Issue，典型的入门级任务包括：

- 修复文档拼写错误
- 添加单元测试
- 改进错误提示信息
- 优化日志输出
- 添加代码注释

#### 推荐的首个任务

| 任务 | 难度 | 文件 |
|------|------|------|
| 完善文档注释 | ⭐ | 任意 `.rs` 文件 |
| 添加单元测试 | ⭐⭐ | `curvine-common/tests/` |
| 修复 Clippy 警告 | ⭐ | 任意 `.rs` 文件 |
| 改进错误消息 | ⭐⭐ | `curvine-common/src/error/` |

---

## 3. 贡献领域

### 3.1 核心系统（curvine-server）

#### Master 节点

**元数据管理**
- [ ] 优化 inode 树内存使用
- [ ] 改进 RocksDB 存储效率
- [ ] 实现更细粒度的锁策略
- [ ] 添加元数据操作批处理

**Raft 共识**
- [ ] 支持动态成员变更
- [ ] 优化快照传输性能
- [ ] 实现 Learner 节点模式
- [ ] 改进 Leader 选举算法

**Worker 管理**
- [ ] 添加新的 Worker 选择策略
- [ ] 改进负载均衡算法
- [ ] 实现 Worker 故障预测
- [ ] 添加网络拓扑感知

**配额与淘汰**
- [ ] 实现 ARC 淘汰策略
- [ ] 添加分层配额管理
- [ ] 支持用户/目录级配额
- [ ] 改进预淘汰算法

#### Worker 节点

**存储管理**
- [ ] 优化块存储布局
- [ ] 支持更多存储介质类型
- [ ] 改进磁盘空间管理
- [ ] 实现数据校验和修复

**读写优化**
- [ ] 优化零拷贝传输
- [ ] 改进并发读写性能
- [ ] 支持 RDMA 传输
- [ ] 实现 IO 调度优化

**数据复制**
- [ ] 优化复制调度算法
- [ ] 支持跨区域复制
- [ ] 实现复制优先级
- [ ] 改进复制一致性检查

### 3.2 客户端（curvine-client）

**文件系统接口**
- [ ] 添加更多 POSIX 操作支持
- [ ] 优化元数据缓存策略
- [ ] 实现客户端写缓存
- [ ] 改进重试和故障恢复

**并行读取**
- [ ] 优化块预取策略
- [ ] 改进并行度自适应
- [ ] 支持读取优先级
- [ ] 优化小文件读取

**统一文件系统**
- [ ] 改进缓存同步策略
- [ ] 优化回退机制
- [ ] 支持更多 UFS 后端
- [ ] 添加数据校验

### 3.3 FUSE 层（curvine-fuse）

**功能完善**
- [ ] 完善扩展属性支持
- [ ] 实现文件锁（flock）
- [ ] 支持更多 FUSE 操作
- [ ] 改进硬链接处理

**性能优化**
- [ ] 优化元数据缓存
- [ ] 改进目录缓存
- [ ] 实现异步 IO
- [ ] 优化大目录处理

**平台支持**
- [ ] 支持 macOS FUSE
- [ ] 支持 FreeBSD
- [ ] 支持 Windows WSL

### 3.4 S3 Gateway（curvine-s3-gateway）

**协议支持**
- [ ] 实现更多 S3 API
- [ ] 支持 S3 Select
- [ ] 支持对象标签
- [ ] 支持生命周期管理

**认证授权**
- [ ] 支持 IAM 集成
- [ ] 实现更细粒度的 ACL
- [ ] 支持临时凭证
- [ ] 集成外部身份提供商

**性能优化**
- [ ] 优化大对象上传
- [ ] 实现多部分下载
- [ ] 优化列表操作
- [ ] 添加请求合并

### 3.5 存储后端（curvine-ufs）

**新增后端**
- [ ] 支持 MinIO
- [ ] 支持 Ceph RADOS
- [ ] 支持 NFS
- [ ] 支持本地文件系统

**现有后端优化**
- [ ] 优化 HDFS 性能
- [ ] 改进 S3 分片上传
- [ ] 添加重试机制
- [ ] 优化连接池

### 3.6 多语言 SDK（curvine-libsdk）

**Java SDK**
- [ ] 完善 Hadoop 兼容层
- [ ] 优化 JNI 性能
- [ ] 添加更多 API
- [ ] 改进异常处理

**Python SDK**
- [ ] 添加 asyncio 支持
- [ ] 实现 Pandas 集成
- [ ] 添加更多示例
- [ ] 支持类型提示

**Go SDK**
- [ ] 实现基础客户端
- [ ] 支持 CSI 驱动
- [ ] 添加示例代码

### 3.7 Web UI（curvine-web）

**功能增强**
- [ ] 集群监控仪表板
- [ ] 实时性能图表
- [ ] 文件浏览器
- [ ] 配置管理界面

**用户体验**
- [ ] 深色模式
- [ ] 多语言支持
- [ ] 移动端适配
- [ ] 快捷键支持

### 3.8 CLI 工具（curvine-cli）

**命令增强**
- [ ] 添加更多文件操作命令
- [ ] 实现批量操作
- [ ] 添加进度显示
- [ ] 支持配置文件

**交互改进**
- [ ] 添加 shell 自动补全
- [ ] 改进错误提示
- [ ] 支持彩色输出
- [ ] 添加日志级别控制

### 3.9 Kubernetes 生态（curvine-csi）

**CSI 驱动**
- [ ] 完善 Controller 功能
- [ ] 优化 Node 插件
- [ ] 支持更多存储类
- [ ] 添加健康检查

**Fluid 集成**
- [ ] 优化数据迁移
- [ ] 支持更多运行时
- [ ] 改进缓存预热
- [ ] 添加监控指标

### 3.10 测试与质量

**单元测试**
- [ ] 提高代码覆盖率
- [ ] 添加边界条件测试
- [ ] 实现故障注入测试
- [ ] 添加性能回归测试

**集成测试**
- [ ] 扩展 MiniCluster 测试
- [ ] 添加多节点测试
- [ ] 实现混沌测试
- [ ] 添加长期稳定性测试

**基准测试**
- [ ] 完善 curvine-bench
- [ ] 添加更多测试场景
- [ ] 实现自动化基准测试
- [ ] 添加性能对比报告

---

## 4. 技术债务与改进

### 4.1 已识别的 TODO/FIXME

基于代码扫描，以下是需要关注的技术债务：

| 文件 | 行号 | 描述 | 优先级 |
|------|------|------|--------|
| `curvine-csi/pkg/csi/validator.go` | 161 | CSI 连接验证待实现 | 中 |
| `curvine-server/tests/load/load_task_test.rs` | 238 | WorkerLoadHandler 测试待完善 | 中 |
| `curvine-fuse/src/fs/state/file_handle.rs` | 79 | 块列表刷新优化 | 低 |
| `curvine-common/proto/eraftpb.proto` | 28 | 废弃字段清理 | 低 |
| `curvine-fuse/src/raw/fuse_pure.rs` | 103 | 自动卸载处理 | 低 |
| `curvine-server/src/master/meta/store/inode_store.rs` | 508 | 序列化名称重构 | 低 |

### 4.2 架构改进建议

#### 高优先级

**1. 元数据性能优化**
```rust
// 当前：全局锁保护 FsDir
// 建议：分段锁 + 读写锁
pub struct FsDir {
    // 按目录分区，减少锁竞争
    shards: Vec<Arc<RwLock<InodeShard>>>,
}
```

**2. Raft 日志压缩**
- 实现增量快照
- 优化日志清理策略
- 减少磁盘空间占用

**3. Worker 故障恢复**
- 加速故障检测
- 优化数据重平衡
- 减少服务中断时间

#### 中优先级

**4. 客户端连接池**
- 实现智能连接复用
- 支持连接预热
- 添加连接健康检查

**5. 监控指标完善**
- 添加更多细粒度指标
- 实现分布式追踪
- 优化日志聚合

**6. 配置热更新**
- 支持运行时配置修改
- 实现配置版本管理
- 添加配置验证

#### 低优先级

**7. 代码重构**
- 统一错误处理
- 提取公共模块
- 改进代码组织

**8. 文档完善**
- 添加架构决策记录（ADR）
- 完善 API 文档
- 添加更多示例

---

## 5. 开发规范

### 5.1 代码风格

**Rust 代码规范**
```bash
# 格式化代码
cargo fmt

# 运行 Clippy
cargo clippy --release --all-targets -- --deny warnings

# 运行测试
cargo test
```

配置详见：
- `rustfmt.toml` - 格式化规则
- `clippy.toml` - 静态检查规则

### 5.2 提交规范

所有提交必须遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范，并包含 Issue ID：

```
<type>[optional scope]: <description> (#issue-id)
```

**类型**：
- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建/工具相关

**示例**：
```bash
# 正确
feat: add user authentication system (#123)
fix: resolve memory leak in storage worker (#456)

# 错误
fix: resolve memory leak  # 缺少 Issue ID
feat: Add new feature (#123)  # 主题大写开头
```

### 5.3 分支管理

```bash
# 创建功能分支
git checkout -b feat/add-new-feature

# 创建修复分支
git checkout -b fix/memory-leak

# 提交 PR 前确保分支是最新的
git fetch origin
git rebase origin/main
```

### 5.4 PR 规范

**PR 描述模板**：
```markdown
## 描述
简要描述本次改动的目的和内容

## 关联 Issue
Fixes #123

## 改动类型
- [ ] Bug 修复
- [ ] 新功能
- [ ] 破坏性变更
- [ ] 文档更新

## 测试
- [ ] 单元测试通过
- [ ] 集成测试通过
- [ ] 手动测试验证

## 检查清单
- [ ] 代码遵循项目规范
- [ ] 添加了必要的测试
- [ ] 更新了相关文档
- [ ] 所有 CI 检查通过
```

---

## 6. 社区参与

### 6.1 沟通渠道

| 渠道 | 用途 | 链接 |
|------|------|------|
| GitHub Issues | Bug 报告、功能请求 | https://github.com/CurvineIO/curvine/issues |
| GitHub Discussions | 技术讨论、问答 | https://github.com/CurvineIO/curvine/discussions |
| Discord | 实时交流 | https://discord.gg/xfxMQKv3 |
| Email | 私密问题 | curvine86@gmail.com |

### 6.2 贡献流程

```mermaid
graph LR
    A[发现 Issue] --> B[留言认领]
    B --> C[Fork 仓库]
    C --> D[创建分支]
    D --> E[开发改动]
    E --> F[本地测试]
    F --> G[提交 PR]
    G --> H[Code Review]
    H --> I[合并到主分支]
```

### 6.3 社区活动

**定期会议**
- 月度社区会议：分享进展、讨论规划
- 技术分享会：深入讲解核心组件
- 新手入门会：帮助新贡献者上手

**会议通知**
- GitHub Discussions 公告
- Discord 频道通知
- 项目邮件列表

### 6.4 代码审查指南

**审查者关注点**：
- 代码正确性
- 性能影响
- 测试覆盖
- 文档更新
- 向后兼容性

**审查者礼仪**：
- 友善和建设性的评论
- 解释 "为什么" 而不仅是 "什么"
- 及时响应审查请求
- 认可好的实践

### 6.5 安全漏洞报告

如发现安全漏洞，请通过以下方式私密报告：
- 发送邮件至：curvine86@gmail.com
- 标题注明："[Security] 简要描述"

**响应时间线**：
- 5 个工作日内确认收到
- 15 个工作日内提供详细响应
- 修复后公开披露（协调披露）

---

## 附录：快速参考

### 常用命令

```bash
# 构建
make build                          # 构建所有模块
make build ARGS="-p core"           # 只构建核心
make build ARGS="-d"                # Debug 模式

# 测试
cargo test -p curvine-common        # 测试 common
cargo test -p curvine-server        # 测试 server
cargo test -p curvine-tests         # 集成测试

# 代码质量
make format                         # 格式化
cargo clippy --release              # 静态检查

# 运行
./build/dist/bin/curvine-master.sh start
./build/dist/bin/curvine-worker.sh start
./build/dist/bin/curvine-fuse.sh start
```

### 相关文档

- [架构分析](ARCHITECTURE_ANALYSIS.md)
- [官方文档](https://curvineio.github.io/docs/)
- [快速入门](https://curvineio.github.io/docs/Deploy/quick-start)
- [贡献指南](https://curvineio.github.io/docs/Contribute/development-guide)

---

*最后更新：2025-03-21*
*维护者：Curvine 团队*
