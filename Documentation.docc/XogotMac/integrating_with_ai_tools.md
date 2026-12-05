# Integrating with AI tools

Connect an external AI coding agent that runs in its own terminal or editor to
Xogot for Mac.

## Overview

An external agent, such as Claude Code, Codex, or Cursor, can control a running
Xogot editor. The agent can inspect the active scene, capture screenshots, edit
nodes, run the project, and debug it. It does not have to guess from the project
files alone.

Xogot for Mac includes two parts for this integration:

- The **Xogot Game Design** skill teaches the agent Godot game design and how to
  control Xogot.
- The `xo` tool connects the agent to Xogot. The agent can use `xo` as a Model
  Context Protocol (MCP) server or as a command-line tool. We recommend MCP.

This page is for agents that you use in their own terminal or editor. To chat
with an agent such as Claude Code or Codex in the Xogot chat, see
<doc:External-Agents>. Xogot then connects the agent to the editor tools for
you, and you do not need the setup on this page.

To work with AI inside Xogot on Mac, iPad, or iPhone, use the built-in
<doc:Coding-Assistant>. To add MCP tools or skills to the built-in assistant,
see <doc:MCP-Servers> and <doc:Skills>. The skill and the MCP server on this page
are only for external agents.

## Connect an agent

1. Open your project in Xogot.
2. Open **Editor Settings**, then choose **AI > External agents**.
3. Go to **Skills for Terminal Agents** at the top of the page. Keep
   **Interface for new installs** set to **MCP**.
4. Find your agent and choose a scope:
   - **Project** sets up the agent for the current project only.
   - **Global** sets up the agent for all your projects.
5. Click **Install**. Xogot installs the skill. For most agents, it also adds the
   MCP server to the agent's configuration file.
6. If the row shows **MCP Setup...**, add the server yourself. See
   <doc:#Add-the-MCP-server-yourself>.
7. Start a new session in your agent. Some agents ask you to trust a project MCP
   server the first time that you open the project.

@Image(source: "external-agents-settings.png", alt: "External Agents settings with MCP selected. Claude Code and OpenAI Codex CLI are installed, GitHub Copilot shows an MCP Setup button, and the other agents show an Install button.") {
    A green check mark shows that the skill and the MCP server are ready.
}

To test the connection, keep the project open in Xogot and ask your agent:
"Which scene is open in Xogot?"

## Choose between MCP and CLI

| Interface | How the agent controls Xogot | Use it when |
| --- | --- | --- |
| **MCP** (recommended) | The agent calls Xogot tools directly and can do many steps in one call. | Your agent supports MCP. |
| **CLI** | The agent runs `xo` commands in its shell. Xogot does not change the agent's configuration file. | Your workflow uses only the shell, or you do not want to register an MCP server. |

**Interface for new installs** does not change the agents that you already set
up. The label next to each installed agent shows the interface that it uses.

### Change an agent from CLI to MCP

If you installed the skill with an earlier version of Xogot, the agent uses CLI.
An update of the skill does not change the interface. To use MCP, open the
**...** menu for the agent and choose **Switch to MCP (Recommended)**.

To go back, choose **Switch to CLI** from the same menu. Xogot also removes the
server entry that it added.

## Add the MCP server yourself

Xogot does not edit the configuration files of GitHub Copilot, Cline, and Hermes
Agent. For these agents, install the skill, then click **MCP Setup...**. Copy the
entry and add it to the file that Xogot shows.

To connect an agent that is not in the list, click **MCP Setup...** below
**Other MCP clients**. You can use any client that can start a local MCP server.

@Image(source: "external-agents-mcp-setup.png", alt: "MCP Setup for Claude Code, with a Terminal command and a JSON entry for .mcp.json. Each has a Copy button.") {
    Choose a client to see its command or its configuration entry.
}

Many clients use this format:

```json
{
  "mcpServers": {
    "xogot": {
      "command": "/Applications/Xogot.app/Contents/MacOS/xo",
      "args": ["mcp"]
    }
  }
}
```

Some clients use a different format. **MCP Setup** shows the correct entry for
each client in the list.

### MCP configuration files

