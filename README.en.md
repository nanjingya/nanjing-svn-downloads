# Nanjing SVN — a native Subversion client for macOS

Review working-copy changes, compare files, commit selected paths, and browse revision history in a Chinese/English Mac app.

[简体中文](README.md) · **[Download Universal DMG](https://github.com/nanjingya/nanjing-svn-downloads/releases/download/2026.11.29.220351/NanjingSVN-20261129220351.dmg)** · [Release notes](https://github.com/nanjingya/nanjing-svn-downloads/releases/tag/2026.11.29.220351)

Development preview: **2026.11.29.220351** · macOS 13+ · Apple Silicon + Intel binaries. This repository distributes the application and documentation, not source code.

## A focused light and dark workspace

Choose a project at the top, review the changed files, inspect a side-by-side diff, and enter a commit message. Light, dark, and system appearance are supported.

![Nanjing SVN light-mode working-copy and diff workspace](images/workspace-light.png)
![Nanjing SVN dark-mode Subversion workspace](images/workspace-dark.png)

## Daily SVN workflows

- Open a working copy or check out a project.
- Inspect side-by-side or unified differences.
- Commit selected files and inspect the actual result.
- Search loaded history and compare revisions.
- Browse a repository, download, upload, and check out folders.
- Resolve text conflicts and preview merges with a dry run.
- Follow the in-app Finder integration guide.

Screenshots use a local demonstration repository. Counts and revisions are live data.

## Installation and preview status

Download the DMG, open it, and drag Nanjing SVN to Applications.

This preview uses a local development signing identity and is **not Apple-notarized**. Follow macOS prompts to confirm the application origin. The current build was tested on macOS 15 / Apple Silicon. Intel binaries are included but have not completed an Intel-machine acceptance run.

The latest regression suite passed 63 real SVN scenarios, alongside presentation and operation tests. This is not a claim that every protocol, OS version, or accessibility combination is certified.

Nanjing SVN is independent from TortoiseSVN and is not its official macOS edition.

[Report a problem](https://github.com/nanjingya/nanjing-svn-downloads/issues). If it helps your workflow, Star the repository or share the download page with your team.
