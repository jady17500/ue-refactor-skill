# ue-refactor-skill

Holds `ue-refactor`, a Claude Code plugin that sets up a refactor workflow in any Unreal Engine project. The main session plans and dispatches; three subagents audit, edit and document.

## Install

Run in a terminal. The repository is private, so this needs git access to it:

```bash
claude plugin marketplace add jady17500/ue-refactor-skill
```

```bash
claude plugin install ue-refactor@ue-refactor-skill
```

From a local clone, give the path to the clone instead: `claude plugin marketplace add <path-to>/ue-refactor-skill`.

To try it without installing: `claude --plugin-dir <path-to>/ue-refactor-skill/plugins/ue-refactor`.

## Use

Start a session in the root of an Unreal project (the folder with the `.uproject`) and run:

```
/ue-refactor:setup
```

The skill:

1. scans for version control (Git, Perforce, Plastic SCM, Subversion, Mercurial, or none)
2. reads what the project already says (engine version, modules, plugins, config)
3. asks about the refactor: goal, limits, architecture, version control, verification
4. shows the text it will write and waits for an OK
5. installs `CLAUDE.md`, `.claude/agents/ue-bp-auditor.md`, `ue-bp-worker.md`, `ue-doc-writer.md` and `docs/refactor/FINDINGS.md`

Then start a new session in the project. It runs under the installed `CLAUDE.md`: audit, contract and task list (approved by you), one task at a time with a checkpoint after each, final review, documentation.

## Requirements

- unreal-mcp configured for the project, with the editor running, before the first audit. Setup itself does not need it.
- The plugin is only needed for setup. The installed files work in the project without it, so teammates do not need the plugin.

## Layout

```
.claude-plugin/marketplace.json
plugins/ue-refactor/
  .claude-plugin/plugin.json
  skills/setup/SKILL.md                 the setup procedure
  skills/setup/templates/claude-rules.md  becomes the project's CLAUDE.md
  skills/setup/templates/agents/          copied to .claude/agents/
```
