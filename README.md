# cookiesncache Claude Plugins

Official plugin marketplace for Claude Code plugins by cookiesncache.

## Install

[Add the marketplace](https://code.claude.com/docs/en/discover-plugins#add-from-github) using `cookiesncache/claude-plugins`, then [install](https://code.claude.com/docs/en/discover-plugins#install-plugins) any plugin by name — e.g. `travel-planner@cookiesncache-marketplace`.

## Versioning

The marketplace catalog (`marketplace.json`) is versioned independently from individual plugins. The catalog version tracks changes to the catalog itself (plugins added, sources changed); each plugin tracks its own version in its own `plugin.json`.

How each plugin is sourced:

- **Travel planner** follows its repository's default branch, with no pinned commit. Claude Code offers an update only when the `version` in its `plugin.json` changes, so a release is just a version bump pushed to that repo, with no change here. Commits between releases don't reach existing installs.
- **Triforce** is pinned to a commit SHA. A release means updating that SHA here.

## Update

For update instructions, see the [official docs](https://code.claude.com/docs/en/discover-plugins#configure-auto-updates). Auto-update can be enabled via `/plugin` → **Marketplaces** → `cookiesncache-marketplace` → **Enable auto-update**.

Without auto-update, run `/plugin marketplace update cookiesncache-marketplace` to refresh the catalog, then update individual plugins from the **Installed** tab.

## Plugins

| Plugin | Description |
|---|---|
| [Travel planner](https://github.com/cookiesncache/travel-planner) | End-to-end trip planning with a multi-step workflow |
| [Triforce](https://github.com/cookiesncache/triforce) | Orchestrated build-and-audit workflow whose reviewer stops |
