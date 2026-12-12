# Working on plugins

Each plugin in `.claude-plugin/marketplace.json` points to a
component of `liken-sh/liken`. Use a `git-subdir` source and set
`path` to the component's directory. The `everything` plugin depends
on all the component plugins. The [README](README.md) explains how
Claude Code and Codex install them.

When a component adds or removes its `skills/` directory, update the
catalog, the `everything` plugin, and the table in `README.md` in one
change. Run `claude plugin validate .` after every change to the
catalog.
