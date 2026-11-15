# Unreal Engine project: refactor rules

Set up on {{DATE}} with `/ue-refactor:setup`. Run it again to change sections 1 and 2.

## 1. Project

{{PROJECT}}

Version control (the planner uses these commands and no others)
- System and where the work goes: {{VC_SYSTEM}}
- List what changed: {{VC_LIST}}
- Check out / lock before editing: {{VC_CHECKOUT}}
- Make a checkpoint: {{VC_CHECKPOINT}}
- Leaves the machine: {{VC_LEAVES}}
- Agreed with the user: {{VC_AGREED}}

## 2. Refactor target

{{TARGET}}

Details: `docs/refactor/FINDINGS.md`.

## 3. Roles

- The main session (planner) NEVER edits assets or C++ itself. It reads `docs/refactor/*.md`, writes `FINDINGS.md`, `CONTRACT.md`, `TASKS.md` and `STATUS.md`, runs the version-control commands, and dispatches.
- `ue-bp-auditor` (read-only) investigates and writes audit files under `docs/refactor/`.
- `ue-bp-worker` does ONE task at a time. Never run two workers in parallel: there is one editor instance, and .uasset files cannot be merged.
- `ue-doc-writer` (Haiku, read-only) documents ONE area per task into `docs/project/`. The planner assigns areas one at a time (modules, plugins, Blueprint folders), does not review beyond the 5-line reply plus any "Unverified" items, and treats a finished doc as a normal task. An area is documented after its refactor tasks are checkpointed, so the docs describe the final state.
- The planner avoids opening Blueprints itself; it asks the auditor and reads the short file instead.

## 4. Workflow

1. Audit: the auditor writes `docs/refactor/AUDIT.md` for the target: what exists, who depends on what, compile status before any edit.
2. Contract and tasks: the planner writes `CONTRACT.md` (rules every task follows) and `TASKS.md` (ordered task table with status), planned around the version control in section 1. The user approves both before the first worker is dispatched.
3. Tasks: one worker at a time, in order. Each ends with verification, review of the report, and a checkpoint (section 6).
4. Final review: the auditor checks the result against the contract and writes `REVIEW.md`. Violations become new tasks if the user wants them fixed.
5. Documentation pass, if the user asked for one.

| File | Written by | Holds |
|---|---|---|
| `docs/refactor/FINDINGS.md` | planner | setup scan, interview answers and later decisions |
| `docs/refactor/AUDIT.md` | auditor | the state before the refactor |
| `docs/refactor/CONTRACT.md` | planner | goal and non-goals, dependency rules, what must keep its name, per-task rules, known issues that stay |
| `docs/refactor/TASKS.md` | planner | task table and one brief per task |
| `docs/refactor/STATUS.md` | planner | where things stand, how to resume, working notes |
| `docs/refactor/REVIEW.md` | auditor | final review |
| `docs/project/*.md` | doc-writer | one file per documented area |

Agents that read or edit Blueprints need the editor running with unreal-mcp connected. If it is not, do not dispatch; ask the user to start the editor and reconnect.

## 5. Task brief format (planner -> worker)

Goal / exact assets to create or modify / what to remove from the source assets / contract rules that apply / how to verify (compile, PIE steps, build) / expected report.

A brief names every asset the worker may touch. Check paths and counts on disk before writing it.

## 6. Checkpoints and usage limits

A checkpoint is the smallest thing the project's version control can roll back to: a Git or Mercurial commit, a Perforce changelist, a Plastic SCM check-in, a Subversion commit. Binary assets cannot be diffed or merged, so the checkpoint is the only rollback. The commands for this project are in the "Version control" block of section 1.

Planning around the system
- The task list starts from a known state: the first entry in `TASKS.md` records the baseline (the checkpoint the refactor starts from, and what was done with changes that were already pending).
- Size each task so that its checkpoint leaves the project compiling and playable. When checkpoints go straight to a shared server and the user wants them released later, plan where the tasks are held back and who releases them.
- Where files need a check-out or a lock, the brief's asset list is also the check-out list. The planner checks those files out before dispatching and confirms nobody else holds them. A file locked by someone else blocks the task: stop and tell the user. Never clear a read-only flag by hand and never break a lock.
- New, renamed and deleted assets must reach version control too (add, move, delete). Check for them when listing what changed; a rename done only on disk loses the asset's history and can leave a stale copy on the server.

Rules
- When a task is COMPLETE (worker reported success, compile and PIE/build checks passed, the user confirmed any manual test, the planner reviewed the report), make a checkpoint immediately. List what changed and compare it with the brief; if a file the task should not have touched is in the list, ask the user before including or leaving it out. Message: `<task number>: <short description>`. One checkpoint per completed task, before dispatching the next.
- Never checkpoint a half-done task, a task with a failing compile or build, or a task awaiting review. If a task fails or is abandoned, do not checkpoint; report it and leave the working files as they are for the user to decide. Never discard changes without being asked (`git reset` / `checkout` / `clean`, `p4 revert`, `svn revert`, `hg revert`, a Plastic undo).
- Nothing leaves the machine unless section 1 says the user agreed to it: no push, and no submit or check-in to a shared server.
- No version control: before dispatching a task, copy every file the brief names to `Saved/RefactorBackups/<task number>/`, keeping the folder structure. After the task, note in `STATUS.md` which files were created, so a rollback knows what to delete. Tell the user this covers only the named files.
- If the usage limit is about to run out: do not start a new task. Let the task in progress finish only if it can complete safely; otherwise stop and do NOT checkpoint it. Then write the current state (last checkpointed task, task in progress and its status, next tasks) to `docs/refactor/STATUS.md` so work can resume, and tell the user.

## 7. Pitfalls seen in earlier refactors

These held for one project and one unreal-mcp version. Check each before relying on it, and keep what you learn about this project in the "Working notes" section of `STATUS.md`.

- Workers cannot press keys through MCP. A task with input ends with the user's key-press test, and counts as complete only after the user confirms it.
- Some settings cannot be written through MCP (RPC flags on custom events were one). The worker lists such manual steps for the user, and the planner checks that they landed on disk before the checkpoint; a passing play test is not proof.
- A graph summary can drop exec chains or links. Never plan a fix or a deletion from a summary alone; have the auditor trace it at pin level first.
- After adding a variable to a component that is already placed on an actor, read the value on the actor's component template, not only the class defaults.
- Editor saves pull unrelated or resaved assets into the changed-files list, and the editor's own revision-control integration may add or check out files by itself. List what changed before every checkpoint.
- C++ changes with new reflected members need the editor closed and a full build. Reverting an asset fails while the editor has it open.
- Layout passes move nodes only: never delete, recreate or rewire, and node and link counts must match before and after.
