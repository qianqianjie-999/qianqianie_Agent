# RFC: CodeWhale Workrooms — 聊天原生线程化智能体工作

**Issue:** #3209
**Status:** 草案
**Date:** 2026-06-17
**Target:** v0.9.0

本文档是设计脚手架。v0.8.62 分支当前仅携带共享协议类型和链接解析器；运行时端点、移动端 UI 集成、持久状态和模型可见工具仍是后续工作。

## 1. 问题

CodeWhale 智能体工作当前存在于临时 TUI 会话、本地运行时 API 线程、Fleet 运行和聊天桥接消息循环中——每个都有自己的生命周期、状态表示和上下文边界。没有第一类抽象可以：

- 让用户在一个 surface（TUI）上开始工作并在另一个（移动端）上恢复
- 为智能体工作线程提供稳定、可共享的链接
- 将 GitHub issues/PRs/commits 作为上下文附加，而无需复制对话记录
- 记录哪个智能体/模型产生了每个事件，用于多智能体工作流
- 提供提及、审批、失败和完成的统一收件箱

## 2. 提出的抽象：`Workroom`

`Workroom` 是一个持久的、可寻址的容器，用于包含一个或多个智能体、模型和人类参与者的线程对话。它映射到现有运行时 API 线程基础设施并扩展它：

### 2.1 核心类型

```rust
/// 工作间的唯一标识符，在重启之间稳定。
pub struct WorkroomId(pub String);  // 例如 "wr_abc123def456"

/// 工作间聚合线程、成员和元数据。
pub struct Workroom {
    pub id: WorkroomId,
    pub title: String,
    pub workspace: Option<String>,      // 仓库根或项目路径
    pub repo_identity: Option<RepoRef>, // GitHub 仓库标识（owner/name）
    pub owner: String,                  // 本地用户或身份句柄
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub visibility: WorkroomVisibility,
}

pub enum WorkroomVisibility {
    Private,
    Shared { allowed_tokens: Vec<String> },
}

/// 工作间中的一个线程——可以是频道、DM 或链接的外部引用。
pub struct WorkroomThread {
    pub id: String,
    pub workroom_id: WorkroomId,
    pub title: String,
    pub kind: WorkroomThreadKind,
    pub external_ref: Option<ExternalThreadRef>,
    pub created_at: DateTime<Utc>,
}

pub enum WorkroomThreadKind {
    Channel,
    DirectMessage,
    AgentTask,       // 由智能体为子工作生成
    ApprovalQueue,   // 待处理的人类审批
    ReceiptLog,      // 已完成的智能体收据
}

/// 可附加到工作间线程的外部引用。
pub enum ExternalThreadRef {
    GitHubIssue {
        owner: String,
        repo: String,
        number: u64,
    },
    GitHubPullRequest {
        owner: String,
        repo: String,
        number: u64,
    },
    GitHubCommit {
        owner: String,
        repo: String,
        sha: String,
    },
    GitHubCheck {
        owner: String,
        repo: String,
        check_run_id: u64,
    },
}

/// 工作间线程内的事件，归属于智能体/模型。
pub struct WorkroomEvent {
    pub id: String,
    pub thread_id: String,
    pub workroom_id: WorkroomId,
```
