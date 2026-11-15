---
name: setup
description: Set up the planner / auditor / worker refactor workflow in an Unreal Engine project. Scans the project for version control (Git, Perforce, Plastic SCM, Subversion, Mercurial or none), interviews the user about the refactor, then installs a configured CLAUDE.md and the ue-bp-auditor, ue-bp-worker and ue-doc-writer agents. Use this whenever the user wants to start, plan or prepare a refactor or cleanup of an Unreal project (Blueprints or C++) that has no refactor rules yet, asks to set up the refactor workflow, agents or CLAUDE.md for a UE project, or wants to change the answers of an earlier setup. Not for carrying out refactor tasks in a project that is already set up.
---

# Unreal refactor setup

This skill prepares an Unreal Engine project for a refactor run by a planner (the main session) and three subagents: `ue-bp-auditor`, `ue-bp-worker` and `ue-doc-writer`. It runs once per project and leaves behind:

- `CLAUDE.md` in the project root: the standing rules, with this project's facts filled in
- `.claude/agents/`: the three agent files
- `docs/refactor/FINDINGS.md`: what the scan found and what the user answered

The rules go into `CLAUDE.md` and not into this skill because they must be in context in every later session, and a skill is only in context when it is run.

Work through the steps in order. Steps 0 to 4 only read and ask; nothing is written to the project before step 5, so the user can stop at any point without cleanup.

## Step 0. Preflight

- Find the `.uproject`. The folder that holds it is the project root, and everything is installed there. If there is no `.uproject` in or near the working directory, say so and stop: this workflow assumes an Unreal project.
- If the project root is not the session's working directory, tell the user. `CLAUDE.md` is only loaded for sessions started in its folder or below it, so later sessions should be started in the project root.
- Read the existing `CLAUDE.md`, if there is one:
  - It starts with `# Unreal Engine project: refactor rules`: setup has run before. Tell the user what it currently says about the project and the target, and ask whether to change the answers or leave it. To change them, run steps 1 to 4 again for the parts that changed and edit the existing sections; do not reinstall the rest.
  - It holds other content: it belongs to the user. Ask whether to add the refactor rules below their content or stop. Never replace or shorten what is there.
- Look in `.claude/agents/` for files named `ue-bp-auditor.md`, `ue-bp-worker.md`, `ue-doc-writer.md`. If one exists and differs from the template, ask whether to keep it or replace it; a project may have tuned its agents on purpose.

## Step 1. Scan for version control

Do this before anything else, because the plan depends on it: how a finished task is saved, whether files must be checked out first, and whether saving a task sends it to other people.

Use read-only commands only. Look in the project root and in its parent folders, since the repository or workspace root is often above the `.uproject`.

| Sign | System |
|---|---|
| `.git` folder; `.gitattributes` with `filter=lfs` means Git LFS is in use | Git |
| `.p4config` or `.p4ignore`; `P4PORT` / `P4CLIENT` / `P4CONFIG` set; `p4 info` names a client root that contains the project | Perforce |
| `.plastic` folder | Plastic SCM (Unity Version Control) |
| `.svn` folder | Subversion |
| `.hg` folder | Mercurial |
| `Provider=` in `Saved/Config/<Platform>Editor/SourceControlSettings.ini`, if the file exists | what the editor itself is connected to |

Then find out, for the system found:
- whether its command-line client is installed and answers (`git status`, `p4 info`, `cm status`, `svn info`, `hg status`)
- the current branch, stream or workspace, and whether changes are already pending
- whether files are read-only until checked out, and whether binary assets use exclusive locks (Perforce `+l` file types, Git LFS lockable files, Plastic lock rules, Subversion `needs-lock`)
- whether `Saved/`, `Intermediate/`, `DerivedDataCache/` and `Binaries/` are ignored
- whether a checkpoint stays local (Git, Mercurial: nothing leaves the machine until a push) or lands on the team's server at once (Perforce, Subversion, Plastic)

Report what you found in a few lines before asking anything.

- Two systems present: ask which one is the source of truth.
- None: say plainly that binary assets will have no rollback, and ask whether the user wants to set one up first. Never create a repository or workspace without being asked.
- A system not listed here, or a missing client: ask the user how they save and roll back work.

## Step 2. Detect the rest

Read what the repository already says, without opening the editor or any Blueprint. Every fact found here is a question the user does not have to answer.

- the `.uproject`: engine version, C++ modules, enabled plugins
- `Source/` and `Plugins/`: which modules and plugins belong to the project and which are third-party
- the top-level folders of `Content/`
- `Config/Default*.ini`: input system, default maps, game mode
- whether unreal-mcp is configured (`.mcp.json`) and connected

unreal-mcp is not needed for setup, but the agents cannot read or edit Blueprints without it. If it is missing or not connected, tell the user now so they can fix it before the first audit.

## Step 3. Ask

