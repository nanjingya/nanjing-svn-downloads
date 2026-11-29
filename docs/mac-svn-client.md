# Mac 上如何更方便地用 SVN？南鲸 SVN 的中文界面、双主题与差异审阅

团队仍在使用 Subversion，个人主力却是 Mac，日常经常要确认“哪些文件改过”“这次只提交哪几个文件”“更新后有没有冲突”。南鲸 SVN 是围绕这些任务设计的 macOS SVN 客户端。

**[下载南鲸 SVN 2026.11.29.220351](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg)** · [公开下载页](https://github.com/nanjingya/nanjing-svn-downloads)

## 先看界面：浅色与深色

这次工作区改为顶部项目导航、上方文件列表和下方差异预览。选择文件后可以直接审阅代码，不需要一直在多个窗口之间找操作对象。

![Mac SVN 客户端南鲸 SVN 的浅色模式](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/workspace-light.png)

![Mac SVN 客户端南鲸 SVN 的深色模式](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/workspace-dark.png)

图片是真实运行截图，使用本地演示仓库。图中计数、文件和修订来自实际数据。

## 日常提交，可以按这条路径操作

打开工作副本 → 选择修改文件 → 阅读左右差异 → 勾选本次提交内容 → 填写说明 → 核对提交结果。

没有勾选的改动会继续保留在本地。比较区也可以切到统一差异，查看两个修订之间的变化。

![SVN 修订之间的左右差异比较](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/revision-diff.png)

## 更新、冲突与合并，都要看清范围

更新窗口会标明目标工作副本，执行后展示结果。存在冲突时会提示继续处理。文本冲突可查看本地内容、版本库内容与合并结果；保存和标记已解决分开进行。

合并先做试运行预览，再决定是否执行，避免只看到一个按钮却不知道会影响哪些路径。

![SVN 合并试运行显示真实预览路径](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/merge-preview.png)

## 查日志、浏览版本库

日志可以搜索已加载的版本、作者、提交说明和路径；选择两个版本后可以比较变化。版本库浏览器提供目录树和文件列表，也能检出、上传与下载。

![macOS 下查看 SVN 版本日志和变更路径](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/revision-history.png)

![南鲸 SVN 的版本库目录树和文件列表](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/repository-browser.png)

## Finder 集成怎么开启？

在应用里打开 Finder 集成引导，按步骤前往系统设置启用扩展，再定位到工作副本文件夹并确认右键菜单。系统版本不同，扩展设置位置也可能不同。扩展安装和角标行为仍在持续验证，应用内工作区可独立使用。

![在 Mac Finder 中启用 SVN 集成的步骤](https://raw.githubusercontent.com/nanjingya/nanjing-svn-downloads/main/images/finder-guide.png)

## 适合哪些 Mac 用户？

- 团队代码或资源还在 SVN 中，希望有中文图形界面。
- 习惯 TortoiseSVN 的工作副本、差异、提交和日志概念。
- 需要在提交前选择文件、阅读差异，或经常查询修订历史。

南鲸 SVN 是独立项目，不是 TortoiseSVN 的官方 Mac 版本，也不宣称已经覆盖其所有功能。

## 下载与当前状态

本次开发预览版要求 macOS 13+，Universal 安装包包含 Apple Silicon 和 Intel 架构。当前实测为 macOS 15 / Apple Silicon；Intel 仍需实机反馈。安装包使用本地开发签名，尚未 Apple 公证，请按 macOS 提示确认来源。

最新回归覆盖 **63 个真实 SVN 场景**，并做了选择性提交、更新、冲突解决、合并预览和主题切换的实际界面验证。测试通过不代表所有协议与系统组合都已验收。

- [下载 DMG 通用包](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg)
- [查看发布说明与校验文件](https://github.com/nanjingya/nanjing-svn-downloads/releases/tag/2026.11.29.220351)
- [反馈问题](https://github.com/nanjingya/nanjing-svn-downloads/issues)

如果这条工作流对你有用，欢迎 Star 下载仓库，或者把文章分享给还在使用 SVN 的同事。

标签：SVN、macOS、Subversion、Mac SVN 客户端、版本控制、TortoiseSVN Mac 替代、南鲸 SVN。
