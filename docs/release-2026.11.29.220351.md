# 南鲸 SVN 2026.11.29.220351 · 双主题工作区预览

## 本次更新

- 顶部项目导航，文件列表与差异预览上下排列。
- 浅色、深色与跟随系统，并统一已有窗口的主题切换。
- 保留文件勾选与提交说明，修复路径别名导致的选择丢失。
- 新增文件状态准确显示；冲突解决后刷新列表与预览。
- 合并试运行显示来自 libsvn 的真实路径通知。
- 日志多选、版本比较、版本库关键列和 Finder 启用引导。

![南鲸 SVN 白天模式](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/workspace-light.png)
![南鲸 SVN 黑夜模式](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/workspace-dark.png)

## 下载

[NanjingSVN-20261129220351.dmg](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg) · Universal（Apple Silicon + Intel）· macOS 13+

SHA-256 校验文件随安装包一同提供。打开 DMG 后将应用拖到“应用程序”。

## 预览版说明

本次使用本地开发签名，尚未 Apple 公证。实际 UI 测试平台为 macOS 15 / Apple Silicon；Intel 和其他环境仍需验收。Finder 扩展真实安装与角标、多协议及所有辅助弹窗组合未全部验证。

63 项真实 SVN 回归通过。详见 [验证范围](https://github.com/nanjingya/nanjing-svn-downloads/blob/main/docs/validation.md)。

[更多截图](https://github.com/nanjingya/nanjing-svn-downloads/blob/main/screenshots.md) · [使用介绍](https://github.com/nanjingya/nanjing-svn-downloads/blob/main/docs/mac-svn-client.md)

## 安装包验证

- DMG 镜像校验通过。
- 应用与 Finder 扩展均包含 arm64 / x86_64。
- 已核对 330 条非系统依赖边，不依赖外部 Homebrew 路径。
- 深度严格签名验证通过；这是本地开发签名，不等于 Apple 公证。
- Universal Release 包已在本机启动，并核对版本号。
- SHA-256：446baa6c05bcfa10295837d94f6f60aa6fd0a7a41ada89c670db443012c2cb6f