Put the questions below to the user in batches of at most four, with the question tool when there is one. Skip a question the scan already answered, or offer the detected value as the first option so the user only confirms it. Ask a follow-up when an answer is too vague to plan from ("clean up the character" is not a target). Do not fill in an answer the user did not give; an unanswered question is recorded as open.

Goal
- What is this refactor for, in one or two sentences? What hurts today: hard to change, bugs, coupling, performance, hard to hand over?
- Which assets, classes, folders or systems are the target? Which one is the worst?
- What should the end state look like: logic split into components, interfaces instead of casts, data assets, Blueprint logic moved to C++, subsystems, dead code removed, something else? Is there a piece of the project that already looks the way it should?
- Must behaviour stay exactly as it is (tasks only move logic), or may a task fix bugs it finds?

Limits
- What must not be touched or resaved: assets, folders, maps, plugins, third-party content, things another person is working on?
- Is the project Blueprint-heavy, C++-heavy or mixed, and should it stay that way? C++ changes: never, only when a task says so, or free?
- Which names and signatures must survive because something else uses them: levels, widgets, animation Blueprints, save games, other team members' work?

Architecture
- How may the pieces talk to each other: Blueprint interfaces, event dispatchers, gameplay tags, the Ability System, subsystems, direct references? Is anything banned, such as casts to concrete classes?
- Which frameworks and conventions must the refactor respect: Enhanced Input, GAS, CommonUI, an in-house plugin, naming and folder rules?
- Single-player, listen server or dedicated server? Does every task need a client test?

Version control (word these for the system the scan found)
- May the planner make a checkpoint after every completed task without asking each time?
- Where does the work go: the current branch, stream or workspace, or a new one for the refactor?
- If a checkpoint lands on the team's server at once: is that wanted after every task, or should tasks be held back (shelved, on a task branch or stream) until the user releases them? If it stays local: may the planner ever push? Default: no.
- If files need a check-out or a lock: may the planner check out and lock the files a task names? What should happen when someone else holds a lock?
- If changes were already pending at the scan: checkpoint them first, keep them out of every task checkpoint, or something else?
- If there is no version control: set one up now, or work with file backups?

Verification and workflow
- What proves a task works: compile only, PIE steps on which map, automated tests, a packaged build? Who does the manual tests?
- Is a documentation pass wanted at the end? For which areas, in which language?
- Anything else: order of priority, a deadline, an earlier attempt and why it failed?

## Step 4. Confirm

Work out the exact version-control commands for this project: list what changed, check out or lock, make a checkpoint. Take them from the client's own help rather than from memory, and try the read-only ones. Later sessions will run exactly what is written down, so a wrong flag here repeats on every task.

Then show the user the text that will go into `CLAUDE.md`: the "Project" paragraph, the "Version control" block and the "Refactor target" paragraph. Keep them short, since this file is loaded in every session; the detail goes to `FINDINGS.md`. Wait for the user's OK, and correct what they correct.

## Step 5. Install

1. `CLAUDE.md`: read `${CLAUDE_SKILL_DIR}/templates/claude-rules.md` and write it to the project root as `CLAUDE.md` with every `{{...}}` token replaced. No `{{` may be left in the file. If the user chose in step 0 to keep their existing `CLAUDE.md`, add the rules below their content instead.

   | Token | Replace with |
   |---|---|
   | `{{DATE}}` | today's date |
   | `{{PROJECT}}` | engine version; Blueprint-heavy, C++-heavy or mixed and whether to keep it so; the C++ policy; the network model; how a task is verified |
   | `{{VC_SYSTEM}}` | the system, and the branch, stream or workspace the work goes to |
   | `{{VC_LIST}}` | the command that lists what changed |
   | `{{VC_CHECKOUT}}` | the check-out or lock command, or "not needed" |
   | `{{VC_CHECKPOINT}}` | the command or commands that make a checkpoint, or the backup method when there is no version control |
   | `{{VC_LEAVES}}` | when a checkpoint leaves the machine: at once, on push, never |
   | `{{VC_AGREED}}` | what the user agreed to: checkpoint per task, submit or push, locks, what to do with changes that were already pending |
   | `{{TARGET}}` | target assets, the end state, what is out of scope, how the pieces may communicate |

2. Agents: copy the three files from `${CLAUDE_SKILL_DIR}/templates/agents/` into `.claude/agents/` in the project root with a file copy, unchanged. Skip a file the user chose to keep in step 0.

3. `docs/refactor/FINDINGS.md`: a "Detected" section with the scan results, then one section per question topic with the user's answers, and an "Open" list for anything not answered.

Do not put the new files under version control yourself. Tell the user they are new, and that the baseline entry of the task list will cover them.

## Step 6. Hand over

Tell the user, in a few lines:
- what was written and where
- to start a new session in the project root, so `CLAUDE.md` and the agents are loaded
- to have the editor running with unreal-mcp connected before the first audit
- that the next step is the audit of the target, and that they will approve the contract and the task list before any asset is edited

Stop here. The audit belongs to the next session, which runs under the installed rules.
