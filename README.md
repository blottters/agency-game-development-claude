# Agency Game Development for Claude

Claude-compatible plugin repo derived from the local Codex `agency-game-development` pack and originally sourced from [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents).

## What This Repo Contains

- Claude plugin manifest in `.claude-plugin/plugin.json`
- Full `skills/` inventory from the Codex game-development pack
- Supporting `assets/` and `references/` copied from the local source

This repo is intended to preserve the engine-specific and game-design specialist roster that existed in Codex while making it portable as a Claude plugin repository.

## Scope

- Full-fidelity skill port
- 20 specialist skill folders
- Coverage across Unity, Unreal, Godot, Roblox, Blender, level design, narrative, audio, technical art, and systems design
- Includes a Claude plugin subagent router in `agents/agency-game-development-router.md`

## Install for Claude Code

Use the repo directly in development:

```bash
claude --plugin-dir ./agency-game-development-claude
```

Then reload plugins if Claude is already open:

```bash
/reload-plugins
```

Skills will be namespaced under:

```text
/agency-game-development:<skill-name>
```

Example:

```text
/agency-game-development:game-designer
```

Plugin subagent:

```text
@agency-game-development:agency-game-development-router
```

## Notes

- This repo keeps the original skill content and supporting files as closely as possible.
- Codex-specific metadata was not carried forward into the active Claude manifest unless it mapped cleanly to Claude's public plugin structure.
- Extra source files such as per-skill `agents/openai.yaml` are retained for provenance/reference, but the core Claude behavior is driven by the `skills/` tree.
- A Claude-native router agent was added in the plugin root `agents/` directory so the plugin can expose an explicit specialist router through Claude's subagent system.

## Source

- Original local source: `C:\Users\gavin\.codex\plugins\cache\local-plugins\agency-game-development\local`
- Upstream repository named in the original manifest: [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

## License

MIT, consistent with the original local plugin manifest.
