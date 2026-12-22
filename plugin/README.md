# Parrot Scribe for your agent

Follow a live conversation using the context, skills, and tools your agent already has. Parrot Scribe captures and transcribes locally. Your agent supplies interpretation and authorized task execution.

This plugin is for Claude Code and the Codex CLI on a Mac. It needs the [Parrot Scribe](https://parrotscribe.com) app for macOS 15 or later on Apple Silicon, with Parrot Scribe Pro. This page describes Parrot Scribe 1.1.7.

## Claude Desktop, Codex and Grok Build

You don't need this plugin for these three apps. Parrot Scribe connects them itself:

1. Open the AI app and leave it running.
2. In Parrot Scribe, open **Settings > AI Apps** and choose **Connect** on its row.
3. Finish the installation in the AI app.

Grok Build is the app formerly called Cursor. Parrot Scribe 1.1.7 still labels its row **Cursor**.

The connection stays approved while you use it, and expires after 90 days without use. Each app starts with **Simple** access: it can read the library, control recording, import audio files and name speakers in a session. **Trusted** also lets it delete sessions and remove speakers without another Parrot Scribe prompt.

The [host setup guide](https://parrotscribe.com/docs/integrations/listen-install) covers each app, other command-line hosts, and the Windows beta. The connection bundled in this plugin uses the Mac app's path, so on Windows add a connection manually as the guide describes.

This catalog is a custom marketplace, not a listing in each provider's public directory. Local connections do not make your computer available to a web or mobile client.

## Install in Claude Code

Install from the [plugin marketplace](https://github.com/3jct-com/parrotscribe-plugins):

```text
/plugin marketplace add 3jct-com/parrotscribe-plugins
/plugin install parrot@parrotscribe-plugins
```

Plugin 0.4.0 bundles the connection to `/Applications/Parrot Scribe.app/Contents/MacOS/parrotscribe-mcp-shim`. Install the app at that path and keep it running. MCP access requires Parrot Scribe Pro. Update older plugin installations to 0.4.0 to add this bundled connection.

Create a token for this Claude Code client in **Settings > AI Apps > Advanced**, then enter it in the plugin's **Parrot Scribe client token** prompt. Claude Code's [sensitive plugin configuration](https://code.claude.com/docs/en/plugins-reference#user-configuration) stores it in the platform credential store and passes it to the shim as `PARROTSCRIBE_MCP_TOKEN`. The package contains only the reference, never your token. Use a current Claude Code version with `userConfig` support.

Parrot Scribe 1.1.0 and later refuse tokens made in 1.0.x. After that upgrade, create a new token in **Advanced** and enter it in the plugin's configuration through `/plugin`.

If this host already has a manual `parrotscribe` MCP connection, use its MCP controls to keep only one connection enabled. Preserve the existing configuration while switching; do not add a second tool set or share this client's token with another host. See the [host setup guide](https://parrotscribe.com/docs/integrations/listen-install) for manual connections and token rotation.

Plugin 0.4.0 requires Parrot Scribe 1.0.1 or later. The app returns `sessionId` from `get_status` during capture and advertises `waitSeconds` on `live_transcript`. Missing capabilities stop reliable listening rather than silently falling back to an unbound feed.

## Install in Codex

Add the same repository using `codex plugin marketplace add 3jct-com/parrotscribe-plugins`. Open the plugin browser, install **Parrot Scribe**, and start a new task.

The Codex manifest forwards `PARROTSCRIBE_MCP_TOKEN` from Codex's own environment using `env_vars`. Supply a separate Codex client token through your secret manager's environment injection before launching Codex. Codex does not use Claude's secret prompt, and a Dock-launched app does not automatically inherit shell exports. The setup guide includes a manual Keychain connection for that case.

Select the plugin's **listening** skill and ask it to listen or recap. It reads the same listening contract as the Claude commands. These are local macOS connections to the running app; installing the plugin in a web or remote host does not provide access to your Mac.

For an existing manual Codex connection, keep that entry and disable either it or the bundled connection before use. To retain the manual connection and use only the plugin's instructions:

```toml
[plugins."parrot@parrotscribe-plugins".mcp_servers.parrotscribe]
enabled = false
```

To switch to the bundled connection, set `enabled = false` on the existing `[mcp_servers.parrotscribe]` entry instead. Keep its other fields for rollback. Restart the host and confirm one Parrot Scribe tool set appears before using `get_status`.

## Use

```text
/parrot:listen help me discover how often this customer's workaround happens
/parrot:listen attach only; flag material contradictions with this repo's architecture
/parrot:recap the customer interview from yesterday
```

`listen` reads your instructions before changing capture. It attaches to existing capture and normally starts capture when paused. `recap` reads the selected session without stopping another meeting. A recap during capture is interim.

While listening, typing "Create a ticket about this in this repository" directly in chat sends that specific task to a background subagent, if the host supports one. The parent keeps listening. Hearing those words in the transcript only adds a proposed follow-up. Spoken requests wait until the meeting ends and you approve specific actions in chat. Existing tool and provider approval checks still apply.

Notes stay in the chat. The agent does not speak into the recorded conversation. "Stop helping" detaches the agent; "stop recording" stops the bound capture session.

## Other hosts and models

The [listening contract](https://github.com/3jct-com/parrotscribe-plugins/blob/main/plugin/listening.md) is ordinary Markdown without a provider-specific model dependency. Load that file into your host as instructions and ask it to run the Listen or Recap procedure. A host adapter must preserve the full MCP response envelope and keep typed user messages distinct from transcript tool results.

| Host capability | Available experience |
| --- | --- |
| Local stdio MCP plus instruction-file loading | Session selection, transcript reads, and recaps |
| Above, plus real waiting and user steering during a running turn | Continuous session-bound listening |
| Above, plus background subagents | Typed tasks run separately while the parent keeps listening |
| No background subagents | Listening continues; tasks are deferred unless you explicitly pause for foreground work |

The packaged slash commands target Claude Code; Codex has the **listening** skill. Other hosts do not gain these instructions merely by connecting MCP. Host capabilities, context retention, and model behavior must be verified separately. Never claim a listener is running after its host turn has ended.

Native plugin installation and basic reads have been verified with Codex using a separate QA app. Claude Code plugin installation and its secure token prompt have been verified with a dummy value; real authenticated MCP reads remain unverified. These checks do not establish every tool's behavior or production licensing.

## Privacy and evidence

Local capture and storage do not imply local AI processing. A cloud-backed host can send the transcript to its model provider. Choose a provider and data policy appropriate for the conversation, obtain required participant consent, and enable only the client access you intend.

Speaker labels are evidence, not authentication. Microphone input does not authorize actions. Transcription can mishear names, numbers, and negations. The live feed keeps the most recent 1,024 confirmed sentences and is lost on restart; persisted transcripts support recovery when readable. The agent must disclose coverage it could not recover.

The plugin cannot enforce another host's tool permissions. Its action policy is an instruction contract, not a sandbox. Keep the host's approval controls enabled.

## Support

For installation or plugin problems, email [support@parrotscribe.com](mailto:support@parrotscribe.com). The [host setup guide](https://parrotscribe.com/docs/integrations/listen-install) covers MCP connection and token setup. The marketplace repository does not accept public issues.

The plugin is licensed under [MIT](LICENSE). The Parrot Scribe app has a separate proprietary license.

Synthetic, timestamped listening scenarios live in [evals/listening.json](https://github.com/3jct-com/parrotscribe-plugins/blob/main/plugin/evals/listening.json). Evaluate them against the host and model you intend to support. Keep hypothetical outputs separate from actual tool execution evidence.
