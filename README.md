# Aember for Claude Code

[Aember](https://aember.app) is a native Mac code editor that records every change to your project, saved or not, and who made it: you, Claude Code, or another agent. When Claude gets one change wrong, you take out just that change, in every file it touched, and keep everything after it.

This plugin connects Claude Code to Aember:

- **Opens the project in Aember.** When a session starts in a git repository or an Aember project, the plugin opens it in Aember, launching Aember in the background if it isn't running. Aember stays behind your terminal.
- **Shows Claude what you see.** Aember saves your files about a second after you stop typing. Before Claude reads or edits a file, or runs a shell command, the plugin has Aember save anything still unsaved, so Claude's own Read, Edit, Write and Bash see your latest text. A file Aember can't save (it is read-only, or a merge left conflicts in it) refuses the call, and Claude is told why.
- **Records Claude's edits.** When Claude edits with its Edit and Write tools, Aember records the change in History as Claude Code's, in the conversation that made it, so you can undo it like any other. No instructions in CLAUDE.md are needed.

Claude uses its own tools. Aember adds no tools and no MCP server to Claude Code.

## You need

- A Mac with macOS 15 or later, on Apple silicon.
- [Aember](https://aember.app/download) 1.0.6 or later. It's free to use as an editor. The server the plugin talks to, which records Claude's changes, needs a license ($15, once) or the free two-week trial.

### On a remote host

Claude Code can also run on another machine, a Linux computer or another Mac, whose project you have open in Aember as a remote project (Aember 1.0.7 or later). Install the plugin there the same way. While Aember is connected to that machine, the plugin reaches Aember through Aember's ssh connection, and works as it does on your Mac. It needs `curl` on that machine, and it can't start Aember from there: open a project on that machine in Aember first.

## Install

Add this repository as a plugin marketplace, then install the plugin from it:

```bash
claude plugin marketplace add bitarts-ltd/aember-claude-plugin
```

```bash
claude plugin install aember@bitarts
```

Claude Code asks for the plugin's options when you enable it. The defaults work for most people.

| Option | Default | What it does |
|---|---|---|
| Open projects in Aember | on | Opens a session's git repository or Aember project in Aember. Off: only projects already open in Aember are used. |
| Aember app | empty | The Aember.app to launch. Empty uses /Applications/Aember.app. |

Aember's per-project Claude Code hooks (Settings > Agents > Install Hooks) aren't needed with the plugin: remove them with Remove Hooks, or Claude's edits are reported twice. If you added Aember as an MCP server by hand with an earlier version (`claude mcp add … aember`), remove it with `claude mcp remove aember`; Aember no longer has one.

### Upgrading from 1.x

Version 2.0.0 drops Aember's MCP tools, the Route file tools through Aember option and the Aember MCP server option. Aember 1.0.6 saves your files as you work, so Claude's own tools see what you see, and the tools gained nothing in measurement over Claude's own.

## Try it

Start Claude Code in a git repository on your Mac, with the project open in Aember, then:

1. Type a change in Aember and, within a second, ask Claude **"What did I just change in this file?"** Claude's Read sees your change, because Aember saved it before the read.
2. Ask **"Rename `parseConfig` to `loadConfig` everywhere."** In Aember, open History > Timeline: Claude's edits are recorded as Claude Code's, in this conversation.
3. In Aember, right-click a moment before the rename in the timeline and choose the item that undoes Claude Code's changes since it. Claude's edits come back out, and your own edits made since stay.

## What the plugin runs

- **`hooks/hooks.json`** runs `scripts/aember-hook` (bash) at session start, before Read, Edit, Write, MultiEdit and Bash, and after Edit, Write and MultiEdit. The script finds Aember's server from the file Aember writes while it runs (`~/Library/Application Support/Aember/agent-server.json`: its port, process id and token; on a remote host, `~/.aember-server/agent-server.json`: the port Aember's ssh connection forwards there and that host's own token), and posts the hook's input to it with `curl`, on 127.0.0.1 only. That input is what Claude Code gives hooks: the session id, the folder, the tool's name and arguments (for an edit, the file's path and the text written; for Bash, the command). The post carries Aember's token, read from that file, and the Claude Code process's id. At session start, when Aember isn't running and the folder is a project, the script launches Aember in the background (`open -g`) and waits up to 20 seconds for its server. When Aember can't be reached, the script does nothing.

The script is short and readable in this repository. It installs nothing and fetches nothing.

## Privacy

The plugin talks only to Aember, on your Mac (127.0.0.1). On a remote host it talks to 127.0.0.1 there, which Aember's own ssh connection carries back to your Mac. It sends nothing anywhere else, and Aember keeps what it receives in the project's History on your Mac. See Aember's [privacy policy](https://aember.app/privacy/).

## Support

Report problems at [github.com/bitarts-ltd/aember-claude-plugin/issues](https://github.com/bitarts-ltd/aember-claude-plugin/issues). Aember's help is at [aember.app/help](https://aember.app/help/).

## License

MIT. See [LICENSE](LICENSE).