| Agent | Project scope | Global scope | Who adds the server |
| --- | --- | --- | --- |
| Claude Code | `.mcp.json` | `~/.claude.json` | Xogot |
| OpenAI Codex CLI | `.codex/config.toml` | `~/.codex/config.toml` | Xogot |
| Gemini CLI | `.gemini/settings.json` | `~/.gemini/settings.json` | Xogot |
| GitHub Copilot | `.vscode/mcp.json` (VS Code) | `~/.copilot/mcp-config.json` (Copilot CLI) | You |
| Pi | `.pi/mcp.json` | `~/.pi/agent/mcp.json` | Xogot |
| Cursor | `.cursor/mcp.json` | Not supported | Xogot |
| Qwen Code | `.qwen/settings.json` | `~/.qwen/settings.json` | Xogot |
| Cline | Uses the global file | `cline_mcp_settings.json` in your editor's global storage folder | You |
| OpenCode | `opencode.json` | `~/.config/opencode/opencode.json` | Xogot |
| Hermes Agent | Uses the global file | `~/.hermes/config.yaml` | You |

Pi must have MCP support. If your version does not include it, run
`pi install npm:pi-mcp-adapter`.

> Note: A project configuration file contains the full path to `xo` on your Mac.
> Before you commit the file to a shared repository, make sure that your team has
> Xogot in the same location. If not, use **Global** scope.

## Tools in the MCP server

The server gives the agent three tools. The agent uses them to find and call the
other Xogot tools, so the full list of tools does not fill its context.

| Tool | Purpose |
| --- | --- |
| `xo_search` | Finds Xogot tools and shows how to call them. |
| `xo_inspect` | Runs a script that can only read. The agent uses it to examine scenes and capture screenshots. |
| `xo_execute` | Runs a script that can make changes. The agent uses it to edit and save scenes, and to run and test the project. |

You can start your agent before Xogot. The agent can search for tools immediately,
but a project must be open in Xogot before the agent can inspect or change it.

### Limit what the agent can do

Add options after `mcp` in the server entry:

| Option | Effect |
| --- | --- |
| `--read-only` | Removes `xo_execute`. The agent can inspect the project but cannot change it through the server. |
| `--no-eval` | Blocks the tools that run GDScript code from the agent. |
| `--allow-quit` | Lets the agent quit Xogot. This is off by default. |
| `--app <name>` | Sets the Xogot instance that the server uses by default. |
| `--timeout <milliseconds>` | Sets the default time limit for `xo_execute`, from 1000 to 600000. |

For example, these arguments let the agent inspect a project only:

```json
"args": ["mcp", "--read-only"]
```

Xogot does not change or remove a server entry that you customize. If you move
Xogot, update the path in that entry yourself.

## Update or remove the integration

The status of each agent tells you what to do:

| Status | Action |
| --- | --- |
| A new skill version is available | Click **Update**. |
| You changed the skill after you installed it | Click **Replace...** to install the version that Xogot includes. Xogot shows the two versions and asks before it replaces your files. |
| The skill or the server uses `xo` from another location | Click **Update**. If you customized the server entry, click **MCP Setup...** and correct the path yourself. |
| The server is not in the configuration file | Click **Register MCP**. |
| Xogot cannot read the configuration file | Correct the syntax of the file, or click **MCP Setup...** and add the server yourself. |

To remove the integration, open the **...** menu for the agent and choose
**Remove**. If the agent uses MCP, Xogot also removes the server entry that it
added. Remove customized entries, and entries in files that Xogot does not edit,
yourself.

Earlier versions of Xogot installed the skill as a single file in a folder
named `xogot`. When you update that installation, Xogot asks first. Then it
removes the `xogot` folder and installs the skill in the `xogot-game-design`
folder.

### Skill file locations

The skill is a folder named `xogot-game-design`. The folder has a `SKILL.md`
file and other files, such as references, that the agent reads when necessary.
The location depends on the AI agent and the selected scope:

