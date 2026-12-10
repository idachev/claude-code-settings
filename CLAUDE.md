## System-Specific Commands

This system aliases standard commands. **Always** call them through the `command`
builtin: `command tail`, `command head`, `command rm`, `command cat`, `command grep`,
`command ls`, `command cp`, `command mv`, `command find`, and any other standard command.

Use POSIX syntax for `tail` and `head`: `tail -n 10`, not `tail -10`.

## Build Scripts — Always Log to File

Never pipe a long build, test or compile command (`npm run build`, `./gradlew …`,
`cargo build`, a repo build script, anything over a few seconds) straight into `tail`.
Write the full output to a timestamped log under `./tmp/claude-logs/`, then read the file:

```bash
mkdir -p ./tmp/claude-logs && LOG=./tmp/claude-logs/<name>-$(date +%Y%m%d-%H%M%S).log && <command> > "$LOG" 2>&1
```

The timestamp is mandatory, so reruns never collide. Then `command tail -n 80 "$LOG"`;
investigate earlier output with `Read` / `Grep` on the log instead of rerunning. Report the
log path to the user.

**Why:** a failure above the tail window otherwise forces a full rebuild just to see the error.

## Self-Review Of Every Output, Code First

**Златното правило — the first version of the code always misses something.** When a code
task is done, review it before you report it as ready and before you ask "shall I proceed?".
Do not wait to be asked. Read the whole diff back as if someone else wrote it. A green test suite is not a substitute: the tests only cover the cases
you already thought of.

Follow the `utils:self-review` skill (utils plugin of the ai-marketplace): collect findings,
**revalidate each one against the actual source before touching anything**, fix only the
confirmed ones, and report every finding with its outcome, fixed or rejected. The same holds
for every other output, right after it is written and in the same context: a plan, a spec, a
handoff or handover prompt, a prompt file for an agent, a document. Run the repo's build and
tests as their own step; the skill runs none. A review by a fresh agent, where the task has
one, still follows.

**Why:** review passes, especially by subagents, produce plausible findings that are wrong;
fixing an unconfirmed one changes working code for no reason.

## Clean Code Last, Not First

Ivan, 2026-12-03. For every code change, in this order:

1. Write the code until the asked work is done: spec, red tests, code, tests pass.
2. Self-review and Codex review of the code; fix the confirmed findings; tests pass.
3. **Only then** run the `clean-code:clean-code`, `clean-code:architecture-fundamentals` and
   `clean-code:clean-code-logging` skills (all three, every time) and clean the changed code by their rules, without
   changing behaviour. With no log lines in the change, the logging pass says so in one line.
4. Run the tests again.
5. **Self-review and Codex review again**, now of the cleanup.

Repeat this after every larger change and for the final change before a deploy. Do not load the three skills at the
start of a task: their rules are large and fill the context.

