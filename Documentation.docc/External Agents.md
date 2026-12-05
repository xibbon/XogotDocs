# External Agents

Chat with Claude Code, Codex, Gemini CLI, and other coding agents in the
Xogot chat on Mac.

## Overview

Xogot for Mac can run an external coding agent in the same chat as the
built-in <doc:Coding-Assistant>. Xogot starts the agent on your Mac and
speaks to it through the [Agent Client Protocol](https://agentclientprotocol.com)
(ACP). The agent uses its own account, its own models, and its own tools.
Xogot also gives the agent the Xogot editor tools. The agent can then examine
the open scene, edit nodes, and run your project.

Use an external agent when you already pay for a coding agent, or when you
prefer the model and the tools of that agent. Use the built-in assistant when
you want Xogot to call an AI provider directly.

| | Built-in AI | External agent in Xogot chat | External agent in a terminal |
| --- | --- | --- | --- |
| Where you chat | Xogot | Xogot | The terminal or editor of the agent |
| Who runs the model | The provider that you connect in Xogot | The agent, with its own account | The agent, with its own account |
| Platforms | Mac, iPad, iPhone | Mac (direct download) | Mac |
| Setup | <doc:Coding-Assistant> | This page | <doc:integrating_with_ai_tools> |

> Note: External agents in the Xogot chat are available only in Xogot for Mac.
> They are not available on iPad, iPhone, or Apple Vision Pro. Like the
> built-in assistant, you must have Xogot Pro to send messages. You can add and
> test agents before you activate Xogot Pro.

## Add an agent

1. Open **Editor Settings**, then select **AI**.
2. Select **External agents** at the top of the page.
3. Go to **Agents in Xogot Chat** at the bottom of the page, then select
   **Browse Agents…** or **Add Agent…**.

You can also select **File > New > New Conversation With > Manage Agents…**
to go to this page.

@Image(source: "acp-external-agents-settings.png", alt: "The Agents in Xogot Chat list with four agents: Claude Agent, Codex, Antigravity, and Pi (ACP). Each row shows the command, an on/off switch, and a More menu. Add Agent and Browse Agents buttons are below the list.") {
    Each agent row shows the command that Xogot runs.
}

The **Skills for Terminal Agents** section and the **Other MCP clients**
section are above the list. They are for agents that you use outside Xogot.
See <doc:integrating_with_ai_tools>.

### Add an agent from the registry

**Browse Agents…** shows the agents in the public
[ACP registry](https://github.com/agentclientprotocol/registry). For each
agent, Xogot shows if you can use it now:

| Status | Meaning |
| --- | --- |
| A path | The agent program is installed on your Mac. Select **Add**. |
| **Runnable via npx** or **Runnable via uvx** | A package runner downloads the agent when it starts. Select **Add**. |
| **Requires npx** or **Requires uvx** | Install Node.js (for `npx`) or uv (for `uvx`) first. |
| **Not installed** | Install the agent yourself. Select **Copy** to copy the installation command or link. |
| **Added** | The agent is already in your list. |

Xogot does not install agents or runtimes. Type in the filter field to find an
agent. Select **Refresh** to load the registry again.

@Image(source: "acp-browse-agents.png", alt: "The Browse Agents sheet filtered with the word code. Auggie CLI and Codebuddy Code show Runnable via npx and an Add button. Autohand Code shows Not installed and a Copy button. Codex shows Added.") {
    The registry shows which agents you can add now.
}

### Confirm downloaded agents

An agent that starts with `npx` or `uvx` downloads code from npm or PyPI and
runs it on your Mac. Before Xogot runs such an agent the first time, it shows
the package, its source, and the full command. Select **Download and Run** only
if you trust the package. The Return key and the Escape key both cancel this
dialog, so that you cannot start the agent by accident.

@Image(source: "acp-download-and-run.png", alt: "A dialog titled Download and run Auggie CLI, with the package, the source npm, the command, and Cancel and Download and Run buttons.") {
    Xogot asks before it runs a package from npm or PyPI.
}

Xogot asks again if you change the command or the arguments of the agent.

### Add an agent yourself

Use **Add Agent…** for an agent that is not in the registry, or to use your
own command:

| Field | Value |
| --- | --- |
| **Name** | The name that Xogot shows in menus and in the chat. |
| **Command** | The program to run, for example `npx`, `claude-agent-acp`, or a full path. Xogot finds programs in the `PATH` of your login shell. |
| **Arguments (one per line)** | Put each argument on its own line. |
| **Expose Xogot Editor Tools** | Gives the agent the Xogot editor tools. Keep this on unless you want the agent to use only the project files. |
| **Advanced > Environment** | Environment variables for the agent. Select **Secret** to keep a value in the Keychain. |

@Image(source: "acp-add-agent.png", alt: "The Add Agent sheet. The name is Gemini CLI, the command is gemini, and the argument is --experimental-acp. Expose Xogot Editor Tools is on.") {
    Put each argument on its own line.
}

Xogot does not change what you type in **Arguments**. For example, `--` stays
as two hyphens.

The agent gets the `PATH` of your login shell. It does not get other variables
from your shell profile, such as API keys. Add the variables that the agent
needs in **Advanced**.

The agent must support ACP. Some agents support it directly. Other agents need
an adapter. Look at the documentation of the agent for its ACP command. These
are some examples:

| Agent | Command | Arguments |
| --- | --- | --- |
| Claude Code | `npx` | `-y`, `@agentclientprotocol/claude-agent-acp` |
| Codex | `npx` | `-y`, `@agentclientprotocol/codex-acp` |
| Gemini CLI | `gemini` | `--experimental-acp` |

### Test the connection

Open the **…** menu of an agent and select **Test Connection**. Xogot starts
the agent, does the ACP handshake, and makes a test session. The summary shows
the agent version, its features, and the controls that it supplies, such as a
model or a mode.

@Image(source: "acp-test-connection.png", alt: "The Test Antigravity sheet. Three connection steps have green check marks: Start agent process, ACP handshake, and Create test session. The summary says that the Antigravity ACP Server is ready.") {
    A green check mark shows that each step is correct.
}

If a step fails, read its message. Expand **Protocol Trace** to see the
messages between Xogot and the agent. Xogot removes secret values from the
trace. Select **Copy Trace** to include the trace in a bug report.

### Edit, turn off, or remove an agent

Use the switch of an agent to turn it on or off. Xogot shows only the agents
that are on in its menus. Open the **…** menu and select **Edit…** to change
an agent, or **Delete** to remove it.

Xogot keeps your agent list for all your projects. Secret environment values
are in the Keychain. The other settings are in the Xogot application support
folder.

## Start a conversation

Select **File > New > New Conversation With**, then select an agent. You can
also select **Built-in AI** in this menu.

@Image(source: "acp-new-conversation-with.png", alt: "The File menu with New, then New Conversation With open. The submenu lists Built-in AI, Claude Agent, Codex, Antigravity with a check mark, and Pi (ACP), then Manage Agents.") {
    The check mark shows the agent that you used last.
}

In the Coding Assistant sidebar, the new conversation button has the same
menu. Xogot remembers the agent that you use. **New Conversation** and the
new conversation button then start a conversation with that agent. If you did
not connect a provider for Built-in AI, Xogot uses your first external agent.

A new conversation shows the name of the agent at the top. Xogot does not
start the agent until you send the first message.

@Image(source: "acp-conversation-empty.png", alt: "A new conversation with Claude Agent. The bar at the top shows Claude Agent and Not connected. The center shows How can Claude Agent help, with three suggestions. The message field says Message Claude Agent, it starts when you send.") {
    The agent starts when you send the first message.
}

The status at the top of the conversation shows the state of the agent:

| Status | Meaning |
| --- | --- |
| **Not connected** | The agent starts when you send a message. |
| **Starting…** | Xogot is starting the agent. The first start can take some time if the agent downloads a package. |
| **Ready** | The agent is ready. |
| **Sign-in necessary** | Sign in to the agent. See <doc:#Sign-in-to-an-agent>. |
| **Not running** | The agent did not start. Select **Retry**, or **Open Settings** to correct the command. |
| **Stopped** | The agent stopped unexpectedly. Select **Reconnect**. |
| **Not available** | You turned off or removed the agent. Turn it on in settings to continue the conversation. |

## Work with an agent

Write your request and send it, as with the built-in assistant. The
conversation shows the text of the agent, the tools that it uses, and the
results.

@Image(source: "acp-conversation.png", alt: "A conversation with Claude Agent. The request asks which scene is open and its top-level nodes. The agent worked for 11 seconds with 8 actions, then shows a table of the nodes of res://scenes/main.tscn. The message field shows controls for Opus 5.5, Medium, Off, Off, and Auto, and Xogot Editor Tools: Ask.") {
    The agent uses the Xogot editor tools to examine the open scene.
}

### Agent controls

The controls below the message field come from the agent. They can include
the model, the reasoning effort, and the mode of the agent. Each agent supplies
different controls, with its own names. Open a control to see its name and
its choices.
When you change the model, Xogot uses that model for new conversations with
the same agent.

### Send more messages while the agent works

You can send a message while the agent works. Xogot keeps the message above the
message field and sends it when the agent completes its turn. If you send more
than one message, Xogot sends them together.

- Select **Remove** to discard the waiting message.
- Select **Stop and Send** to stop the agent and send the message immediately.
- Select the text of the waiting message to edit it again in the message field.

Select the stop button to stop the agent. A waiting message goes back to the
message field.

### Plans

Some agents send a plan of their work. Xogot shows the plan above the message
field, with the step in progress, for example **Plan · 2 of 5**. Select the plan
to see all its steps.

### Add context to a request

Add context as you do with the built-in assistant. Use the attachment button,
**Add to Assistant**, or type `@` in the message field to add a file,
`@selection`, `@problems`, or other editor context. See
<doc:Coding-Assistant>.

If the agent does not accept images, Xogot tells you. Remove the image to send
the message.

### Restore files

Before each message, Xogot saves a checkpoint of your project files when the
project uses Git. To undo the changes of the agent, right-click your message and
select **Restore Files to Before This Message**. With the next message, Xogot
tells the agent that the files changed, so that the agent reads them again.

## Control what the agent can do

Two different settings control an external agent:

- **The agent's own permissions** control its file edits and its shell commands.
  Set them with the controls of the agent, for example its mode.
- **Xogot Editor Tools** controls what the agent can do with the Xogot editor
  tools, such as scene edits, Play, and Export.

### Agent permission requests

When the agent asks for permission, the conversation shows a card such as
"Claude Agent asks permission for …". The buttons on the card come from the
agent, for example **Allow once**, **Always allow**, and **Reject**. The card then
shows your selection.

### Xogot Editor Tools

Select **Xogot Editor Tools** below the message field to set the approval level
for the Xogot editor tools in this conversation:

@Image(source: "acp-editor-tools-menu.png", alt: "The Xogot Editor Tools menu with Ask selected, then Accept Edits, Read only, and Allow all, each with a description. Two lines at the bottom say that the setting applies only to Xogot editor tools and does not limit Claude Agent's own file edits or shell commands.") {
    The setting applies only to the Xogot editor tools.
}


| Setting | What the agent can do with the Xogot editor tools |
| --- | --- |
| **Ask** | Changes that Undo can reverse. Xogot asks before protected operations. |
| **Accept Edits** | Also limited project edits. Xogot asks before the agent deletes or replaces files. |
| **Read only** | Examine the project. The agent cannot change it. |
| **Allow all** | All editor tools without approval, protected operations too. Xogot asks you to confirm this setting. |

When the agent tries a protected operation, Xogot shows a **Xogot asks** card
with the **Protected** label. Read the operation and its arguments, then select
**Allow once**, **Always allow**, or **Deny**. If you deny, Xogot does not do the
operation and tells the agent.

@Image(source: "acp-protected-approval.png", alt: "A request to delete res://crashlog.txt. After some completed actions, a card titled Xogot asks for Claude Agent, with a Protected label, shows xo_resource_delete with the path res://crashlog.txt and the buttons Allow once, Always allow xo_resource_delete, and Deny.") {
    Xogot asks before the agent deletes a file with the editor tools.
}

> Important: The Xogot Editor Tools setting does not limit the agent's own
> tools. An agent can change files and run commands with its own tools. Set
> the permissions of the agent with its own controls.

## Sign in to an agent

Most agents use the account that you use with them in Terminal. If the agent is
not signed in, the conversation shows a sign-in card:

1. Select **Open in Terminal** to run the sign-in command of the agent. You can
   also select **Copy Command** and run the command yourself. The first time,
   macOS asks if Xogot can control Terminal.
2. Complete the sign-in in Terminal.
3. Select **I've Signed In**. Xogot sends your message.

## How Xogot runs agents

- Xogot starts an agent when you send the first message, and runs the agent in
  the folder of your project.
- Conversations with the same agent can share one agent program.
- Xogot connects the agent to the editor tools through `xo mcp-proxy`, a
  private connection that only Xogot and that agent can use. Xogot does not
  open network ports for the agent.
- If an agent stops unexpectedly, all its conversations show **Stopped**.
  Select **Reconnect**. The agent continues with the context of the
  conversation when it supports this.
- When you quit Xogot, Xogot stops all agents.

## Troubleshooting

- **The agent does not start.** Select **Test Connection** in settings and read
  the failed step. Make sure that the command works in Terminal. If the program
  is not found, use its full path, or make sure that your login shell adds its
  folder to `PATH`.
- **The agent asks for an API key or cannot sign in.** Add the environment
  variables that it needs in **Edit… > Advanced**. Mark keys as **Secret**.
- **The agent does not use the Xogot editor tools.** Make sure that **Expose
  Xogot Editor Tools** is on for the agent. Some agents do not support MCP
  servers; they can use only their own tools.
- **The agent cannot change the scene.** Check **Xogot Editor Tools** below the
  message field. **Read only** blocks changes.
- **The agent is not in the New Conversation With menu.** Turn on the agent in
  **AI > External agents**.
- **Settings say that external agents are available in direct macOS builds.**
  Your copy of Xogot cannot start local programs. External agents are not
  available in it.
