# Koi plugin for Claude Code

`/koi <PR>` opens a GitHub pull request in the Koi review UI in your browser.
It runs the Koi app binary in headless serve mode (`--serve`) and opens
`http://127.0.0.1:<port>/`. Notes, viewed state and guides are shared with the
Koi app. macOS only. Design: `docs/engineering/Koi_Plugin_Spike.md`.

## Install

```
/plugin marketplace add n-filatov/reviewcalm-releases
/plugin install koi@koi
```

You do not need to install the Koi app. On the first `/koi`, the plugin uses
`/Applications/Koi.app` when it is installed and is the plugin's version or
newer. Otherwise it downloads the Koi release of its own version (about 20 MB)
to `~/.koi/app/<version>/Koi.app`, checks its Developer ID signature, and keeps
it for later runs.

Each release (`npm run release:create`) sets the plugin version to the app
version, and the Release workflow publishes the plugin to the public
`n-filatov/reviewcalm-releases` repository, which is the marketplace.

## Updates

Claude Code does not update plugins of third-party marketplaces by default.
Turn on auto-update for the `koi` marketplace in `/plugin` → Marketplaces, or
update by hand and restart Claude Code:

```sh
claude plugin marketplace update koi && claude plugin update koi@koi
```

When a newer Koi release exists, Koi pages show a notice. Its **Update plugin**
button asks the Koi server to run this command; restart Claude Code after it.
The next `/koi` after an update restarts a running Koi server that is older
than the plugin, so the new version starts without `/koi stop`.

## Try it locally

1. Build Koi Dev with serve mode (see "Dev builds" in the repository
   `CLAUDE.md`). The plugin finds the binary in this order: `$KOI_BIN`, the
   local build `packages/tauri/src-tauri/target/release/bundle/macos/Koi Dev.app`,
   `/Applications/Koi Dev.app`, `/Applications/Koi.app`, `~/Applications/Koi.app`,
   then the downloaded release in `~/.koi/app/`. The local build is
   found only when the plugin runs from this repository; elsewhere set
   `KOI_BIN`:

   ```sh
   export KOI_BIN="$PWD/packages/tauri/src-tauri/target/release/bundle/macos/Koi Dev.app/Contents/MacOS/reviewcalm"
   ```

2. Load the plugin, from the repository root. Either for one session:

   ```sh
   claude --plugin-dir packages/claude-plugin
   ```

   or install it from the local marketplace:

   ```
   /plugin marketplace add /path/to/reviewcalm
   /plugin install koi@koi
   ```

3. Run it:

   ```
   /koi https://github.com/<owner>/<repo>/pull/<n>
   /koi 123            # a PR of the current repository
   /koi                # the PR of the current branch, else Koi Home
   /koi status
   /koi stop
   ```

## The `koi` CLI

`bin/koi` works without Claude Code too:

```sh
packages/claude-plugin/bin/koi open [--no-open] [--agent claude|codex] [<pr-url>]
packages/claude-plugin/bin/koi status
packages/claude-plugin/bin/koi stop
packages/claude-plugin/bin/koi mcp --agent claude
```

The server state is in `~/.koi/server.json` (`KOI_STATE_FILE`), the server log in
`~/.koi/server.log` (`KOI_LOG_FILE`).

## Work with Koi from an agent

Claude Code starts Koi's MCP server when the plugin is loaded. After opening a PR, ask the agent to read your Koi notes, leave findings on changed lines, or update an existing note. Local changes show up in Diff and Guides with an author badge. Review and edit drafts in Koi, then use **Finish review** to post them. You can also ask the agent to publish a specific GitHub review through `koi_submit_review`, subject to your MCP client permissions.

| Tool (Claude Code name `mcp__plugin_koi_koi__<tool>`) | What it does |
|---|---|
| `koi_context` | PRs open in Koi pages and the focus (PR, tab, file, selected lines, guide section) |
| `koi_list_notes` | Notes of a PR with lines, side, diff snippet, author and posted state |
| `koi_add_note` | Adds a note on changed lines (checked against the PR diff); it shows live in Koi |
| `koi_update_note`, `koi_delete_note` | Changes or removes a note |
| `koi_submit_review` | Posts a GitHub review (Comment, Approve, Request changes), optionally with notes. Only on explicit request |

For Codex, register the same bridge once from the repository root and start a fresh Codex session:

```sh
codex mcp add koi -- "$PWD/packages/claude-plugin/bin/koi" mcp --agent codex
packages/claude-plugin/bin/koi open --agent codex 'https://github.com/<owner>/<repo>/pull/<n>'
```

Review-tab runs in either provider can read notes and add local draft findings for the PR that started the run. Publishing to GitHub is available in the interactive agent session and in **Finish review**.
