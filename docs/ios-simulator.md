# 在 Apple Silicon Mac 上运行 HuLa iOS 模拟器包

## 从 GitHub Actions 下载

1. 在 fork 的 **Actions** 页面启用工作流（如果 GitHub 提示禁用）。首次推送 `ci/ios-simulator` 分支会触发 **iOS Simulator Build**；工作流合并到默认分支后，也可在同名工作流页面点 **Run workflow**。
2. 打开成功的运行记录，在 **Artifacts** 下载 `HuLa-iOS-Simulator-arm64`。GitHub 下载的是外层 ZIP；解压一次，里面是 `HuLa-iOS-Simulator-arm64.zip`。

## 安装和运行

在 M 系列 Mac 上安装完整的 Xcode 和一个 iOS Simulator runtime。打开 Simulator，从 **File → Open Simulator** 启动一台 iPhone。然后在包含内层 ZIP 的目录运行：

```bash
ditto -x -k HuLa-iOS-Simulator-arm64.zip .
xcrun simctl bootstatus booted -b
xcrun simctl install booted ./HuLa.app
xcrun simctl launch booted com.hula.ios
```

如果 `xcrun simctl` 不可用，先在 Xcode **Settings → Locations → Command Line Tools** 选择已安装的 Xcode。运行了多台模拟器时，可以用 `xcrun simctl list devices booted` 查找设备 UUID，并将命令里的 `booted` 替换为该 UUID。

该包内置前端，不需要启动 Vite 或安装 Rust/Node。登录、消息等仍需要可访问的 HuLa 后端。该包不能安装到物理 iPhone，也不能上传到 TestFlight。
