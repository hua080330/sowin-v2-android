# Sowin V2 for Android

**把问题交给本地，把答案留给自己。**

[Sowin V2](https://github.com/hua080330/sowin-v2-android/releases/latest) 是本地优先的 Android AI 工作台：对话、文件检索、LaTeX 公式排版、深度推理与用量统计都在你的设备上完成。无需注册，无需 API Key。

## 下载安装包

- **[下载 Sowin V2 for Android v2.3.0（APK）](https://github.com/hua080330/sowin-v2-android/releases/download/v2.3.0/Sowin-V2-Android-arm64-v2.3.0.apk)** — 75.24 MiB
- [SHA-256 校验文件](https://github.com/hua080330/sowin-v2-android/releases/download/v2.3.0/Sowin-V2-Android-arm64-v2.3.0.apk.sha256)
- [版本说明与完整性信息](https://github.com/hua080330/sowin-v2-android/releases/tag/v2.3.0)

APK SHA-256：`7a6642527517997fa8a1201b0c57b69b9e2fb6ce868b911acc08aea7e2a5fcad`

**支持环境：** Android 10 及以上、ARM64（arm64-v8a）。开发测试签名，未上架应用商店。

## 首次启动

这是轻量安装包（约 75 MiB），模型与运行组件通过资源卷在应用内安装：

1. 安装 APK，打开 Sowin V2。
2. 在欢迎页阅读并同意《用户隐私政策》与《第三方许可》，点击「同意并开始配置」。
3. 在资源安装页点击「一键下载并安装」。应用会从内置官方源下载全部 5 个资源卷（约 3.87 GB），逐卷校验 SHA-256 后在本地解压还原。支持断点续传，也可离线导入。
4. 等待资源就绪，然后在聊天框提问、添加文档或开启深度推理。

建议连接 Wi‑Fi，并预留至少 5 GB 可用空间。正常使用不需要手动下载资源卷或填写任何下载地址。

- [官方本地资源 Release](https://github.com/hua080330/sowin-v2-resources/releases/tag/resources-v1)
- 核心对话在本地推理；仅使用内置源获取安装资源。模型安装完成后，对话与文件解析无需联网。

## v2.3.0 更新

- 修复点击「同意并开始配置」后闪退的问题
- 原生欢迎、隐私与第三方许可确认流程
- 资源安装页：分卷实时进度、工程师寄语、断点续传与一键安装
- 应用内置官方源，安装完成自动校验
- 双本地引擎自动路由，32K 上下文，多对话并行
- 离线 LaTeX 公式、文件检索增强（RAG）
- TURNS、总 tokens、缓存命中率、上下文占用率用量面板