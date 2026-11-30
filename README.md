# Včela

Windows desktop app for working on Azure DevOps tasks with Claude Code sessions in reusable git worktrees. Claude runs
under your IdeaClaude sandbox account (`<you>-claude`); git, builds, runs and Azure DevOps calls run as you.

This repository holds the releases and the workflow files Včela runs. The app's source is private.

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

[`workflows/`](workflows) holds the steps every task goes through: `default.json` for every project, and a file per
project that does otherwise, such as `IdeaStatiCa.json`. Their format is in [workflows/README.md](workflows/README.md).

To change it, use the **Vcela-public** project in Včela's sidebar (Clone it once): ask Claude in one of its worktrees,
or open the title bar's **Workflow** and click **Edit**. Push the branch and open a PR here; once it is merged, the
next release brings it to everyone.