| Agent | Project scope | Global scope |
| --- | --- | --- |
| Claude Code | `.claude/skills/xogot-game-design/` | `~/.claude/skills/xogot-game-design/` |
| OpenAI Codex CLI | `.agents/skills/xogot-game-design/` | `~/.agents/skills/xogot-game-design/` |
| Gemini CLI | `.gemini/skills/xogot-game-design/` | `~/.gemini/skills/xogot-game-design/` |
| GitHub Copilot | `.github/skills/xogot-game-design/` | `~/.copilot/skills/xogot-game-design/` |
| Pi | `.pi/skills/xogot-game-design/` | `~/.pi/agent/skills/xogot-game-design/` |
| Cursor | `.cursor/skills/xogot-game-design/` | Not supported |
| Qwen Code | `.qwen/skills/xogot-game-design/` | `~/.qwen/skills/xogot-game-design/` |
| Cline | `.cline/skills/xogot-game-design/` | `~/.cline/skills/xogot-game-design/` |
| OpenCode | `.opencode/skills/xogot-game-design/` | `~/.config/opencode/skills/xogot-game-design/` |
| Hermes Agent | `.hermes/skills/xogot-game-design/` | `~/.hermes/skills/xogot-game-design/` |

Project scope requires an open project. Cursor supports only project-scoped
skills because it does not have a user-global skills folder.

## Use the `xo` command line

Agents that use the CLI interface run `xo` commands in their shell. You can also
use these commands in Terminal and in your own scripts.

The examples on this page use `xo` without a path to make them shorter. The full
path is in the Xogot app bundle:

```bash
/Applications/Xogot.app/Contents/MacOS/xo --help
```

Use `xo --help` and `xo <command> --help` to see the available commands.

`xo --help` also lists `xo mcp-proxy`. Xogot uses this command to connect the
agents in the Xogot chat to the editor tools. It works only when Xogot starts
it. To connect an agent yourself, use `xo mcp`.

### Inspect and change a project

Use these commands to get the state of the editor:

```bash
xo list
xo editor state
xo editor selection get
xo scene current
xo scene tree
xo editor screenshot ./xogot-shot.png
```

Use these commands to change and run the project:

```bash
xo node create /Main/Camera3D --type Camera3D
xo node property set /Main/Camera3D position '"Vector3(0, 1, 5)"'
xo scene save
xo project run
xo project stop
```

`xo` supports JSON, table, and Markdown output. JSON is the default and is the
best format for tools that need to parse results:

```bash
xo --pretty editor state
xo --output markdown scene tree
```

If more than one Xogot instance is running, list them and pass the target name
with `--app`:

```bash
xo list
xo --app "My Project" editor state
```

### Run scripts and find tools

The tools in the MCP server are also available from the shell. Use `xo api` to
find a tool and `xo js` to run a script:

```bash
xo api search camera
xo api describe xo_camera_create
xo js --read-only 'text(await tools.xo_editor_state())'
```

### Launch Xogot from `xo`

`xo` can also launch or activate Xogot instances. This is useful for AI tools
that need to open a project before inspecting it:

```bash
xo launch --editor /path/to/project
xo launch --path /path/to/project
xo launch --new-project=/path/to/new/project --renderer mobile
xo launch --download-git
xo activate "My Project"
```

For the app-level command-line options that Xogot itself accepts, see
<doc:mac_command_line>.

## Troubleshooting

### The agent does not show the Xogot tools

1. In **AI > External agents**, make sure that the agent has a green check mark
   and an **MCP** label. Check the scope that you use.
2. Start a new session in the agent.
3. If the agent asks you to trust the `xogot` server, approve it.

### The agent cannot reach Xogot

Make sure that your project is open in Xogot. Then run `xo doctor`:

```bash
xo doctor
```

`xo` needs access to Xogot's broker and instance XPC endpoints. If a tool runs
inside a sandbox, the sandbox may block that communication. In that case, run
the command from an unsandboxed terminal, or allow Mach lookup for the Xogot
broker and instance services in the tool's sandbox configuration.

### You moved or renamed Xogot

Installed skills and server entries use the full path to `xo`. If you move or
rename Xogot, they cannot find it. Open **AI > External agents** again and click
**Update** for each agent.

### You cannot install the skill

If macOS runs Xogot from a temporary location, you cannot install skills or
register the server. This can occur when you open Xogot from a downloaded disk
image or from the Downloads folder. Move Xogot to the Applications folder, then
open it again.
