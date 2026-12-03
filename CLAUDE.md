# CLAUDE.md — zio 的 AI 入口

> 通用规则见用户级 `~/.claude/CLAUDE.md`；本文件仅含本项目特有信息。

## 项目概述

**zio** = [lalinsky/zio](https://github.com/lalinsky/zio)（MIT，异步 I/O + stackful 协程框架）的 fixnet fork（remote: `fixnet-ai/zio`，`upstream/lalinsky`）。本仓用于跟踪上游、承载修正分支、作为 zf.io 的**参考实现**——**不是**生态依赖：zigfoundation 明确禁止 `@import("zio")`（zf.io 为原生事件循环）。

## 分支

- `main` = Zig 0.16（生态现役）。
- `zig-0.17` = Zig master/0.17+；0.16 特写代码带 `TODO(zig-0.17):` 标记。
- 其余远端分支为上游 PR 候选/修正分支，是否合入先看上游。

## 快速开始

```sh
./check.sh                      # zig fmt + 单元测试（唯一入口）
./check.sh --filter "test name" # 单测过滤
./check.sh --target x86_64-windows --wine   # 交叉 + Wine
./check.sh --target riscv64-linux --qemu    # 交叉 + QEMU
./check.sh --full               # 额外构建全部 examples（提 PR 前必跑一次）
```

## 关键约束

- **Zig 0.16 std 面**：`std.posix`/`std.Thread`/`std.fs`/`std.net` 已退役或近空——替代实现看 `src/os/`。
- 分层：Blocking API → Event loop API → OS 包装；`src/os/` 平台差异、`src/ev/` 事件循环后端（epoll/kqueue/io_uring/iocp/poll）、`src/coro/` 协程切换与栈、`src/runtime.zig` 调度器。
- 发版流程（changelog → zon 版本 → README/docs → tag）见 `DEVELOPMENT.md`。

## 文档指针

使用文档 `docs/`（index/getting-started/networking/http-server/...）；示例 `examples/`；检查脚本 `check.sh`。
