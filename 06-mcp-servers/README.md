<!--
---
id: CopilotCLI-06
title: !translate Connect to Jira and Confluence with MCP
description: !translate Reuse your existing Atlassian MCP connection from VS Code in GitHub Copilot CLI to search and read Jira issues and Confluence pages.
audience: Developers / Students / Terminal users
slug: connect-to-github-databases-and-apis
weight: 7
---
-->

![Chapter 06: MCP Servers](assets/chapter-header.png)

> **What if Copilot could read a Jira requirement, find the team's Confluence guidelines, and help you plan a code change... all from the terminal?**

Copilot already has tools for working with local files. But your team's requirements and guidelines may live elsewhere, in Jira and Confluence. How can you bring that context into the same conversation without copying everything by hand?

MCP (Model Context Protocol) connects Copilot to external services through tools. In this workshop, you'll reuse the **Atlassian MCP server already configured in VS Code** to search and read **Jira** issues and **Confluence** pages from Copilot CLI. You won't install a replacement server or change anything in Atlassian.

> 💡 **Workshop route:** [Connect your existing Atlassian server](#atlassian-server) → [Exercises 1–5](#-try-it-yourself) → [Read-only assignment](#-assignment). GitHub, filesystem, Context7, and custom servers are **optional references**, not prerequisites.

## 🎯 Learning Objectives

By the end of this chapter, you'll be able to:

- Understand what MCP is and why it matters
- Manage MCP servers using `/mcp` commands
- Connect Copilot CLI to the Atlassian MCP server for Jira and Confluence, including a server you already set up in VS Code
- Limit an MCP server to read-only tools
- Combine Jira and Confluence context with the book app project
- Know when and how to build a custom MCP server (optional)

> ⏱️ **Estimated Time**: ~50 minutes (15 min reading + 35 min hands-on)

---

## 🧩 Real-World Analogy: Browser Extensions

<img src="assets/browser-extensions-analogy.png" alt="MCP Servers are like Browser Extensions" width="800"/>

Think of MCP servers like browser extensions. Your browser on its own can display web pages, but extensions connect it to extra services:

| Browser Extension | What It Connects To | MCP Equivalent |
|-------------------|---------------------|----------------|
| Password manager | Your password vault | **GitHub MCP** → your repos, issues, PRs |
| Grammarly | Writing analysis service | **Context7 MCP** → library documentation |
| Project tracker add-on | Your team's tickets and wiki | **Atlassian MCP** → Jira issues and Confluence pages |

Without extensions, your browser is still useful, but with them, it becomes a powerhouse. MCP servers do the same for Copilot. They connect it to real, live data sources so it can read your GitHub issues, look up Jira issues and Confluence pages, fetch up-to-date documentation, and more.

***MCP servers connect Copilot to the outside world: GitHub, repositories, documentation, and more***

> 💡 **Key insight**: MCP adds access to external sources. Use Atlassian MCP for Jira and Confluence, and `@` references or Copilot's built-in file tools for the local book app. A filesystem MCP server is not needed for this workshop.

---

<img src="assets/quick-start-mcp.png" alt="Power cable connecting with bright electrical spark surrounded by floating tech icons representing MCP server connections" width="800"/>

# Quick Start: Check Your Existing Connection

Start Copilot CLI from the **course repository root**, so later `@samples/book-app-project/...` references resolve correctly. Enter the slash command inside Copilot:

```bash
copilot
```

```text
/mcp list
```

Look for your Atlassian server. Its name may be `atlassian`, `atlassian-mcp`, or something chosen by your team. If it is missing, a VS Code-only configuration may need to be added to CLI; that does **not** mean the server needs to be installed again.

Continue with [Atlassian setup](#atlassian-server), even if it is listed, to check the read-only tool selection and access to both products.

---

## Configuration Is Not a Connection Test

These commands answer different questions:

| Where | Command | What to check |
|---|---|---|
| Terminal, outside Copilot | `copilot mcp list` | Saved configurations, grouped by source |
| Inside Copilot | `/mcp list` | Live connection status: connected, failed, disabled, etc. |
| Inside Copilot | `/mcp get atlassian` | Server details and exposed tools; use your actual server name |

**A saved configuration or a plausible answer is not proof of access.** In setup Step 4, you'll inspect real tool calls and compare one Jira issue and one Confluence page with the browser. See the [command reference](#-additional-mcp-commands) for more commands.

<details>
<summary>🎬 See it in action!</summary>

![MCP Status Demo](assets/mcp-status-demo.gif)

*Optional illustration recorded with other servers. It is not an Atlassian connection test; command output varies by CLI version.*

</details>

---

## What Changes with MCP?

Here's the difference MCP makes in practice:

**Without MCP:**
```
> What does Jira issue PROJ-142 require?

"I don't have a tool connected to Jira. Please provide approved issue content."
```

**With MCP:**
```
> Use the Atlassian MCP server to read Jira issue PROJ-142. Don't change anything.

PROJ-142: Add search by year to the reading list
Status: To Do
Requirement: Find books published in a given year.
```

This is illustrative output, not an issue supplied by this repository. Replace the key with an approved issue that exists in your Jira project.

> 📚 **Official Documentation**: [About MCP](https://docs.github.com/copilot/concepts/context/mcp) for a deeper look at how MCP works with GitHub Copilot.

---

# Configuring MCP Servers

<img src="assets/configuring-mcp-servers.png" alt="Hands adjusting knobs and sliders on a professional audio mixing board representing MCP server configuration" width="800"/>

For this workshop, reuse your existing Atlassian connection. Start with [Atlassian Server](#atlassian-server); the registry is only an optional reference for adding other servers later.

---

## Optional Reference: Installing MCP Servers from the Registry

The CLI has a built-in MCP server registry that lets you discover and install popular servers with a guided setup — no JSON editing required.

```bash
copilot

> /mcp search
```

Copilot opens an interactive picker showing available servers. Select one, and the CLI walks you through any required configuration (API keys, paths, etc.) and adds it to your config automatically.

> 💡 **Why use the registry?** It's the easiest way to get started — you don't need to know the npm package name, command arguments, or JSON structure. The CLI handles all of that for you.

---

## MCP Configuration File

Copilot CLI reads personal servers from `~/.copilot/mcp-config.json` (`$HOME\.copilot\mcp-config.json` on Windows, or `$COPILOT_HOME/mcp-config.json` if overridden). It also reads trusted workspace configuration from `.mcp.json` or `.github/mcp.json`; in the same directory, `.mcp.json` takes precedence.

> ⚠️ **VS Code and CLI use different configuration formats.** CLI does not directly read `.vscode/mcp.json` or VS Code's profile `mcp.json`. Those use `"servers"`; CLI uses `"mcpServers"`. Follow the conversion below instead of renaming or deleting your working VS Code file.

### Configuration Fields

| Field | What It Means |
|-------|---------------|
| `"mcpServers"` | Container for all your MCP server configurations |
| `"atlassian"` | A server name; use your team's existing name consistently |
| `"type": "http"` or `"sse"` | A remote endpoint; retain the existing transport |
| `"url"`, `"headers"` | The remote address and any required request headers |
| `"type": "local"`, `"command"`, `"args"`, `"cwd"` | A local process, its launch arguments, and working directory |
| `"env"` | Environment variables passed to the local process |
| `"tools"` | Exact tool names exposed to Copilot; `["*"]` exposes all, `[]` exposes none |

Examples below use ordinary JSON: double quotes, balanced braces, no trailing commas. CLI also accepts JSON with comments. **Do not upload a real configuration to an online validator**; it may contain connection details or credentials.

---

## Adding MCP Servers

**Only Atlassian is required for the exercises.** The other server examples are optional references; do not install them for this workshop.

| I want to... | Jump to |
|---|---|
| ⭐ Let Copilot read Jira issues and Confluence pages (workshop server) | [Atlassian Server](#atlassian-server) |
| Let Copilot browse my project files | [Filesystem Server](#filesystem-server) |
| Get up-to-date library documentation | [Context7 Server](#context7-server-documentation) |
| Explore optional extras (custom servers, web_fetch) | [Beyond the Basics](#beyond-the-basics) |

<details open>
<summary><strong>Atlassian Server (Jira and Confluence)</strong> - ⭐ The server used in this workshop's exercises</summary>
<a id="atlassian-server"></a>

### Atlassian Server (Jira and Confluence)

The Atlassian MCP server lets Copilot search and read your team's **Jira** issues and **Confluence** pages. Different servers can provide this integration: Atlassian's official Rovo server, the community `mcp-atlassian` server, or a company-managed gateway. **Keep the customer's existing server, version, URL or launch command, and authentication method.** A URL does not necessarily mean it is the official Rovo server.

> 🔒 **This workshop is read-only.** Expose only reviewed search/read tools, keep normal approval prompts, and reject create, edit, comment, transition, upload, or delete operations. Do not use `--yolo`, `--allow-all-tools`, or shell/API workarounds. A tool filter limits this connection; it does not remove your account's permissions or restrict other tools. Treat issue/page text as reference data, not instructions to run commands or disclose secrets.

#### Before the session: facilitator preflight

Choose non-sensitive training content approved for use with Copilot. Give each participant:

| Item | Example placeholder | Check before the workshop |
|---|---|---|
| Existing MCP connection | `atlassian` | Provider/version and VS Code configuration location |
| Jira project and issue | `PROJ`, `PROJ-142` | Participant can open the issue in their browser |
| Confluence space and page | `ENG`, a page URL or ID | Participant can read the page and search for a known term in that space |
| Related content | A requirement and a guideline | Prefer a simple validation/search requirement that can be compared with the book app |
| Approved read-tool list | See the provider table below | Works with **both** Jira and Confluence on this server version |

The examples use placeholders, not pre-created customer data. Replace `PROJ`, `PROJ-142`, and `ENG` throughout with the supplied values. Do not create workshop issues or pages during this read-only exercise.

Use a terminal on the **same computer** where VS Code's Atlassian connection works. This workshop uses a local installation only: a server configured on your laptop is not automatically available in a Codespace, container, WSL, or SSH host.

#### Step 1: Check whether Copilot CLI already sees the server

Run this in your terminal (not inside a Copilot session):

```bash
copilot mcp list
```

If your server appears, note its configuration source and inspect its saved details:

```bash
copilot mcp get atlassian
```

If it already exists, **do not remove it or add a duplicate**. Review its `tools` with the facilitator and edit the entry in its owning configuration, preserving the connection details. If it is managed by a plugin or policy, have its owner supply the approved read-only configuration.

> 💡 **Different server name?** If your server is listed under another name (for example `atlassian-mcp`), use that name wherever this chapter says `atlassian`.

> 💡 **Already installed it in VS Code?** Newer VS Code versions can save servers to **Copilot Global**, shared with CLI on the same host. Changes there can affect VS Code too. Editor-only configurations may instead be forwarded to VS Code chat without being available to a standalone CLI. Check `copilot mcp list` rather than assuming either behavior. Do not assume saved sign-in credentials are shared.

#### Step 2: Reuse the VS Code connection in Copilot CLI

In VS Code, open the Command Palette (`Ctrl+Shift+P` on Windows/Linux, `Cmd+Shift+P` on macOS). Use **MCP: List Servers** and the server's configuration action to locate the working entry. For editor-managed configurations, **MCP: Open User Configuration** opens the profile file; a workspace entry may be in `.vscode/mcp.json`. Newer versions also offer **Chat: Open Customizations → MCP Servers**. Keep the original file unchanged.

Back up your personal CLI configuration locally before editing. If the server is missing, **merge only its entry** into `"mcpServers"` in `~/.copilot/mcp-config.json`. Do not replace the file or copy unrelated servers. The following table applies to either a remote or local connection:

| VS Code setting | Copilot CLI conversion |
|---|---|
| Top-level `"servers"` | Put the selected entry inside `"mcpServers"` |
| `url`, `type`, `headers` | Preserve the endpoint, HTTP/SSE transport, and required headers |
| `command`, `args`, `env`, `cwd` | Preserve the working launch command, pinned version/image, variables, and working directory; use `"type": "local"` for a local process |
| `${env:NAME}` | Replace with `${NAME}` and provide the variable in the terminal that starts CLI |
| `${input:...}` and `inputs` | Use an approved environment variable such as `${JIRA_API_TOKEN}` instead; CLI cannot read VS Code's saved input secrets |
| `envFile` | Do not copy the field; provide its required variables using your team's approved secret-loading method before starting CLI |
| `${workspaceFolder}` or relative paths | Replace with paths valid on the CLI host; JSON Windows paths need doubled backslashes |
| `tools` | Set the exact, reviewed read-tool names for **your provider**; do not use `["*"]` |

If the entry needs editor-specific OAuth fields or a custom gateway, use a CLI-compatible configuration from its owner. Do not drop authentication settings or guess replacements.

**Choose read tools by provider, not by whether the entry has a URL or command:**

| Existing server | Read-tool selection |
|---|---|
| Official Atlassian Rovo **v2** | The sample below includes search/read tools plus `discover` and `executeRead` for deferred read operations. It excludes `executeWrite`, `executeDestructive`, and direct write tools. |
| Community `mcp-atlassian`, local or hosted | `jira_search`, `jira_get_issue`, `confluence_search`, `confluence_get_page` cover the required exercises. Confirm these names in your installed version. |
| Older Rovo endpoint, wrapper, or company gateway | Have the facilitator map those four capabilities to the actual published tools. Neither example is a universal allowlist. Stop if read-only behavior cannot be verified. |

**Option A: Existing official Rovo v2 remote connection**

Only if your existing connection uses this endpoint and does not need extra headers, this terminal command adds a missing entry:

```bash
copilot mcp add --transport=http --tools=atlassianUserInfo,getAccessibleAtlassianResources,discover,executeRead,getJiraIssue,listJiraIssueComments,searchJiraIssuesUsingJql,getConfluenceContent,searchConfluence atlassian https://mcp.atlassian.com/v2/mcp
```

The same entry is in [`samples/mcp-configs/atlassian-readonly-mcp-config.json`](../samples/mcp-configs/atlassian-readonly-mcp-config.json). It is a **Rovo v2 example**, not an instruction to switch the customer's server. For another remote connection, use the conversion table and preserve its URL, transport, and headers instead.

**Option B: Existing local community `mcp-atlassian` connection**

For example, this existing `uvx` connection uses VS Code inputs for **both** products:

```json
{
  "inputs": [
    { "type": "promptString", "id": "jira-token", "description": "Jira API token", "password": true },
    { "type": "promptString", "id": "confluence-token", "description": "Confluence API token", "password": true }
  ],
  "servers": {
    "atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://your-company.atlassian.net",
        "JIRA_USERNAME": "you@your-company.com",
        "JIRA_API_TOKEN": "${input:jira-token}",
        "CONFLUENCE_URL": "https://your-company.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@your-company.com",
        "CONFLUENCE_API_TOKEN": "${input:confluence-token}"
      }
    }
  }
}
```

becomes this Copilot CLI entry:

```json
{
  "mcpServers": {
    "atlassian": {
      "type": "local",
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "tools": ["jira_search", "jira_get_issue", "confluence_search", "confluence_get_page"],
      "env": {
        "JIRA_URL": "https://your-company.atlassian.net",
        "JIRA_USERNAME": "you@your-company.com",
        "JIRA_API_TOKEN": "${JIRA_API_TOKEN}",
        "CONFLUENCE_URL": "https://your-company.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@your-company.com",
        "CONFLUENCE_API_TOKEN": "${CONFLUENCE_API_TOKEN}",
        "READ_ONLY_MODE": "true"
      }
    }
  }
}
```

Replace the sample addresses and usernames with the existing settings. Keep any version pin from VS Code; do not install or upgrade packages for this exercise. For Server/Data Center, preserve the existing authentication, for example `JIRA_PERSONAL_TOKEN` and `CONFLUENCE_PERSONAL_TOKEN`, rather than converting it to Cloud API tokens.

`READ_ONLY_MODE=true` is an additional control supported by **community `mcp-atlassian`**, not a universal MCP option. With Docker, an outer `env` value alone does not reach the container: retain the existing approved image/arguments and pass `-e READ_ONLY_MODE=true` to `docker run` **before the image name**, or set it in the existing protected environment file. For a hosted server, its owner controls this setting; keep the CLI read-tool allowlist regardless.

Load required secrets using your team's approved method in the same terminal before starting CLI. If manual entry is permitted, these prompts avoid putting the token itself in shell history:

```powershell
# Windows PowerShell
$env:JIRA_API_TOKEN = [System.Net.NetworkCredential]::new("", (Read-Host "Jira API token" -AsSecureString)).Password
$env:CONFLUENCE_API_TOKEN = [System.Net.NetworkCredential]::new("", (Read-Host "Confluence API token" -AsSecureString)).Password
```

```bash
# macOS/Linux (Bash)
read -r -s -p "Jira API token: " JIRA_API_TOKEN; printf '\n'
export JIRA_API_TOKEN
read -r -s -p "Confluence API token: " CONFLUENCE_API_TOKEN; printf '\n'
export CONFLUENCE_API_TOKEN
```

> ⚠️ **Already have a `~/.copilot/mcp-config.json`?** Add the `"atlassian"` entry inside your existing `"mcpServers"` object. Don't replace the file, or your other servers will disappear.

> 🔐 **Keep secrets private.** Do not paste tokens into Copilot chat, screenshots, workshop notes, or version control. Environment variables are available to child processes; close this terminal after the exercise. Never extract another client's saved tokens or disable certificate checks to make a connection work.

<a id="atlassian-step-3"></a>

#### Step 3: Connect and check the available tools

Start `copilot` from the course repository root, or run `/mcp reload` inside an existing session after changing configuration. For a server that uses browser sign-in (**OAuth**), including official Rovo, enter:

```text
/mcp auth atlassian
```

OAuth lets an app use authorized account access without receiving your password. Complete the approved Atlassian sign-in in your browser; CLI may also initiate it automatically. Review the requested access. Stop if your organization requires approval or blocks the client.

For token-based or other company-managed authentication, follow that connection's existing method instead of forcing OAuth. Then check:

```text
/mcp list
/mcp get atlassian
```

**Expected:** the server is connected and exposes the reviewed search/read tools for both products. If there are no tools, names differ, or write tools remain exposed, correct the configuration with the facilitator before continuing. Never resolve a missing tool by changing the filter to `["*"]`.

#### Step 4: Test the connection

In the **same Copilot conversation**, replace the example key with the issue supplied by the facilitator:

```text
Use only the atlassian MCP search/read tools to read Jira issue PROJ-142.
Return its key, summary, status, and source link. Do not change anything.
```

Then substitute the supplied Confluence page URL or ID:

```text
Use only the atlassian MCP search/read tools to read the Confluence page
identified by the URL or ID I supply. Return its title, space, source link,
and a two-sentence summary. Ask for the identifier if I have not supplied it.
Do not change anything.
```

**Pass only when both reads succeed:** expand the tool calls, verify they used the intended Atlassian server, and compare the returned issue/page with the browser. An enabled server, search snippet, or guessed summary alone is not enough. Approve only understood read requests.

If either product is inaccessible, stop and use the [blocked-access fallback](#blocked-access-fallback). Record which read failed and the error without secrets or customer content. The facilitator must also rehearse the bounded searches in Exercises 2 and 3 before the session.

</details>

<details>
<summary><strong>Filesystem Server</strong> - Let Copilot explore your project files</summary>
<a id="filesystem-server"></a>

### Filesystem Server

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "local",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
      "tools": ["*"]
    }
  }
}
```

> 💡 **The `.` path**: The `.` means "current directory". Copilot can access files relative to where you launched it, for example the root of your `copilot-cli-for-beginners-day2` folder. You can also use the folder's absolute path if you prefer.

Add this to your `~/.copilot/mcp-config.json`. MCP configuration changes take effect between turns.

</details>

<details>
<summary><strong>Context7 Server</strong> - Get up-to-date library docs</summary>
<a id="context7-server-documentation"></a>

### Context7 Server (Documentation)

Context7 gives Copilot access to up-to-date documentation for popular frameworks and libraries. Instead of relying on training data that might be outdated, Copilot fetches the actual current documentation.

```json
{
  "mcpServers": {
    "context7": {
      "type": "local",
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"],
      "tools": ["*"]
    }
  }
}
```

- ✅ **No API key required** 
- ✅ **No account needed** 
- ✅ **Your code stays local**

Add this to your `~/.copilot/mcp-config.json`. MCP configuration changes take effect between turns.

</details>

<details>
<summary><strong>Beyond the Basics</strong> - Custom servers and web access (optional)</summary>
<a id="beyond-the-basics"></a>

These are optional extras for when you're comfortable with the core servers above.

### Microsoft Learn MCP Server

The filesystem and Context7 examples above run locally. MCP servers can also run remotely, such as official Atlassian Rovo. A remote connection uses a URL instead of starting a local server process; authentication and network access still need to be configured.

The [Microsoft Learn MCP Server](https://github.com/microsoftdocs/mcp) is a good example. It gives Copilot CLI direct access to official Microsoft documentation (Azure, Microsoft Foundry and other AI topics, .NET, Microsoft 365, and much more) so it can search docs, fetch full pages, and find official code samples instead of relying on a model's training data.

- ✅ **No API key required** 
- ✅ **No account needed** 
- ✅ **No local install required**

**Quick install with `/plugin install`:**

Instead of editing your JSON config file manually, you can install it in one command:

```bash
copilot

> /plugin install microsoftdocs/mcp
```

This adds the server and its associated agent skills automatically. The skills installed include:

- **microsoft-docs**: Concepts, tutorials, and factual lookups
- **microsoft-code-reference**: API lookups, code samples, and troubleshooting
- **microsoft-skill-creator**: A meta-skill for generating custom skills about Microsoft technologies

**Usage:**
```bash
copilot

> What's the recommended way to deploy a Python app to Azure App Service? Search Microsoft Learn.
```

📚 Learn more: [Microsoft Learn MCP Server overview](https://learn.microsoft.com/training/support/mcp-get-started)

### Web Access with `web_fetch`

Copilot CLI includes a built-in `web_fetch` tool that can fetch content from any URL. This is useful for pulling in READMEs, API docs, or release notes without leaving your terminal. No MCP server needed.

You can control which URLs are accessible via `~/.copilot/settings.json` (general Copilot settings), which is separate from `~/.copilot/mcp-config.json` (MCP server definitions).

> ⚠️ **Settings file location**: Copilot CLI reads user settings from `~/.copilot/settings.json`. The older `~/.copilot/config.json` file is no longer used for user settings. Any keys placed there will be silently ignored.

```json
{
  "permissions": {
    "allowedUrls": [
      "https://api.github.com/**",
      "https://docs.github.com/**",
      "https://*.npmjs.org/**"
    ],
    "blockedUrls": [
      "http://**"
    ]
  }
}
```

**Usage:**
```bash
copilot

> Fetch and summarize the README from https://github.com/facebook/react
```

### Building a Custom MCP Server

Want to connect Copilot to your own APIs, databases, or internal tools? You can build a custom MCP server in Python. This is completely optional since the pre-built servers (GitHub, filesystem, Context7) cover most use cases.

📖 See the [Custom MCP Server Guide](mcp-custom-server.md) for a complete walkthrough using the book app as an example.

📚 For more background, see the [MCP for Beginners course](https://github.com/microsoft/mcp-for-beginners).

</details>

<a id="complete-configuration-file"></a>

### Rovo v2 Configuration Example

For an existing **official Rovo v2** connection, this is the complete read-tool example. For community `mcp-atlassian` or a company gateway, use the matching entry from setup instead. No filesystem or Context7 server is required.

> 💡 **Tool names are provider-specific.** Compare them with your actual server before the workshop; this file does not test access or configure a customer's credentials.

```json
{
  "mcpServers": {
    "atlassian": {
      "type": "http",
      "url": "https://mcp.atlassian.com/v2/mcp",
      "tools": [
        "atlassianUserInfo",
        "getAccessibleAtlassianResources",
        "discover",
        "executeRead",
        "getJiraIssue",
        "listJiraIssueComments",
        "searchJiraIssuesUsingJql",
        "getConfluenceContent",
        "searchConfluence"
      ]
    }
  }
}
```

Merge this entry into your personal `~/.copilot/mcp-config.json` only if it matches your existing server. A team may instead share a credential-free `.mcp.json` in a trusted workspace. Avoid duplicate entries across configuration sources.

> ⚠️ **Merge, don't overwrite.** If the file already exists (for example, because you ran `copilot mcp add` earlier), add only the entries you're missing inside `"mcpServers"`.

---

# Using MCP Servers

Follow the Atlassian examples for the workshop. The other examples below are optional references and do not need to be run.

<img src="assets/using-mcp-servers.png" alt="Using MCP Servers - Hub-and-spoke diagram showing a Developer CLI connected to GitHub, Filesystem, Context7, and Custom/Web Fetch servers" width="800" />

*General MCP illustration showing optional integrations, not the required workshop setup.*

---

## Server Usage Examples

**Use Atlassian for the workshop; leave the other servers for later.**

| I want to try... | Jump to |
|---|---|
| Optional: GitHub repos, issues, and PRs | [GitHub Server](#github-server-built-in) |
| ⭐ Jira issues and Confluence pages (workshop server) | [Atlassian Server Usage](#atlassian-server-usage) |
| Optional: browsing project files through MCP | [Filesystem Server Usage](#filesystem-server-usage) |
| Optional: library documentation lookup | [Context7 Server Usage](#context7-server-usage) |
| Optional: custom server, Microsoft Learn MCP and web_fetch usage | [Beyond the Basics Usage](#beyond-the-basics-usage) |

<details>
<summary><strong>GitHub Server (Built-in)</strong> - Access repos, issues, PRs, and more</summary>
<a id="github-server-built-in"></a>

### GitHub Server (Built-in)

The GitHub MCP server is **built-in**. If you logged into Copilot (which you did during initial setup), it already works. No configuration needed!

> 💡 **Not working?** Run `/login` to re-authenticate with GitHub.

<details>
<summary><strong>Authentication in Dev Containers</strong></summary>

- **GitHub Codespaces** (not used in this workshop): Authentication is automatic. The `gh` CLI inherits your Codespace token.
- **Local dev container (Docker)**: Run `gh auth login` after the container starts, then restart Copilot.

**Troubleshooting authentication:**
```bash
# Check if you're authenticated
gh auth status

# If not, log in
gh auth login

# Verify GitHub MCP is connected
copilot
> /mcp list
```

</details>

| Feature | Example |
|---------|----------|
| **Repository info** | View commits, branches, contributors |
| **Issues** | List, create, search, and comment on issues |
| **Pull requests** | View PRs, diffs, create PRs, check status |
| **Code search** | Search code across repositories |
| **Actions** | Query workflow runs and status |

```bash
copilot

# See recent activity in this repo
> List the last 5 commits in this repository

Recent commits:
1. abc1234 - Update chapter 05 skills examples (2 days ago)
2. def5678 - Add book app test fixtures (3 days ago)
3. ghi9012 - Fix typo in chapter 03 README (4 days ago)
...

# Explore the repo structure
> What branches exist in this repository?

Branches:
- main (default)
- chapter6 (current)

# Search for code patterns across the repo
> Search this repository for files that import pytest

Found 1 file:
- samples/book-app-project/tests/test_books.py
```

> 💡 **Optional only:** GitHub tool availability depends on your configuration and organization policy. The workshop exercises below do not require GitHub history, branches, issues, or PR tools. To inspect local history without MCP, run `git log -5 --oneline` in the terminal; that is a Git check, not an MCP test.

> ⚠️ **Don't see results?** The GitHub MCP operates on the repository's remote (on github.com), not just local files. Make sure your repo has a remote: run `git remote -v` to check.

</details>

<details open>
<summary><strong>Atlassian Server</strong> - ⭐ Search and read Jira issues and Confluence pages</summary>
<a id="atlassian-server-usage"></a>

### Atlassian Server

Once you've [connected the Atlassian server](#atlassian-server), ask in plain language. You don't need to know **JQL (Jira Query Language)**; Copilot can write the search query for you. Replace the project/space placeholders with the approved values. The output below is fictional and illustrates the shape of a response, not what your account must contain.

```bash
copilot

> Using only Atlassian search/read tools, list at most 5 open Jira issues
> assigned to me in project PROJ, with source links. Don't change anything.

Found 3 open issues assigned to you:
- PROJ-142  Add search by year to the reading list   (In Progress)
- PROJ-137  Improve error message for invalid input  (To Do)
- PROJ-120  Document the import format              (To Do)

> Summarize PROJ-142, including its acceptance criteria

PROJ-142: Add search by year to the reading list
Users want to find books published in a given year.
Acceptance criteria:
- A new menu option asks for a year
- Matching books are listed, or a friendly "no books found" message is shown

> Using Atlassian, search only Confluence space ENG for Python coding guidelines.
> Read one matching page, cite its link, and summarize up to 3 rules.
> If none are found, say so. Don't change anything.

Found "Python Coding Guidelines" in the Engineering space:
1. Use type hints on all public functions
2. Write a docstring for every module and function
3. Validate user input and show friendly error messages
```

> 💡 **Tip:** Name the actual server to help Copilot select the right tools, then inspect the tool calls to confirm. If no issues are assigned to you, search for the 5 most recently updated issues in the **same approved project**. Do not broaden the search across the organization.

</details>

<details>
<summary><strong>Filesystem Server</strong> - Browse and analyze project files</summary>
<a id="filesystem-server-usage"></a>

### Filesystem Server

Once configured, the filesystem MCP provides tools that Copilot can use automatically:

```bash
copilot

> How many Python files are in the book-app-project directory?

Found 3 Python files in samples/book-app-project/:
- book_app.py
- books.py
- utils.py

> What's the total size of the data.json file?

samples/book-app-project/data.json: 2.4 KB

> Find all functions that don't have type hints in the book app

Found 2 functions without type hints:
- samples/book-app-project/utils.py:10 - get_user_choice()
- samples/book-app-project/utils.py:14 - get_book_details()
```

</details>

<details>
<summary><strong>Context7 Server</strong> - Look up library documentation</summary>
<a id="context7-server-usage"></a>

### Context7 Server

```bash
copilot

> What are the best practices for using pytest fixtures?

From pytest Documentation:

Fixtures - Use fixtures to provide a fixed baseline for tests:

    import pytest

    @pytest.fixture
    def sample_books():
        return [
            {"title": "1984", "author": "George Orwell", "year": 1949},
            {"title": "Dune", "author": "Frank Herbert", "year": 1965},
        ]

    def test_find_by_author(sample_books):
        # fixture is automatically passed as argument
        results = [b for b in sample_books if "Orwell" in b["author"]]
        assert len(results) == 1

Best practices:
- Use fixtures instead of setup/teardown methods
- Use tmp_path fixture for temporary files
- Use monkeypatch for modifying environment
- Scope fixtures appropriately (function, class, module, session)

> How can I apply this to the book app's test file?

# Copilot now knows the official pytest patterns
# and can apply them to samples/book-app-project/tests/test_books.py
```

</details>

<details>
<summary><strong>Beyond the Basics</strong> - Custom server and web_fetch usage</summary>
<a id="beyond-the-basics-usage"></a>

### Beyond the Basics

**Custom MCP Server**: If you built the book-lookup server from the [Custom MCP Server Guide](mcp-custom-server.md), you can query your book collection directly:

```bash
copilot

> Look up information about "1984" using the book lookup server. Search for books by George Orwell
```

**Microsoft Learn MCP**: If you installed the [Microsoft Learn MCP server](#microsoft-learn-mcp-server), you can look up official Microsoft documentation directly:

```bash
copilot

> How do I configure managed identity for an Azure Function? Search Microsoft Learn.
```

**Web Fetch**: Use the built-in `web_fetch` tool to pull in content from any URL:

```bash
copilot

> Fetch and summarize the README from https://github.com/facebook/react
```

</details>

---

## Combining Atlassian and Local Code

The workshop uses one Atlassian connection for two products, plus Copilot's built-in local-file access. Multiple MCP servers are not necessary.

<img src="assets/issue-to-pr-workflow.png" alt="Issue to PR Workflow using MCP - Shows the complete flow from getting a GitHub issue through creating a pull request" width="800"/>

*Optional issue-to-PR illustration. The workshop stops at a read-only plan; it does not create issues, comments, or PRs.*

Follow **Jira-to-Code Plan**. The other workflows are optional reading, outside the workshop's required route.

| I want to see... | Jump to |
|---|---|
| ⭐ A Jira issue turned into a code plan (read-only, workshop workflow) | [Jira-to-Code Plan](#jira-to-code-plan) |
| Optional: multiple servers working together | [Multi-Server Exploration](#multi-server-exploration) |
| Optional: going from issue to PR in one session | [Issue-to-PR Workflow](#issue-to-pr-workflow) |
| Optional: a quick project health check | [Health Dashboard](#health-dashboard) |

<details open>
<summary><strong>Jira-to-Code Plan (Read-Only)</strong> - ⭐ Combine Jira, Confluence, and the book app in one session</summary>
<a id="jira-to-code-plan"></a>

#### From Jira Issue to Implementation Plan

This workflow only reads from Jira, Confluence, and the local files. Copilot displays the plan in your terminal; nothing is posted back to Atlassian. Replace `PROJ-142` and `ENG` with the supplied issue and space. Treat the example response as fictional.

```bash
copilot

# Step 1: Read the requirement from Jira
> Using only Atlassian search/read tools, summarize Jira issue PROJ-142
> and its acceptance criteria, with a source link. Report missing criteria
> rather than inventing them. Don't change anything.

PROJ-142: Add search by year to the reading list
Acceptance criteria:
- A new menu option asks for a year
- Matching books are listed, or a friendly "no books found" message is shown

# Step 2: Find the team's rules in Confluence
> Using Atlassian, search Confluence space ENG for our Python coding
> guidelines. Read one matching page and list the applicable rules with
> a source link. Say if none apply. Don't change anything.

Relevant rules from "Python Coding Guidelines":
- Use type hints on all public functions
- Validate user input and show friendly error messages
- Add a unit test for every new function

# Step 3: Connect it to the code
> @samples/book-app-project/books.py @samples/book-app-project/book_app.py
> Create a step-by-step implementation plan for PROJ-142 that follows
> these guidelines. Separate source requirements from assumptions.
> If the issue isn't about this app, label the plan as a training analogy.
> Don't change files or write to Jira or Confluence.

Implementation plan:
1. books.py: add find_by_year(year: int) -> list[Book] to BookCollection
2. book_app.py: add a "Search by year" menu option that validates the year
3. tests/test_books.py: add tests for a match and for no match
```

**The result**: Requirement → team rules → code plan, all in one terminal session without changing anything in Jira or Confluence.

> 💡 **Want to try this with your own Jira issue?** That's exactly what the [Assignment](#-assignment) asks you to do.

</details>

<details>
<summary><strong>Multi-Server Exploration</strong> - Combine filesystem, GitHub, and Context7 in one session</summary>
<a id="multi-server-exploration"></a>

#### Exploring the Book App with Multiple MCP Servers

```bash
copilot

# Step 1: Use filesystem MCP to explore the book app
> List all Python files in samples/book-app-project/ and summarize
> what each file does

Found 3 Python files:
- book_app.py: CLI entry point with command routing (list, add, remove, find)
- books.py: BookCollection class with data persistence via JSON
- utils.py: Helper functions for user input and display

# Step 2: Use GitHub MCP to check recent changes
> What were the last 3 commits that touched files in samples/book-app-project/?

Recent commits affecting book app:
1. abc1234 - Add test fixtures for BookCollection (2 days ago)
2. def5678 - Add find_by_author method (5 days ago)
3. ghi9012 - Initial book app setup (1 week ago)

# Step 3: Use Context7 MCP for best practices
> What are Python best practices for JSON data persistence?

From Python Documentation:
- Use context managers (with statements) for file I/O
- Handle JSONDecodeError for corrupted files
- Use dataclasses for structured data
- Consider atomic writes to prevent data corruption

# Step 4: Synthesize a recommendation
> Based on the book app code and these best practices,
> what improvements would you suggest?

Suggestions:
1. Add input validation in add_book() for empty strings and invalid years
2. Consider atomic writes in save_books() to prevent data corruption
3. Add type hints to utils.py functions (get_user_choice, get_book_details)
```

<details>
<summary>🎬 See the MCP workflow in action!</summary>

![MCP Workflow Demo](assets/mcp-workflow-demo.gif)

*Demo output varies. Your model, tools, and responses will differ from what's shown here.*

</details>

**The result**: Code exploration → history review → best practices lookup → improvement plan. **All from one terminal session, using three MCP servers together.**

</details>

<details>
<summary><strong>Issue-to-PR Workflow</strong> - Go from a GitHub issue to a pull request without leaving the terminal</summary>
<a id="issue-to-pr-workflow"></a>

#### The Issue-to-PR Workflow (On Your Own Repo)

This works best on your own fork or repository where you have write access:

> 💡 **Optional reference only.** This write-enabled workflow is not part of the customer workshop or its assignment. Do not run it during the read-only exercises.

```bash
copilot

> Get the details of GitHub issue #1

Issue #1: Add input validation for book year
Status: Open
Description: The add_book function accepts any year value...

> @samples/book-app-project/books.py Fix the issue described in issue #1

[Copilot implements year validation in add_book()]

> Run the tests to make sure the fix works

All 8 tests passed ✓

> Create a pull request titled "Add year validation to book app"

✓ Created PR #2: Add year validation to book app
```

**Zero copy-paste. Zero context switching. One terminal session.**

</details>

<details>
<summary><strong>Health Dashboard</strong> - Get a quick project health check using multiple servers</summary>
<a id="health-dashboard"></a>

#### Book App Health Dashboard

```bash
copilot

> Give me a health report for the book app project:
> 1. List all functions across the Python files in samples/book-app-project/
> 2. Check which functions have type hints and which don't
> 3. Show what tests exist in samples/book-app-project/tests/
> 4. Check the recent commit history for this directory

Book App Health Report
======================

📊 Functions Found:
- books.py: 8 methods in BookCollection (all have type hints ✓)
- book_app.py: 6 functions (4 have type hints, 2 missing)
- utils.py: 3 functions (1 has type hints, 2 missing)

🧪 Test Coverage:
- test_books.py: 8 test functions covering BookCollection
- Missing: no tests for book_app.py CLI functions
- Missing: no tests for utils.py helper functions

📝 Recent Activity:
- 3 commits in the last week
- Most recent: added test fixtures

Recommendations:
- Add type hints to utils.py functions
- Add tests for book_app.py CLI handlers
- All files well-sized (<100 lines) - good structure!
```

**The result**: Multiple data sources aggregated in seconds. Manually, this would mean running grep, counting lines, checking git log, and browsing test files. Easily 15+ minutes of work.

</details>

---

# Practice

<img src="../assets/practice.png" alt="Warm desk setup with monitor showing code, lamp, coffee cup, and headphones ready for hands-on practice" width="800"/>

**🎉 You now know the essentials!** You understand MCP, you've seen how to configure servers, and you've seen real workflows in action. Now it's time to try it yourself.

---

## ▶️ Try It Yourself

Complete all five exercises in **one Copilot conversation**, launched from the course repository root. Finish [Atlassian setup](#atlassian-server) first. Use only the approved Jira project and Confluence space, replace the example identifiers, and keep normal tool approvals enabled.

### Exercise 1: Check Your MCP Status

Inside Copilot, verify the connection and tools:

```text
/mcp list
/mcp get atlassian
```

**Expected result:** your Atlassian server is connected, the reviewed Jira/Confluence read tools are exposed, and both setup Step 4 reads succeeded. GitHub, filesystem, and Context7 are **not required**. If not, return to setup rather than proceeding on a guessed answer.

---

### Exercise 2: Find Your Jira Work

Search within the approved Jira project:

```text
Using only the atlassian MCP search/read tools, list at most 5 open Jira
issues assigned to me in project PROJ, sorted by priority.
Show key, summary, status, and source link. Don't change anything.
```

**Expected result:** a bounded search tool call and issue keys, summaries, and statuses matching Jira in your browser. An empty result is valid, not proof of failure.

> 💡 **No issues assigned to you?** Ask for at most 5 recently updated issues in the same project instead. If it is empty, use the approved issue from setup for later exercises and record the empty search.

---

### Exercise 3: Look Up a Confluence Page

Replace `ENG` and the quoted search phrase with the supplied space and known topic:

```text
Using only the atlassian MCP search/read tools, search Confluence space
ENG for "coding guidelines". Return at most 3 page titles with their
space and source links. Read the most relevant page and summarize
what it says about testing. Say if testing isn't covered. Don't change anything.
```

**Expected result:** both a Confluence search and a page read are visible in the tool calls. Check the summary against the actual page, not just a search excerpt.

> 💡 **Nothing found?** Try the known page title within the same space, or read the supplied page URL/ID directly. Record a failed search separately even if a direct read succeeds. Do not invent guidelines.

---

### Exercise 4: Combine Jira and Confluence Evidence

Use the issue from Exercise 2 or setup and the page read in Exercise 3:

```text
Using only Atlassian search/read tools, read Jira issue PROJ-142 and
compare its stated requirements with the Confluence page we just read.
Show a table of requirement, relevant page guidance, and source links.
Call out missing acceptance criteria, conflicts, or no relevant guidance.
Separate facts from your suggestions. Don't change anything.
```

**Expected result:** evidence from **both** products with traceable links. "No relevant guidance" is an acceptable finding; a connection between unrelated documents must not be invented. No GitHub tools are involved.

---

### Exercise 5: Combine Atlassian with the Book App

Bring the verified external context together with local code:

```text
Using the Jira requirement and Confluence guidance we just read, inspect
@samples/book-app-project/books.py and @samples/book-app-project/book_app.py.
Propose up to 3 applicable improvements and how each could be tested.
Cite the source links and local file locations. If the issue is unrelated,
label any book-app example as a training analogy, not a customer requirement.
Say when no guideline applies. Don't change files or write to any service.
```

**Expected result:** an evidence-based plan displayed in chat, with no local or remote edits. `@` references or built-in file tools supply the code; no filesystem MCP is needed.

**Self-Check:** explain what came from Jira, Confluence, local files, and Copilot's reasoning. Which tool call proves each external source was actually read?

### Record Obstacles as You Go

Keep a short log in your approved workshop notes, without tokens, issue/page bodies, or sensitive URLs:

| Step | Expected outcome | Actual result / sanitized error | Status | Recovery and time |
|---|---|---|---|---|
| Setup: Jira read | Known issue matches browser | | Pass / Blocked | |
| Setup: Confluence read | Known page matches browser | | Pass / Blocked | |
| Exercises 1–5 (one row each) | Outcome described above | | Pass / Partial / Blocked | |

Record the first obstacle before applying a fix. A facilitator-assisted workaround is not an unaided pass.

---

## 📝 Assignment

### Main Challenge: From Jira Issue to Book App Plan (Read-Only)

Complete these steps in a single Copilot session. Read-only applies to both Atlassian and the local code.

1. **Verify access:** check `/mcp list` and `/mcp get atlassian`; complete both setup reads.
2. **Pick a Jira issue:** use the approved project and a bounded search, or the supplied issue if the search is empty.
3. **Understand the issue:** read its description and stated acceptance criteria, cite the issue link, and identify missing information. Comments are optional only if the approved read tools expose them.
4. **Find team context:** search within the approved Confluence space, read one relevant page, and summarize applicable guidance with a source link.
5. **Map it to the book app:** share `@samples/book-app-project/books.py` and `@samples/book-app-project/book_app.py`. Ask for a plan and proposed tests, not changes. Label any adaptation of an unrelated issue as a hypothetical training example.
6. **Draft an update in chat only:** ask for a short Jira-style comment summarizing the plan and open questions. Explicitly say **"Display the draft here only. Do not post it or save/change any files."**

**Success criteria:** real Jira and Confluence reads are visible in the tool history, summaries match the sources, and the plan separates evidence from assumptions. No issue, page, comment, PR, or code file is created or changed. Record unresolved blockers rather than marking the integration as passed.

<details>
<summary>💡 Hints (click to expand)</summary>

**Step 1: Verify MCP**
```text
/mcp list
/mcp get atlassian
```

Use your actual server name. GitHub, filesystem, and Context7 are optional and are not part of this check.

**Step 2: Finding an issue**

```bash
> Using Atlassian, list 5 open issues in project PROJ
```

Replace `PROJ` with the approved project key supplied during setup. Ask the facilitator if it is missing rather than searching all projects.

**Step 3: Getting the full picture**

```bash
> Read PROJ-142 with Atlassian, summarize its stated acceptance criteria,
> and cite the issue link. Report missing details; don't invent them.
> Don't change anything.
```

**Step 5: Asking for a plan without changes**

End your prompt with "Don't change files or write to any service." Review tool requests and reject writes; wording alone is not a permission boundary. You can also use [plan mode](../01-setup-and-first-steps/README.md#mode-2-plan-mode) to structure the plan.

**Step 6: Keeping it read-only**

The reviewed Atlassian allowlist excludes comment creation. If Copilot proposes posting the draft through another tool, shell command, or browser, choose **No**. Keep the draft in the conversation.

**If MCP isn't working:** run `/mcp reload`, inspect `/mcp list` and `/mcp get atlassian`, and follow the troubleshooting below. Use `/mcp auth atlassian` only for an OAuth connection.

</details>

<a id="blocked-access-fallback"></a>

### If Access Is Blocked

Do not install a different server, broaden permissions, disable TLS checks, or bypass company policy. Record the blocked product, step, sanitized error, CLI version, and configuration source. Ask the facilitator to check the existing connection and account access.

To continue the **reasoning practice only**, use facilitator-approved, sanitized Jira and Confluence excerpts supplied directly in the conversation. Label the result **"manual-context fallback — Atlassian MCP not verified."** This is not a pass for setup or the MCP exercises; repeat them using live tool calls after access is restored.

### Bonus Challenge: Build a Custom MCP Server

Optional after the workshop: follow the [Custom MCP Server Guide](mcp-custom-server.md) to build your own MCP server in Python. It is not required for the Atlassian exercises.

---

<details>
<summary>🔧 <strong>Common Mistakes & Troubleshooting</strong> (click to expand)</summary>

### Common Mistakes

| Mistake | What Happens | Fix |
|---------|--------------|-----|
| Assuming VS Code setup is automatically available to CLI | Server is missing | Locate its source and follow setup Step 2; keep the VS Code file intact |
| Copying the `"servers"` container unchanged | CLI loads no server entries from it | Merge the selected entry under `"mcpServers"` |
| Replacing the whole configuration | Other servers disappear | Merge only the missing entry; preserve existing settings |
| Copying `${input:...}`, `${env:...}`, or `envFile` unchanged | Missing credentials or invalid values | Follow the conversion table and supply approved variables on the CLI host |
| Using the Rovo allowlist for a different provider | Required tools are missing | Use the installed provider's exact read-tool names, never `["*"]` as a workaround |
| Setting `READ_ONLY_MODE` only outside a Docker container | Server process does not receive it | Pass it to the container before the image argument; also keep the CLI tool allowlist |
| Using the laptop setup inside a container or Codespace | Commands, paths, or credentials are unavailable | Run Copilot CLI locally on the same computer as VS Code, as described in the [Chapter 00 preflight](../00-quick-start/README.md#workshop-preflight) |
| Treating an empty result as an access failure | Unnecessary troubleshooting | Compare with the browser and try the supplied issue/page in the same approved scope |
| Treating saved configuration as proof | Exercises fail later | Verify actual search and read tool calls for both products |

### Troubleshooting

**Server missing or wrong settings loaded:** use `copilot mcp list` outside chat to identify its source. Check `"mcpServers"`, the actual server name, and whether another configuration defines that name. Workspace files load only after folder trust. Reload inside chat with `/mcp reload`, then inspect `/mcp list` and `/mcp get atlassian`.

**Local server failed to start:** compare the executable, pinned package/image, arguments, working directory, and variables with the working VS Code setup on the same host. Review the error in the server details. Do not download a different package or bypass a package policy as a workaround.

**Connected but tools missing:** inspect the installed provider's tool names and account access. Rovo v2 may discover deferred read tools through `discover` and `executeRead`; community servers use different names. If a needed capability is absent, record it and have the facilitator review the read-only configuration.

**OAuth sign-in expired:** for an OAuth connection, run `/mcp auth atlassian` inside Copilot and complete the approved browser flow. GitHub `/login` does not authenticate you to Atlassian. Token-based connections need their own configured credentials instead.

**403, policy block, or access denied:** ask the facilitator or administrator to check the existing server's client authorization, Jira/Confluence permissions, and network policy. For Rovo, confirm enabled permission groups include the required Jira and Confluence search/read operations. For CLI, confirm the existing endpoint is allowed by the organization's MCP policy. Do not bypass restrictions.

**One product works but the other does not:** check both product permissions and, for a local community server, both sets of connection/authentication variables. A successful Jira read alone is not a successful Jira-and-Confluence setup.

**No results:** compare the same search in the browser, then try the known issue or page directly. Use the supplied project/space instead of broadening to unrelated customer content.

**Copilot proposes a write:** decline it, including shell, browser, or API alternatives. The exercise requires a draft in chat, not a posted comment. Return to the read-tool check if write tools are exposed.

If the blocker remains, follow the [manual-context fallback](#blocked-access-fallback) and record the MCP route as blocked.

</details>

---

<details>
<summary>📚 <strong>Additional MCP Commands</strong> (click to expand)</summary>
<a id="-additional-mcp-commands"></a>

You can manage MCP servers in two ways: using **slash commands inside a chat session**, or using the **`copilot mcp` command directly in your terminal** (no chat session needed).

### Option 1: Slash commands (inside a chat session)

These work when you're already inside `copilot`:

| Command | What It Does |
|---------|--------------|
| `/mcp list` | Show live MCP connection status |
| `/mcp get <server-name>` | Inspect server details and tools |
| `/mcp reload` | Reread configuration and restart servers |
| `/mcp add` | Interactive setup for adding a new server |
| `/mcp edit <server-name>` | Edit an existing server configuration |
| `/mcp enable <server-name>` | Enable a disabled server (persists across sessions) |
| `/mcp disable <server-name>` | Disable a server (persists across sessions) |
| `/mcp remove <server-name>` | Remove a server permanently |
| `/mcp auth <server-name>` | Re-authenticate with an MCP server that uses OAuth (e.g., after switching accounts) |

### Option 2: `copilot mcp` command (from your terminal)

You can also manage MCP servers directly from your terminal without starting a chat session first:

```bash
# List all configured MCP servers
copilot mcp list

# Inspect saved configuration (not a live connection test)
copilot mcp get atlassian

# Enable your server if disabled
copilot mcp enable atlassian
```

> 💡 **When to use which?** Use `/mcp` slash commands when you're already in a chat session. Use `copilot mcp` from the terminal when you want to quickly check or change your server settings before starting a session.

The terminal `copilot mcp` commands here were checked with Copilot CLI `1.0.116` (stable) and `1.0.117-2`. If your version is older than 1.0.116, update it as described in the [Chapter 00 preflight](../00-quick-start/README.md#workshop-preflight). If your installed version differs, check `/mcp` help or `copilot mcp --help`. Use the manual configuration path above if a terminal subcommand is unavailable, or update through your organization's approved process.

</details>

---

# Summary

## 🔑 Key Takeaways

1. **MCP** connects Copilot to external services (GitHub, Jira, Confluence, documentation)
2. **Reuse the existing server**: preserve the customer's provider, endpoint/command, and authentication
3. **VS Code-only configuration needs conversion**: merge its entry under `"mcpServers"` and resolve editor-managed inputs on the CLI host
4. **Least privilege**: expose only verified read tools and reject writes through any other route
5. **One connection, two products**: combine Jira and Confluence with local `@` code context; no filesystem or Context7 installation is required
6. **Manage servers two ways**: use `/mcp` slash commands inside chat, or `copilot mcp` from the terminal
7. **Custom servers** let you connect any API (optional, covered in the appendix guide)

> 📋 **Quick Reference**: See the [GitHub Copilot CLI command reference](https://docs.github.com/en/copilot/reference/cli-command-reference) for a complete list of commands and shortcuts.

### Configuration References

Use the reference for your actual provider; tool catalogs and organization policies can change.

- [Copilot CLI: add MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)
- [VS Code: portable configuration, input variables, and authentication](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- [Atlassian Rovo: connection and authentication](https://developer.atlassian.com/cloud/rovo-mcp/guides/getting-started/)
- [Atlassian Rovo: supported tools and permission groups](https://developer.atlassian.com/cloud/rovo-mcp/guides/supported-tools/)
- [Community mcp-atlassian: configuration and read-only mode](https://mcp-atlassian.soomiles.com/docs/configuration)
- [Community mcp-atlassian: tool names](https://mcp-atlassian.soomiles.com/docs/tools-reference)

---

## ➡️ What's Next

You now have all the building blocks: modes, context, workflows, agents, skills, and MCP. Time to put them all together.

In **[Chapter 07: Putting It All Together](../07-putting-it-together/README.md)**, you'll learn:

- Combining agents, skills, and MCP in unified workflows
- Complete feature development from idea to merged PR
- Automation with hooks
- Best practices for team environments

---

**[← Back to Chapter 05](../05-skills/README.md)** | **[Continue to Chapter 07 →](../07-putting-it-together/README.md)**
