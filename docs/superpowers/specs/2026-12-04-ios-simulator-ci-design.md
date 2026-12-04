# iOS 模拟器构建

## 目标与范围

让 `huoying7080/HuLa-IOS` 在 GitHub Actions 上构建可下载的 `arm64` iOS Simulator `.app`，在 M 系列 MacBook 的 Xcode 模拟器安装运行，不需要在本机重编译。使用仓库现有公开后端配置，不读取生产凭据。不提供 Intel、iPhone 真机、TestFlight 或 App Store 包。

## 方案选择

- 采用 GitHub 托管的 `macos-15`（Apple Silicon）runner 和项目锁定的 Tauri CLI。Tauri 负责准备前端和应用资源并调用现有 Xcode 工程。只构建模拟器目标，不需要 Apple 开发者团队或描述文件。
- 不直接用裸 `xcodebuild`：现有 Xcode 脚本从 Tauri CLI 读取构建选项，绕开 CLI 还要复现资源和 Rust 构建设置。不使用自托管 runner，避免要求用户机器在线。

## 交付和验收

在 `ci/ios-simulator` 分支首次推送时触发构建，合并到默认分支后也能从 Actions 手动触发。上传前验证 Mach-O 平台是 iOS Simulator、包含 `arm64` 和后端配置。以 ZIP 封装 `.app`，保留可执行位；文档给出 `simctl install` 和 `simctl launch` 步骤。GitHub 未授权时保留本地提交，由仓库所有者推送；只有 macOS 上的实际构建才能确认产物可用。
