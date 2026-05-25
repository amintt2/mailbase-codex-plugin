# Mailbase Codex Plugin

This directory ships the [Codex plugin](https://developers.openai.com/codex/plugins/build)
that lets a Codex user install Mailbase's OAuth-scoped MCP server through
the Codex plugin marketplace instead of pasting a remote URL.

## Layout

```
codex-plugin/
├── .codex-plugin/
│   └── plugin.json     # Plugin manifest (name, version, interface)
├── .mcp.json           # Declares the remote Mailbase MCP server
├── marketplace.json    # Marketplace catalog — one entry: this plugin
└── README.md
```

## How a user installs Mailbase via this plugin

Once this directory is pushed to its own public Git repo
(`https://github.com/<owner>/mailbase-codex-plugin`):

```bash
# 1. Add the Mailbase marketplace once
codex plugin marketplace add <owner>/mailbase-codex-plugin

# 2. Restart Codex, then install Mailbase from the plugin directory
#    (or from the CLI):
codex plugin install mailbase@mailbase-plugins
```

On first use, the Mailbase MCP server returns `401` with a
`WWW-Authenticate` header — Codex auto-discovers the OAuth metadata at
`/.well-known/oauth-protected-resource`, opens the browser for workspace
approval, and the connection is bound to that workspace from then on.
No URL pasting, no header pasting.

## Updating the manifest

- `version` in `.codex-plugin/plugin.json` follows semver.
- Bump the version any time the plugin's behaviour changes (added tools,
  scope changes, etc.) so Codex picks the change up on `codex plugin
  update`.
- `marketplace.json` only needs to change when this directory moves to a
  different Git repo / branch — the `source.url` and `source.ref` are
  the things Codex resolves.

## Publishing

Two options:

1. **Standalone repo (recommended).** Push *only this directory* to a
   public GitHub repo as the repo root. The marketplace add command then
   points at `<owner>/mailbase-codex-plugin`.

2. **Subdirectory of the main app repo.** Push the whole monorepo and
   change `marketplace.json`'s `source` to `{"source": "git-subdir",
   "url": "https://github.com/<owner>/<repo>", "path": "./codex-plugin",
   "ref": "main"}`. The install command then points at the repo that
   contains `codex-plugin/`.

Set the env var `NEXT_PUBLIC_CODEX_PLUGIN_REPO` in the app to whatever
spec you publish under (e.g. `mailbase-app/mailbase-codex-plugin`); the
landing install card renders the right `codex plugin marketplace add`
command from that.
