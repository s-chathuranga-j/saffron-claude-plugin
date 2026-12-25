# Saffron plugins for Claude Code and Codex

A Claude Code and Codex plugin marketplace with one plugin, `saffron`: the
Saffron language server, MCP server, agent skill and Saffron Planner (a
skill and two agents that plan tests from a ticket or a page). See
[plugins/saffron/README.md](plugins/saffron/README.md).

```
/plugin marketplace add s-chathuranga-j/saffron-claude-plugin
/plugin install saffron@saffron
```

The same repo is a Codex marketplace (MCP server and skills; Codex plugins
have no language server slot and carry no agents):

```
codex plugin marketplace add s-chathuranga-j/saffron-claude-plugin
codex plugin add saffron@saffron
```
