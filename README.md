# Včela

Windows desktop app for working on Azure DevOps tasks with Claude Code sessions in reusable git worktrees. Claude runs
under your IdeaClaude sandbox account (`<you>-claude`); git, builds, runs and Azure DevOps calls run as you.

This repository holds the releases. The app's source is private.

## Install

You need:

- your IdeaClaude sandbox account (`<you>-claude`), paired with your Windows account;
- Claude Code signed in under that sandbox account, and git credentials there (`ideaclaude git-auth`);
- an Azure DevOps PAT with Work Items read & write, Code read & write and Build read.

1. Download `Vcela-<version>.zip` from the [latest release](https://github.com/DanielSery/Vcela-public/releases/latest).
2. Right-click it → Properties → **Unblock**, then extract it, for example to `C:\Temp\Vcela`.
3. In PowerShell, as yourself (no admin needed):

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File C:\Temp\Vcela\resources\app\resources\install.ps1 -Source C:\Temp\Vcela -Launch
   ```

4. In Včela choose your repositories folder (for example `C:\Repos`), then set the PAT in Settings.
5. Add your projects with the title bar's **+** (Add project): it lists the folders of the repositories folder. A
   project is a bare repository with worktrees (`<Repo>\Bare` plus `001`, `002`, …), a normal repository with one
   checkout, whose branch a task switches, or a plain folder without git, where Claude works in the folder. Včela
   lists nothing until you add a project.

The app lands in `C:\ProgramData\Vcela\<version>`, with a **Včela** shortcut in the Start menu. Later versions come as
in-app updates: Včela checks the latest release here when it starts and every three hours, checks the zip's SHA-256
and reinstalls itself.

## The workflow

Each release ships the workflow every task goes through. To change yours, open the title bar's **Workflow** and click
**Edit**: your changes go to `%APPDATA%\Vcela\workflows` and hold at once, in place of the shipped files of the same
name; **Reset to shipped** takes the shipped one again. Claude can propose a change too (`vcela workflow propose`),
which you apply there. The format is in `resources\app\workflows\README.md` of the install folder.
