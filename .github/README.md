# CI 说明

fork 自 rustdesk/rustdesk（AGPL-3.0）。上游 11 条 workflow 已移到 `workflows-disabled/`，
避免 push 自动触发构建和自动发版；基线构建需要时从这里复刻对应 job。

- `bridge.yml`：生成 flutter-rust-bridge 绑定产物（其他构建的前置）
- `flutter-build.yml`：全平台构建（Windows/Linux/macOS/Android/iOS），含 vcpkg 依赖
- `flutter-ci.yml`：CI 入口，workflow_call 调 flutter-build
