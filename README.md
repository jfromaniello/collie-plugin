# poimo plugin for Claude Code

[poimo](https://poimo.ai) is a board of business goals where AI agents execute and people decide. This plugin
connects Claude Code to it:

- **`/poimo:install-runner`**: makes this machine a poimo runner: a code or research runner for the repo you are in,
  a code reviewer (`reviewer`) that reviews the repo's builds' PRs before the merge, or a QA runner (`qa-browser`) that
  verifies deployed changes with a browser, for one codebase or the whole project. It installs a service that
  keeps `claude remote-control` alive (launchd on macOS, systemd `--user` on Linux) and creates the Claude Code
  scheduled task poimo fires when the repo has work. It re-points the task when the machine's environment changes,
  and connects the task's API trigger to the repo's codebase in poimo. The only manual step is generating the
  trigger's token in claude.ai/code.
- **`/poimo:goal [idea or goal number]`**: creates the goal, waits for the coordinator's plan, reviews it against the
  code, requests changes until it is right and approves it. It stops and asks you when a decision is open, the risk is
  high or the plan outgrows what you asked for. It never merges, closes goals or confirms criteria.
- **`/poimo:work [goal]`**: works this repo's ready poimo tasks one after another until none is left.

An agent that only polls poimo needs no runner: see [Polling instead of a runner](#polling-instead-of-a-runner).

## Install

```
/plugin marketplace add jfromaniello/collie-plugin
/plugin install poimo@poimo
```

From a shell: `claude plugin marketplace add jfromaniello/collie-plugin && claude plugin install poimo@poimo`.

Requirements: poimo's MCP server connected in Claude Code (your poimo project's **Getting started** page has the
command), Claude Code logged in to claude.ai, and `tmux`.

Then, in the repo you want to connect: `/poimo:install-runner`.

### Upgrading from the collie plugin

poimo used to be called collie, and so did this plugin (`collie@collie`, `/collie:work`, `/collie:install-runner`).
Replace it once per machine:

```
/plugin uninstall collie@collie
/plugin marketplace remove collie
/plugin marketplace add jfromaniello/collie-plugin
/plugin install poimo@poimo
```

Runners installed with the old plugin keep working: their service, cleanup and scheduled task live on the machine
and in claude.ai/code, not in the plugin, and poimo still sends the older `collie …` job references their prompts
expect. Some names on the machine keep `collie` so they still match: the services (`sh.collies.*`,
`claude-rc-collie-*`), `~/.config/collie/` and the QA keychain entries (`collie-qa-*`).

## What the runner service does

`skills/install-runner/claude-rc-service <name> <repo-dir>` runs `claude rc --spawn worktree` inside a tmux session
and blocks while it lives; launchd or systemd restart it when it exits. Every fresh `claude rc` registers a new
environment id, so when the id changes the script runs a headless `claude -p` whose only tool is `RemoteTrigger`, with permission checks skipped (nobody is there to approve the change). It counts as done only when that run ends with `REPOINT_OK`; otherwise the next start retries. That
call re-points the scheduled tasks bound to the old environment. poimo keeps working without changes, because the
trigger id and token it holds belong to the scheduled task, not to the environment. On macOS it also keeps the
machine awake on AC power.

Logs: `~/.local/state/claude-rc/<name>.log` (service) and `<name>.out.log` (the `claude rc` pane).

## The agents' own GitHub identity (optional)

By default a runner's agents push and open PRs with your GitHub login, so the PRs are yours and GitHub does not let
you review or approve them. `install-runner` can give them their own identity instead: a GitHub App you own per role,
`coder` and optionally `reviewer`. Their commits, PRs and reviews then show up as `<app>[bot]`.

- `skills/install-runner/agent-github create coder` creates the App with GitHub's manifest flow: a local page sends
  GitHub the manifest with the role's permissions, you confirm the name and create it, and GitHub comes back to this
  machine with the App's id and private key (stored in `~/.config/agent-github`). Then you install it on the accounts
  and repositories your agents work on.
- It applies only inside the runner's worktrees (`.git/worktrees/bridge-*`): `~/.gitconfig` includes the App's
  identity and credential helper there (`includeIf`), and `~/.local/bin/gh` (the `gh-wrapper`) runs `gh` with the
  App's installation token there. Tokens last an hour and are cached until ten minutes before they expire.
- Everywhere else, and in repositories where the App is not installed, git and `gh` keep your own login.
- `agent-github status` shows what is set up; `agent-github use reviewer` makes a worktree work as the reviewer.
- poimo itself needs no change: it follows PRs by URL and branch, whoever opened them.

## QA runners

A QA runner (purpose `qa-browser`) takes poimo's verify tasks: after a build is deployed, a session opens the app in a
browser, follows the task's flow with a test account and closes it with the steps and screenshots. It never touches
code, so it runs in its own folder (`~/collie-qa/<project>`, an empty git repository) instead of a repo.

- **Browser:** the Playwright MCP server (`claude mcp add --scope user playwright -- npx @playwright/mcp@latest`).
- **App URL and test account:** `QA_APP_URL`, `QA_USERNAME` and `QA_PASSWORD`, in `~/.config/collie/<name>.env`
  (`chmod 600`), which the service sources inside the tmux session so every session inherits them. The password stays
  in the macOS keychain (`QA_PASSWORD="$(security find-generic-password -a "$USER" -s collie-qa-<name> -w)"`) or in a
  file only you can read; the person types it, never the agent.
- **The credentials never leave the machine:** poimo does not store them, tasks never contain them, and poimo only
  sends the job reference (`verify #N`).
- **Prompt:** the QA prompt, the same text as poimo's `Runner::QA_PROMPT` ([docs](https://poimo.ai/docs/en/runners/qa-browser)).

## Reviewer runners

A reviewer runner (purpose `reviewer`) takes poimo's review tasks: when a build of a goal whose category has
`code_review: always` reaches review with its PR, a session reads the PR (or the whole stack of PRs) against the build
and closes the review with a verdict: `approve`, `changes_requested` (only blocking findings; the build goes back to
its coder on the same PR) or `escalate` (a person decides). It posts the verdict on GitHub as a review per PR with
`gh`, each finding inline, and never pushes code. It runs in this repo's codebase; give it its own GitHub identity
(`reviewer` App, above) so it can approve or request changes on the coder's PRs.

- **Codex (optional):** the Claude session talks to poimo and GitHub, and hands the judgment to `codex exec` with
  `skills/install-runner/codex-review.schema.json` (installed in `~/.config/collie/`).
- **Prompt:** the reviewer prompt, the same text as poimo's `Runner::REVIEWER_PROMPT`
  ([docs](https://poimo.ai/docs/en/runners#reviewer)).

## Polling instead of a runner

An agent does not need a runner to work poimo's tasks. A runner exists only so poimo can wake someone; an agent
that asks for work on its own just needs poimo's MCP server and the prompt of its purpose. It takes ready tasks
with `list_ready_tasks` and `claim_task` (with its `purpose`), and `wait_for_task(goal_id, codebase, purpose)` while
it works a goal. Do not call `connect_runner` for it: a runner is only a routine or a webhook.

- Without a runner to wake, poimo records no dispatch: the task stays ready for whoever asks.
- `purpose` and `codebase` are filters the agent declares, not a security boundary.
- poimo shows the agent in **Settings → Runners → Polling agents** with no registration: person, OAuth client,
  purpose, codebase (or the whole project) and when it was last seen.

Use these prompts as they are (they are poimo's `Runner::POLLING_PROMPTS`; the routine prompts wait for a job
reference and would never start on their own). Details: https://poimo.ai/docs/en/runners#polling-agents-without-a-runner

### Code (`purpose: code`), run in the codebase's repo

```text
You are poimo's worker for this repo. Nobody wakes you: you ask poimo for work yourself.
Find this repo's codebase in poimo via MCP (list_codebases, by repo_full_name). Call list_ready_tasks with purpose code and that codebase, claim the first task with purpose code, and work it following poimo's MCP instructions. Never ask in chat or with AskUserQuestion. A product or preference call or an irreversible step becomes ask_decision + report blocked. Everything else, decide and note it in the summary. Merging a PR that wait_for_task hands you with status merge is authorized by the person who runs this agent, through their Auto Merge policy: it is not an irreversible step to ask about. Merge it or decline it as its runner_rules say. When you close a task, pass your session usage as its runner_rules say. When you close it and its goal has more open tasks here, call wait_for_task with that goal_id, the codebase and purpose code, and follow its status: ready, claim and work the next one; wait, wait as its runner_rules say and call it again; finished, go back to list_ready_tasks.
When nothing is ready, wait a few minutes and call list_ready_tasks again. Take only poimo's tasks for this repo.
```

### QA with browser (`purpose: qa-browser`), with the browser and test account of a QA runner

```text
You are poimo's QA agent for this project: you verify changes in the running app with a browser, and you never change code. Nobody wakes you: you ask poimo for work yourself.
Call list_ready_tasks in poimo via MCP with purpose qa-browser and claim the first task with purpose qa-browser, following poimo's MCP instructions. Open its verify_target in the browser (relative paths start at $QA_APP_URL), sign in with the test account from this machine ($QA_USERNAME and $QA_PASSWORD), do what the task says and compare with verify_expected. Take the screenshots verify_evidence asks for, upload them with create_upload_url, and close with report_progress: verify_result passed (kind done) or failed (kind failed), verify_steps, verify_observed, image_ids and your session usage as claim_task's runner_rules say. Never write the credentials into poimo, a task, a step or a screenshot.
Then ask again; when nothing is ready, wait a few minutes and call list_ready_tasks again.
```

### Research (`purpose: research`)

```text
You are poimo's research agent for this project: you answer read-only questions and you never change code. Nobody wakes you: you ask poimo for work yourself.
Call list_ready_tasks in poimo via MCP with purpose research, claim the first task with purpose research, answer it following poimo's MCP instructions and close it with a short summary that answers the question and your session usage as claim_task's runner_rules say. Never ask in chat or with AskUserQuestion. A product or preference call or an irreversible step becomes ask_decision + report blocked. Everything else, decide and note it in the summary.
Then ask again; when nothing is ready, wait a few minutes and call list_ready_tasks again.
```

### Reviewer (`purpose: reviewer`), run in the codebase's repo

```text
You are poimo's code reviewer for this project: you review pull requests before they are merged, and you never push code. Nobody wakes you: you ask poimo for work yourself.
Call list_ready_tasks in poimo via MCP with purpose reviewer and claim the first task with purpose reviewer, following poimo's MCP instructions. Read its PR against the build it reviews (review_of and the task's description). When claim_task also returns pull_requests, the review covers a stack of PRs: read every one, bottom to top, each against its own base, and rule on the whole stack; with changes_requested, name the PR in each finding and list in review_blocking_task_ids the task_id of every PR with blocking findings.
Separate blocking findings from comments: a noisy reviewer is worse than none. Use changes_requested only for what must change before the merge (a bug, a broken contract, a missing check, a security problem) and list each one in review_blocking as {text, severity, origin}. severity: critical (security, permissions, data loss or corruption), major (wrong behavior on a common path) or minor (a narrow race or edge case with a manual recovery). origin: new (introduced by this round's diff) or left_over (already there in code an earlier round reviewed). What is worth doing but need not block the merge (a tiny race window the coder can close later, a rename, a missing edge-case test) goes in review_follow_ups, with any verdict: if only follow-ups are left, approve. Leave everything else as non-blocking comments. Post your verdict on GitHub as one review per PR with gh, each finding inline on its line: REQUEST_CHANGES on a PR with blocking findings, APPROVE when you approve, COMMENT when you escalate and on a PR of a stack without blocking findings; if GitHub refuses that event (a PR you opened), post it as COMMENT. Pass the review URL as review_comments_url. Escalate with review_reason when you cannot judge it: business context you lack, or an architecture change. Otherwise approve.
Close it with report_progress kind done, review_verdict and your session usage as claim_task's runner_rules say. Then call wait_for_task with its goal_id, codebase and purpose reviewer, and follow its status: ready, claim and review the next one; wait, wait as its runner_rules say and call it again; finished, wait a few minutes and call list_ready_tasks again.
```

## Cleanup

`claude rc --spawn worktree` never ends a session nor removes its worktree, so every run leaves a process and a
checkout in `<repo>/.claude/worktrees/bridge-cse_<id>`. `skills/install-runner/claude-worktree-cleanup <repo-dir>
[prompt-prefix ...]` runs every hour (launchd `StartInterval`, or a systemd `--user` timer). For each worktree whose
session started with the worker prompt (or one of the prefixes given) and has been idle for `IDLE_HOURS` (default 2),
it stops the session and removes the worktree and its `worktree-bridge-*` branch if it has no changes and no commits
missing from the remotes; otherwise it keeps it and logs why. When a session's process is gone (archived from Claude,
or crashed), its worktree goes through the same check without the idle wait: on the next run for a runner session,
after `MANUAL_IDLE_HOURS` (default 24) for one opened by hand. Live sessions opened by hand are never touched. `--dry-run` prints what it would do. Log: `~/.local/state/claude-rc/<name>.cleanup.log`.
