<!--
---
id: CopilotCLI-00
title: !translate Quick Start
description: !translate Install GitHub Copilot CLI, sign in with your GitHub account, and verify that everything works.
audience: Developers / Students / Terminal users
slug: quick-start
weight: 1
---
-->

![Chapter 00: Quick Start](assets/chapter-header.png)

Welcome! In this chapter, you'll get GitHub Copilot CLI (Command Line Interface) installed, signed in with your GitHub account, and verified that everything works. This is a quick setup chapter. Once you're up and running, the real demos start in Chapter 01!

## 🎯 Learning Objectives

By the end of this chapter, you'll have:

- Installed GitHub Copilot CLI
- Signed in with your GitHub account
- Verified it works with a simple test

> ⏱️ **Estimated Time**: ~10 minutes (5 min reading + 5 min hands-on)

---

## ✅ Prerequisites
<a id="workshop-preflight"></a>

Complete this checklist **before the workshop day**. Each check takes about a minute and saves setup time during the session.

| # | You need | How to check | Used in |
|:-:|---|---|---|
| 1 | **GitHub account with Copilot access** | Open [github.com/settings/copilot](https://github.com/settings/copilot) and confirm you have a plan (see below) | All chapters |
| 2 | **GitHub Copilot CLI 1.0.116 or later** (stable release) | After [installation](#installation), run `copilot --version` | All chapters |
| 3 | **Git** | Run `git --version` | Cloning the course |
| 4 | **Python 3.10 or later** with **pytest** | Run `python --version` and `python -m pytest --version` (use `python3` on macOS/Linux if `python` isn't found). Install pytest with `python -m pip install pytest` if needed. | Chapters 00–07 |
| 5 | **Visual Studio Code 1.148 or later: the stable release, not Insiders** | In VS Code, select **Help → About** (macOS: **Code → About Visual Studio Code**), or run `code --version` | Chapter 06 |
| 6 | **Your Atlassian MCP server works in VS Code stable** | In VS Code, open the Command Palette, run **MCP: List Servers**, and check that your Atlassian server is listed and running | Chapter 06 |
| 7 | **Access to the workshop Jira project and Confluence space** | In a browser, open the Jira issue and Confluence page your facilitator sent you | Chapter 06 |
| 8 | **Terminal basics** | You're comfortable with commands like `cd` and `ls` | All chapters |

> 💡 **Why these versions?** The workshop was tested with GitHub Copilot CLI 1.0.116, the latest stable release on 26 November 2026. VS Code 1.148 was the latest stable VS Code release on that date. Older versions may show different commands or menus than the ones in this course.

> ⚠️ **Use VS Code stable, not VS Code Insiders.** Insiders keeps its own settings, MCP server list, and sign-ins. If your Atlassian MCP server is set up only in Insiders, tell your facilitator before the workshop. Chapter 06 expects the server to work in VS Code stable on the same computer where you run Copilot CLI.

**Need to update?**

- **Copilot CLI**: if `copilot --version` shows a version older than 1.0.116, run `copilot update stable`, then check `copilot --version` again. You can also update with the method you used to install it, for example `npm install -g @github/copilot@latest`, `winget upgrade GitHub.Copilot`, or `brew upgrade copilot-cli`.
- **VS Code**: select **Help → Check for Updates** (macOS: **Code → Check for Updates**). On Linux, update with your package manager.
- **Company-managed computer?** Use your organization's approved software update process. If you can't update before the workshop, tell your facilitator which versions you have.

### What "Copilot Access" Means

GitHub Copilot CLI requires an active Copilot subscription. You can check your status at [github.com/settings/copilot](https://github.com/settings/copilot). You should see one of:

- **Copilot Individual** - Personal subscription
- **Copilot Business** - Through your organization
- **Copilot Enterprise** - Through your enterprise
- **GitHub Education** - Free for verified students/teachers

If you see "You don't have access to GitHub Copilot," you'll need to use the free option, subscribe to a plan, or join an organization that provides access.

If you get Copilot through **Copilot Business** or **Copilot Enterprise**, an administrator must allow Copilot CLI and, for Chapter 06, MCP servers. Your facilitator checks this with your organization before the workshop.

---

## Installation

> ⏱️ **Time estimate**: Installation takes 2-5 minutes. Authentication adds another 1-2 minutes.

This workshop uses a **local installation only**. Copilot CLI must run on the same computer as VS Code so that it can use the Atlassian MCP connection you already have there (Chapter 06). Please don't use GitHub Codespaces, a dev container, WSL, or a remote SSH host for this workshop.

1. Clone the workshop repository to get the course samples on your machine:

    ```bash
    git clone https://github.com/annawiewer/copilot-cli-for-beginners-day2
    cd copilot-cli-for-beginners-day2
    ```

2. Install Copilot CLI using one of the following options.

    > 💡 **Not sure which to pick?** Use `npm` if you have Node.js installed. Otherwise, choose the option that matches your system.

    ### All Platforms (npm)

    ```bash
    # If you have Node.js installed, this is a quick way to get the CLI
    npm install -g @github/copilot
    ```

    ### macOS/Linux (Homebrew)

    ```bash
    brew install copilot-cli
    ```

    ### Windows (WinGet)

    ```bash
    winget install GitHub.Copilot
    ```

    ### macOS/Linux (Install Script)

    ```bash
    curl -fsSL https://gh.io/copilot-install | bash
    ```

3. Check that you have version **1.0.116 or later**:

    ```bash
    copilot --version
    ```

    If the version is older, run `copilot update stable` or follow [Need to update?](#workshop-preflight), then check the version again.

<details>
<summary>Optional: Enable shell tab completion</summary>

Shell tab completion lets you press **Tab** to complete `copilot` subcommands, command options, and some option values. This is optional, but it can be handy once you're comfortable using the CLI.

Copilot CLI currently supports completion scripts for Bash, Zsh, and Fish:

```shell
# Bash, current session only
source <(copilot completion bash)

# Bash, persistent on Linux
copilot completion bash | sudo tee /etc/bash_completion.d/copilot

# Zsh
copilot completion zsh > "${fpath[1]}/_copilot"

# Fish
copilot completion fish > ~/.config/fish/completions/copilot.fish
```

Restart your shell after adding persistent completion. PowerShell is supported for running Copilot CLI on Windows, but `copilot completion` currently supports only Bash, Zsh, and Fish.

</details>

---

## Authentication

Open a terminal window at the root of the `copilot-cli-for-beginners-day2` repository, start the CLI and allow access to the folder.

```bash
copilot
```

You'll be asked to trust the folder containing the repository (if you haven't already). You can trust it one time or across all future sessions.

<img src="assets/copilot-trust.png" alt="Trusting files in a folder with the Copilot CLI" width="800"/>

After trusting the folder, you can sign in with your GitHub account.

```
> /login
```

**What happens next (local terminal):**

1. Choose to sign into your GitHub.com account or an enterprise account.
2. Select `Sign in with your browser (recommended)`
3. Your browser opens automatically to GitHub's authorization page. Sign in to GitHub if you haven't already.
4. Select "Authorize" to grant GitHub Copilot CLI access.
5. Return to your terminal — you're now signed in!

> 💡 **Remote or headless terminals**: If you're on a remote server or a terminal without a browser (such as SSH), Copilot CLI falls back to the **device code flow** instead. You'll see a one-time code like `ABCD-1234`. Visit [github.com/login/device](https://github.com/login/device) in a browser on another machine and enter the code to complete sign-in. To force a specific flow, use `copilot login --web-flow` to use the browser popup or `copilot login --device-code` to use the code-based flow. You can also pick interactively with `/login`.
> 
> <img src="assets/auth-device-flow.png" alt="Device Authorization Flow - showing the 5-step process from terminal login to signed-in confirmation" width="800"/>
>
 
*The browser-based flow: your browser opens automatically and you authorize in one click. On remote/headless terminals, a device code is shown instead.*

**Tip**: The sign-in persists across sessions. You only need to do this once unless your token expires or you explicitly sign out.

---

## Verify It Works

### Step 1: Test Copilot CLI

Now that you're signed in, let's verify that Copilot CLI is working for you. In the terminal, start the CLI if you haven't already:

```
> Say hello and tell me what you can help with
```

After you receive a response, you can exit the CLI:

```
> /exit
```

---

<details>
<summary>🎬 See it in action!</summary>

![Hello Demo](assets/hello-demo.gif)

*Demo output varies. Your model, tools, and responses will differ from what's shown here.*

</details>

---

**Expected output**: A friendly response listing Copilot CLI's capabilities.

### Step 2: Run the Sample Book App

The course provides a sample app that you'll explore and improve throughout the course using the CLI *(You can see the code for this in /samples/book-app-project)*. Check that the *Python book collection terminal app* works before you get started. Run `python` or `python3` depending on your system.

> **Note:** The primary examples shown throughout the course use Python (`samples/book-app-project`), so you'll need [Python 3.10+](https://www.python.org/downloads/) on your machine. JavaScript (`samples/book-app-project-js`) and C# (`samples/book-app-project-cs`) versions are also available if you prefer to work with those languages. Each sample has a README with instructions for running the app in that language.

```bash
cd samples/book-app-project
python book_app.py list
```

**Expected output**: A list of 5 books including "The Hobbit", "1984", and "Dune". Books you've already read are marked with `[x]`.

### Step 3: Try Copilot CLI with the Book App

Navigate back to the repository root first (if you ran Step 2):

```bash
cd ../..   # Back to the repository root if needed
copilot 
> What does @samples/book-app-project/book_app.py do?
```

**Expected output**: A summary of the book app's main functions and commands.

If you see an error, check the [troubleshooting section](#troubleshooting) below.

Once you're done you can exit the Copilot CLI:

```
> /exit
```

---

## ✅ You're Ready!

That's it for installation. The real fun starts in Chapter 01, where you'll:

- Watch AI review the book app and find code quality issues instantly
- Learn three different ways to use Copilot CLI
- Generate working code from plain English

**[Continue to Chapter 01: First Steps →](../01-setup-and-first-steps/README.md)**

---

## Troubleshooting

### "copilot: command not found"

The CLI isn't installed. Try a different installation method:

```bash
# If brew failed, try npm:
npm install -g @github/copilot

# Or the install script:
curl -fsSL https://gh.io/copilot-install | bash
```

### "You don't have access to GitHub Copilot"

1. Verify you have a Copilot subscription at [github.com/settings/copilot](https://github.com/settings/copilot)
2. Check that your organization permits CLI access if using a work account

### `copilot --version` shows a version older than 1.0.116

Update to the latest stable release, then check again:

```bash
copilot update stable
copilot --version
```

If that doesn't work, update with the method you used to install it (for example `npm install -g @github/copilot@latest`, `winget upgrade GitHub.Copilot`, or `brew upgrade copilot-cli`). On a company-managed computer, use your organization's approved update process.

### "Authentication failed"

Re-authenticate:

```bash
copilot
> /login
```

### Browser doesn't open automatically

On remote or headless terminals, the device code flow is used instead. Your terminal will display a one-time code. Visit [github.com/login/device](https://github.com/login/device) and enter the code, then authorize access.

### Token expired

Simply run `/login` again:

```bash
copilot
> /login
```

### Still stuck?

- Check the [GitHub Copilot CLI documentation](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)
- Search [GitHub Issues](https://github.com/github/copilot-cli/issues)

---

## 🔑 Key Takeaways

1. **Install locally for this workshop** - Copilot CLI runs on the same computer as VS Code, so Chapter 06 can reuse your existing Atlassian MCP connection
2. **Check your versions first** - Copilot CLI 1.0.116 or later and VS Code stable 1.148 or later (not Insiders)
3. **Multiple installation methods** - Choose what works for your system (Homebrew, WinGet, npm, or install script)
4. **One-time authentication** - Login persists until token expires
5. **The book app works** - You'll use `samples/book-app-project` throughout the entire course

> 📚 **Official Documentation**: [Install Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/cli-getting-started) for installation options and requirements.

> 📋 **Quick Reference**: See the [GitHub Copilot CLI command reference](https://docs.github.com/en/copilot/reference/cli-command-reference) for a complete list of commands and shortcuts.

---

**[Continue to Chapter 01: First Steps →](../01-setup-and-first-steps/README.md)**
