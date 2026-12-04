# iOS Simulator CI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 通过 fork 的 GitHub Actions 构建和下载 Apple Silicon iOS 模拟器应用。

**Architecture:** macOS runner 调用锁定的 Tauri CLI 构建 Release 模拟器应用。检查二进制架构、平台和资源后用 `ditto` 打包。

**Tech Stack:** GitHub Actions, Xcode, Tauri 2.9.5, Node 22, pnpm 10, stable Rust。

**Spec:** [iOS Simulator CI design](../specs/2026-12-04-ios-simulator-ci-design.md)

## Global Constraints

- 只构建 `arm64` iOS Simulator，不增加 Apple 签名凭据、生产 secrets 或真机发布流程。
- 使用 `ci/ios-simulator` 分支，不直接更新 `master`。

## Review Focus

- 目标或 runner 误选：必须包含 `arm64`，Mach-O 目标为 `IOSSIMULATOR`。
- 缺少前端或运行配置：构建前验证前端产物，上传前验证运行时配置。
- 路径或 ZIP 权限错误：按 Tauri 输出的 `.app` 路径检查并用 `ditto` 封装。
- Fork 无法手动触发未合并的工作流：专用分支推送也能触发。
- Apple 开发者团队不可用：在模拟器 SDK 上关闭证书签名，产物只做 ad-hoc 签名。

## Task 1: Workflow and simulator installation instructions

**Files:** 创建 `.github/workflows/ios-simulator.yml`、`docs/ios-simulator.md`。

**Interfaces:** 输入为仓库和锁文件；输出的 artifact `HuLa-iOS-Simulator-arm64` 包含 `HuLa-iOS-Simulator-arm64.zip`。

- [x] 验证新的工作流不存在，安装用例尚无可下载的 artifact。
- [x] 配置 Apple Silicon runner，使用 `pnpm exec tauri ios build --target aarch64-sim --ci`。在工作流加入产物格式与配置检查，生成 ZIP 并上传。
- [x] 记录在 Actions 下载及在已启动的模拟器安装、启动的方法。
- [x] 运行 `actionlint`、`git diff --check`、iOS 模式前端构建和类型检查。`pnpm test:run` 报告未找到测试文件。
- [ ] 将专用分支推到 fork，等待首次 Actions run 验证原生构建。
