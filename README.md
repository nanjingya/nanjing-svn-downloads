# 南鲸 SVN：Mac SVN 客户端，支持中文、双主题与可视化差异

在 macOS 上检查 Subversion 工作副本、对比文件、选择提交内容和查看版本历史。南鲸 SVN 把日常 SVN 操作放进原生桌面界面，适合仍在使用 SVN 的开发、设计和内容团队。

[English](README.en.md) · **[下载 DMG 通用包](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg)** · [发布说明](https://github.com/nanjingya/nanjing-svn-downloads/releases/tag/2026.11.29.220351) · [更多真实截图](screenshots.md)

当前开发预览版：**2026.11.29.220351**

系统要求：macOS 13+ · Universal 包含 Apple Silicon 与 Intel 架构

本仓库提供安装包和使用说明，不包含源码。

## 白天与黑夜，两套清晰的工作区

上方切换项目、文件变更、版本日志与版本库；中间勾选文件，下方直接审阅差异并填写提交说明。支持浅色、深色和跟随系统。

![南鲸 SVN 白天模式：Mac SVN 文件变更、勾选提交和左右差异预览](images/workspace-light.png)

![南鲸 SVN 黑夜模式：紫色选中态与清晰的 SVN 差异高亮](images/workspace-dark.png)

截图来自真实应用，使用本地演示仓库；文件名、计数和修订由实际数据决定。

## 提交前，先看清改了什么

1. 打开已有 SVN 工作副本，或检出新项目。
2. 选择修改文件，查看左右对照或统一差异。
3. 勾选本次需要提交的内容，填写说明后进入提交窗口核对。
4. 提交后查看实际结果；其余修改继续保留在本地。

![SVN 两个修订的可视化差异比较](images/revision-diff.png)

遇到文本冲突时，可以分别查看本地、版本库与合并结果；保存文件和标记已解决是两个动作。合并支持试运行预览，先检查路径，再决定是否执行。

## 查询历史和浏览版本库

版本日志支持搜索已加载的修订、作者、消息和路径，并可选择修订进行比较。版本库浏览器提供目录树、文件列表、检出、下载和上传入口。

![Mac SVN 版本日志：修订多选、作者时间与变更路径](images/revision-history.png)

![Subversion 版本库浏览器：目录树与五列文件信息](images/repository-browser.png)

## 在 Finder 中找到入口

应用内有三步 Finder 集成引导：开启扩展、定位项目文件夹、确认右键菜单。启用需要在 macOS 系统设置中完成，不同系统版本的位置可能不同。

![南鲸 SVN 的 Finder 集成设置引导](images/finder-guide.png)

Finder 扩展的安装、角标和多版本系统行为仍在持续验证；应用内工作区可独立使用。

## 下载与安装

- [下载南鲸 SVN 2026.11.29.220351（DMG）](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg)
- [查看本次发布与校验文件](https://github.com/nanjingya/nanjing-svn-downloads/releases/tag/2026.11.29.220351)
- [所有版本](https://github.com/nanjingya/nanjing-svn-downloads/releases)

打开 DMG，将“南鲸 SVN”拖到“应用程序”后启动。

本次是开发预览版，使用本地开发签名，**尚未完成 Apple 公证**。macOS 可能要求确认应用来源，请按系统提示操作。本次实测环境为 macOS 15 / Apple Silicon；Intel 架构已构建，尚未完成 Intel 实机验证。

## 常见问题

**Mac 上还在用 SVN，适合怎样的工作流？**

从 Finder 或应用打开工作副本，审阅差异、选择文件、提交说明，再查看更新和历史结果。常用动作都围绕当前项目展开。

**习惯 TortoiseSVN，可以使用吗？**

如果你熟悉检查修改、更新、提交、日志和版本库浏览，这些概念可以直接沿用。南鲸 SVN 是独立项目，不是 TortoiseSVN 的官方 macOS 版本，也不宣称完整覆盖其全部功能。

**支持中文和英文吗？**

支持简体中文与 English 即时切换，外观也可独立选择浅色、深色或跟随系统。

**这是正式稳定版吗？**

目前为开发预览版。最新回归覆盖 63 个真实 SVN 场景，另有实际界面测试；不代表所有服务器协议、macOS 版本和辅助功能组合均已验收。

## 反馈与分享

遇到问题，请在 [Issues](https://github.com/nanjingya/nanjing-svn-downloads/issues) 写明 macOS 版本、芯片类型和复现步骤。

如果南鲸 SVN 帮你减少了终端与窗口切换，欢迎 Star 本仓库，或把下载页分享给仍在使用 SVN 的同事。
