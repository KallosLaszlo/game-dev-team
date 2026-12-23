<img src="icon.png" width="96" alt="">

# Game-dev-team: a Claude Code agent team for game development

[Magyar leírás](README.hu.md)

A multi-agent team of [Claude Code](https://claude.com/claude-code) AI agents that develops your game with you, on Windows, in Unreal Engine, Unity, Godot or any other engine. You talk to the lead; it splits the work and hands it to developers who work **at the same time, each on its own git branch**. A merger reviews the finished branches and puts them together.

**[Download Game-dev-team.exe](https://github.com/KallosLaszlo/game-dev-team/releases/latest/download/Game-dev-team.exe)** · [all versions](https://github.com/KallosLaszlo/game-dev-team/releases)

![The window of Game-dev-team.exe](window-en.png)

## What you need

- Windows 10 or 11 (no WSL)
- your own Claude subscription; several sessions run at the same time, so your usage runs out faster than with one
- free disk space: every member with its own branch has a full copy of the project

The team is not tied to an engine: you name yours on the "Settings" page.

## Getting started

1. Start the exe. Windows SmartScreen warns because the file is not signed: "More info" → "Run anyway".
2. Choose the folder of your game project. If it is not a git repo yet, the program asks and makes one.
3. On the "Team" page tick the members you need and choose their models.
4. Press "Save and start". What is missing gets installed: Git for Windows, jq, Claude Code, uv, Herdr. If you are not signed in to Claude yet, a window opens for it.
5. The team opens in the Herdr app. Write to the lead what you want to build.

Next time `team-start.cmd` in the project folder or the desktop shortcut is enough. `team-stop.cmd` stops the team; the work is kept.

## The team

| Member | Job |
|---|---|
| Lead | talks to you, plans, hands out and checks the work |
| Developers | gameplay, AI, UI, tools; several of them in parallel, the lead can ask for more |
| Backend | server side, network, database |
| Merger | reviews and merges the finished branches, fixes conflicts |
| Blender | edits 3D models in a running Blender |
| Tripo | generates new 3D models with your Tripo Studio account |
| Documentation | writes the documentation of the project from the finished work |
| Tester, story writer, game designer | run in the background when the lead needs them |
| Code search, web search | quick lookups for the others |

Only the lead and the two searchers are fixed, you can leave out anybody else. With "+ New member..." you can make up your own, for example somebody for the story line: give a name and one or two sentences about the job, and Claude Code writes the detailed description.

The list of models is refreshed every time the window opens. "Newest" always means the newest model of the family: when a new one comes out, open the exe again and save.

## Useful commands

In PowerShell, in the folder of the project:

| Command | What it does |
|---|---|
| `.\team.cmd up` | starts the team, or repairs it when a member is missing |
| `.\team.cmd down` | stops the team; branches and finished work are kept |
| `.\team.cmd status` | who works on what |
| `.\team.cmd wt` | state of the branches |
| `.\team.cmd add` | one more developer |
| `.\team.cmd restart blender` | restarts one member (its open task is dropped) |

## 3D models

- **Blender:** in Blender open Preferences → Get Extensions → Repositories, add `https://lab.blender.org/`, then install and enable the MCP add-on. Blender has to be running when the Blender member gets a task.
- **Tripo:** tick it on the "Team" page. A window opens where you sign in to Tripo Studio; no API key is needed. Generating models spends your Tripo credits.

## Good to know

- **Permissions:** the members work in Claude Code's auto mode, so they edit files and run commands in your project without asking about each one. Use it on a project that is under version control.
- **Your work stays on your computer:** the branches are not pushed to GitHub unless you turn it on.
- **Binary files** (.blend, .uasset, images) cannot be merged: give one such file to one member at a time.
- **Updates:** the exe tells you when there is a new version and replaces itself at the press of a button. An existing project gets the new version when you save it again.
- **Settings:** everything is in `.claude/team/team.conf` in your project.
- **Something went wrong?** The log is `%LOCALAPPDATA%\claude-herder-team\setup.log`. Please [open an issue](https://github.com/KallosLaszlo/game-dev-team/issues) and describe what happened; look through the log before you attach it, it contains folder names from your computer.

This repo holds only the finished exe files, not the source. It is not an official Anthropic product.

---

Made by Kallós László · If you like it: [Ko-fi](https://ko-fi.com/laszlokallos) · [GitHub Sponsors](https://github.com/sponsors/KallosLaszlo)