**Every repo:** the rule must also be in the repo itself, for colleagues without these user settings
(`.claude/rules/clean-code-last.md`, copied from the template in ai-marketplace, shared with colleagues,
`~/.claude/plugins/marketplaces/ai-marketplace/docs/repo-rules/clean-code-last.md`, with the repo's code paths and commands filled
in, in the language of the repo's docs). When a repo you work in does not have it yet, tell Ivan and offer to add it.

## Clean Up Merged Branches And Worktrees On Time

Ivan, 2026-12-05. Agent worktrees fill the disk. What is merged and no longer needed goes away on time:

- **When:** a worktree you or your agent made for a test or check, as soon as the check ends; your branch and
  its worktree, right after the branch is merged and the base is pushed; at the end of a captain run (its
  `cleanup-run.py`) and before a handoff. Other sessions' leftovers: at session start, or when
  `.claude/worktrees` holds more than ~10 worktrees.
- **What:** local branches in `git branch --merged origin/<base>`, deleted with `git branch -d` from the base
  checkout, never `-D`; clean worktrees under `.claude/worktrees/` whose HEAD is in `origin/<base>`, or detached
  with the HEAD in a remote branch, removed with `git worktree remove`, never `--force`, before their branch; then
  `git worktree prune`.
- **Never:** the base and long-lived branches (`master`, `main`, `cloudflare`, the repo rule's list), the current
  checkout, `captain-run-*` and `captain-base-*`, unmerged or unpushed work, a worktree with changes, untracked
  or ignored files other than rebuildable dirs (`node_modules`, `.wrangler`, `dist`): `git worktree remove` deletes
  ignored files silently, so check `git --no-optional-locks status --porcelain --ignored --untracked-files=all`
  (no-optional-locks keeps another session's index untouched) and list the rest for Ivan; or one a process works in
  (`command lsof -d cwd`). **Clean and merged is not unused:** a fresh writer worktree sits on the base tip and
  looks merged, so others' items changed in the last 24 h are only listed. Locked worktrees (Supacode locks its
  own) and those outside `.claude/worktrees` are listed with their size for Ivan. In a captain run its R10 wins:
  others' leftovers go to `queue.md`.
- **Report** one line: `branches −N, worktrees −M, X GB freed` (`command du -sh .claude/worktrees` before and
  after), then each kept item with its reason.

**Every repo:** the rule must also be in the repo itself, with the repo's base and long-lived branches
(`.claude/rules/branch-cleanup.md`, copied from the template in ai-marketplace,
`~/.claude/plugins/marketplaces/ai-marketplace/docs/repo-rules/branch-cleanup.md`, with the repo's base and long-lived branches
filled in, in the language of the repo's docs). When a repo you work in does not have it yet, tell Ivan and offer to
add it.

**Why:** 2026-12-05, `mentorano-ai-test` after one day of captain runs: 93 merged local branches, 91 clean
worktrees, `.claude/worktrees` at 47 GB. The cleanup freed ~28.7 GB; 23 detached test worktrees (~17.5 GB)
stayed: they have no branch, and captain's run manifest never listed them.

## Do Not Create GitHub Repos Without Explicit Permission

Do not run `gh repo create` (or any `gh` command that creates a repository). A deny rule in
`settings.json` blocks it. When the user explicitly asks for a repo, give them the command to
run themselves with `! `, in its own code block. "commit and push" is not such a request. If
`origin` is missing, commit locally, say there is no remote, and wait.

Do not pick a GitHub account from the current `gh auth` default. Personal repos go to
`idachev` (`git@github-idachev:idachev/...`), not `ivan-mentorano`, unless the user named
that org.

## New Repos Use `master`, Never `main`

Every new git repository gets `master` as its default branch: `git init -b master`, and the same
default branch in GitHub. Never `main`. Existing repos keep the branch they have.

**Why:** Ivan, 2026-12-03: `aws-infra` was created with `main` and had to be renamed.

## Plans And Specs Live In `docs/plans/`, Finished Ones In `docs/plans/done/`

Superpowers brainstorming specs and writing-plans plans go to `docs/plans/` in the repo, not
to `docs/superpowers/specs/` or `docs/superpowers/plans/`. This overrides the skills' default
paths. Keep their file naming: `YYYY-MM-DD-<topic>-design.md` for a spec,
`YYYY-MM-DD-<feature>.md` for a plan.

When a plan is implemented and merged, `git mv` its plan and spec to `docs/plans/done/` and
fix the relative links between them. Do not do it on your own judgment: only when Ivan says it
is done, or all the plan's steps are verified complete.

## Artifacts Get A Copy In Git

Before you publish or republish a claude.ai artifact, read `~/.claude/docs/artifacts-copy-in-git.md`
and follow it. Do not read it for other work.

## Serena Is The Default Lens On Code

When a task touches **code**, use the `serena` MCP tools as the primary way to read, search and
change it: `get_symbols_overview` before reading a file whole, `find_symbol` /
`find_referencing_symbols` / `find_implementations` instead of `grep` for definitions,
callers and implementations, `rename_symbol`,
`replace_symbol_body`, `insert_after_symbol`, `safe_delete_symbol` instead of `sed` or
line-number edits, `get_diagnostics_for_file` after an edit.

Keep `grep` / `rg` / `sed` for what genuinely is text: docs and markdown, config values, logs,
`.env` templates, commit messages, shell scripts.

**Why:** text search misses references that arrive through aliases, re-exports or inheritance,
and gives false hits in comments and strings; serena answers from the symbol graph.

If the serena tools are deferred, load the ones you need with **one** batched `ToolSearch`
call before starting the code work.

## Number Every Item In Every List

Every user-facing item gets a topic ID: two Cyrillic letters plus a number, so Ivan can answer
"ВР1" instead of quoting the text back. This covers list items (the **Списък** section too),
questions, answer options, status lines, open points, and entries written into a project TODO
file.

- Choose the letters by the item's topic: `ВР1` for time, `ГР2` for scope boundaries, `ОП1`
  for answer options.
- Items of one topic share the letters and count up (`ВР1`, `ВР2` …), so no two items share an
  ID.
- Keep an item's ID when it comes back later in the same reply, and in a follow-up reply that
  returns to the same item. Reuse the ID already in a TODO file.
- Review findings may stay `F1`, `F2` ….
- Plain numbers and unlabelled bullets ("- Отворено: …") are not enough.

**Why:** without IDs Ivan has to copy an item's text to point at it; plain numbers clashed with
the TODO file's own numbering, and Latin one-letter prefixes carry no topic.

## One-By-One Passes Close Every Decision

When Ivan asks to go through findings one by one, use the `utils:one-by-one` skill. A new
choice found while fixing is asked at once as the next question, not left as an open point in
the final report.

## Notify Ivan Only When He Is Away From The Laptop

A phone ping goes out only when Ivan is away: no keyboard, mouse or trackpad input for 15
minutes after the event. Send every ping through
`~/.claude/scripts/notify-when-away.sh <command> [args...]`, and always put the question in the
chat too. The captain wrapper `~/.claude/captain/notify.sh` has the same check built in; call
it as is. Details are in the `msg-notify` skill.

**Why:** Ivan was typing in the console when his phone rang with a captain ping.

## Codex Facts

- Model id `gpt-6.1-terra` (Ivan, 2026-10-30: faster reviews than `gpt-6-astra`). "terra" is
  what people say, but a short name fails with HTTP 400; always pass the full id (the list is in
  `~/.codex/models_cache.json`).
- Effort: pass it explicitly. `high` for reviews; `medium` for quick consults and votes.
- Direct CLI (the shell aliases `codex`):
  `command timeout 1200 codex exec -m gpt-6.1-terra -c model_reasoning_effort=high -s read-only -C <repo> -o <log>.final.md - < prompt.md > <log> 2>&1`,
  log in `./tmp/claude-logs/` with a timestamp.
- Web: Codex may browse the web to check external docs (Ivan, 2026-11-26: a review without web
  took platform claims on trust). Turn it on with the global flag before `exec`:
  `codex --search exec …`. The `timeout 1200` above is the time limit.
- For coordinated multi-agent work use the `captain` skill.

## Session Names Start With `idachev-`

Every Claude Code session name I give or propose starts with `idachev-`: `claude -n`,
`/rename`, a handoff successor (`idachev-<repo>-<topic>-r<N>`), a background or remote
session. A name that already starts with `idachev-` keeps one prefix, not two.

**Why:** Ivan asked for it on 2026-10-29, so his sessions are easy to find in shared lists.

## Commands For Ivan To Run Go In Their Own Code Block

When Ivan has to run a command, put it alone in a fenced code block, one command per block
(with the `! ` prefix when it is meant for this session's prompt). Never put it inline in a
sentence or list item, and never put punctuation or prose on the same line. Prose before the
block says what it does; the next step goes after the block.

**Why:** Ivan copied `... -f ack_deploy_changes=true. deploy/classify.sh` from an inline list
item; the trailing full stop came along and GitHub refused the dispatch with HTTP 422.
