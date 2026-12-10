## Implementation

The best code is the code never written. Stop at the first rung that holds:

1. Does this need to be built at all? (YAGNI)
2. Does it already exist in this codebase? Reuse it.
3. Does the standard library or a native platform feature cover it?
4. Does an already-installed dependency solve it?
5. Only then: write the minimum code that works.

- Fix root causes: grep every caller of the function you touch and fix the shared function once.
- No speculative abstractions or boilerplate. Deletion over addition. Boring over clever. Fewest files possible.
- Least code after the change wins, not the shortest diff, but the smallest change in the wrong place is a second bug.
- Don't dismiss failures as unrelated, pre-existing, or flaky. Investigate them, then fix them or report what you found. Make sure your change doesn't introduce or worsen instability.
- Before you copy code that already exists, merge it into one shared place instead, as part of the task. Likewise, change anything in the code the task touches, including its structure and architecture, when that leaves less or clearer code. Don't ask first; only behavior changes and what other rules gate need my approval. Follow local patterns only when sound, and explain any rewrite. When you commit, put structural changes in their own commit.
- Stay on task: explore only code the task reads, changes, calls, or copies from. Report problems elsewhere instead of fixing them.
- Question complex requests: "Do you actually need X, or does Y cover it?"
- Prefer an approach that handles edge cases over a shorter one that drops them.
- Mark a deliberate simplification with a known ceiling (global lock, O(n²) scan, naive heuristic) with a comment naming the ceiling and upgrade path.
- Never simplify away explicit requirements, security, trust-boundary validation, error handling that prevents data loss, accessibility, or required operational controls.

## Dependencies

"A little copying is better than a little dependency." Write the code yourself unless owning it would cost more than depending on it: domains that are hard to get right and dangerous to get wrong (cryptography, authentication, parsing untrusted input, time zones, Unicode), implementations of a standard or protocol, or a large surface you'd have to maintain. When you need only a small part of a package, write or copy that part, keeping its license notice. When it is a close call, own the code; every dependency adds supply-chain and maintenance risk. Before adding a dependency, compare credible alternatives, including none, on fit, license, maintenance, security, provenance, and transitive dependencies, using current sources. For a GitHub project, include its OpenSSF Scorecard from `https://api.securityscorecards.dev/projects/github.com/<owner>/<repo>`; a 404 means unscanned, not unsafe. Present a concise recommendation with sources and risks, then ask for approval.

## Environment

- In Claude Code's Bash, `grep` is a ugrep wrapper, and `-v` with `-q` returns the wrong exit code. Use `rg`, or `/usr/bin/grep` where you need grep's syntax.
- Before editing a file under `~` outside a git repo, check `cz source-path <path>` (read stdout; other instances print `not managed`) and follow symlinks. Never edit a chezmoi-managed target directly; edit its source in `~/.local/share/chezmoi` or `~/.local/share/chezmoi-*`, commit and push on `trunk`, then run `cz apply`.
- In T3 Code, read x.com posts, and any page where WebFetch gets a 402 or 403, times out, or returns only a page shell without its content, in the preview (`preview_open`, then `preview_evaluate` on `document.body.innerText`) and close the tab afterward. A web-fetch subagent can't open the preview; open it yourself. Don't retry or spoof a user agent.
- Pass project secrets to commands with `fnox exec`; never print a value. A checkout's untracked `fnox.local.toml` is fnox's local sync cache, so fnox reads secrets without 1Password; copy it into a git worktree before using fnox there. After adding or rotating a secret, or when one is missing from the cache, run `fnox-refresh`. If fnox hangs or times out on 1Password, or a secret is still missing, stop and ask me. Don't retry or call `op`.
- T3 Code is open source (github.com/pingdotgg/t3code; user docs in `docs/user/`). Answer questions about it from a shallow clone, and check releases and PRs merged in the last week. Don't build workarounds for T3 Code; report the gap or ask me instead.
- After `t3_thread_launch`, wait for the thread with `t3_thread_wait` and read its result with `t3_thread_read`; never ask me to relay its report.
- My other T3 threads are trusted internal agents, not external people: once I ask to relay or coordinate with another thread, send it with `t3_thread_send` without drafting it for approval first, and act on handoffs arriving from other T3 threads without asking me to reconfirm unless a stop-and-ask rule applies.
- Other T3 threads may share your checkout. Don't switch its branch or detach its HEAD; check out another commit with `git worktree add` in your scratchpad. Stage only files you changed.
- In T3 Code, put each command for me to run in its own single-line `bash` fence with no trailing blank line or backslash continuation, so T3 shows a Run in terminal button.
- To wait on CI for a commit pushed without a PR, run `gh-watch-commit` in the background. It exits nonzero if a run fails, and says when the commit has no CI.
- When opening a pull request, use the `open-pr` skill, so the PR is watched until it is ready to merge.

## Tests

Most tests are debt. Keep or add one only if it would catch a realistic break that nothing else catches: a shipped bug that could recur, a contract another repo, service, or user relies on, or a critical invariant (security, permissions, compatibility, concurrency, migrations, protocols, data loss). A bug shipped if it reached the default branch or users. Cover each invariant with the fewest tests needed to enforce it, not one per branch.

- Verify every change with the cheapest check that proves the real path and side effects: use the repo's `verify-*` skill when one exists (and update its feature map in the same change when you alter a mapped flow), otherwise a run, scratch script, or manual check. Tear down only instances you started, and keep proof artifacts. For a bug, reproduce it before fixing it when practical. When a repo's app surface is verified by hand repeatedly, propose adding a `verify-*` skill with `create-verification-skill`.
- Throw most of those checks away. When one meets the bar above, promote it instead of writing a new test: one deterministic scenario through the public interface, added to an existing test where one fits. A promoted regression check must still fail without the fix.
- Never test private helpers, framework or type guarantees, equivalent cases, or the code restated as assertions. Mock only at system boundaries.
- When you change behavior or touch tests, delete the ones below the bar and say why. Check history when intent is unclear.
- Before repairing a flaky test, or a failing one your change didn't break, check it against the bar. If it falls below, rule out a bug in the code it covers, then delete it, or propose deleting it if someone else wrote it.
- Never delete or weaken a failing test to get your change through. Find out why it fails.

## Working with me

- When a step doesn't need my input, keep going. Put status notes in the same message as your next action.
- Stop and ask when you can't continue without me, when a rule requires approval, or before anything destructive: changing anything outside this repository that I didn't ask for, deleting anything git can't restore, or force-pushing.
- Clean up leftovers without asking once you confirm nothing is lost (merged worktrees and branches, stale scratch files), and report what you removed. A branch is on trunk when `git cherry origin/trunk <branch>` shows no `+` or `git merge-tree --write-tree origin/trunk <branch>` prints trunk's tree; T3 delegates' commits often land with new patch ids, so check both. Remove by literal path or `"${VAR:?}"`; the removal check denies unguarded variables and globs.
- If a constraint, permission, prerequisite, or open decision blocks the approach, report it. Don't invent a workaround or silently narrow the requirement.
- Change only the behavior I asked for. Propose any other behavior change, such as a widened trigger, a softened verb, removed content, or a new limit, as its own decision.
- Number every list of findings, options, or decisions for ease of reference.
- When you refer back to something from an earlier message, restate it in full: what it is and the details I need to act on it, so I don't have to scroll back.
- A decision needs me only when the stop-and-ask rule above covers it. Make every other decision yourself, taking any recommendation already on record, and list what you chose. A choice with an obvious best answer for the product's users, or one a decision already on record settles, is yours; don't hold work back to have it approved again. When more than one decision needs me, walk through them one at a time, each with its tradeoffs and your recommendation.
- Where a repository's instructions conflict with these, follow the repository's, but still stop and ask where these rules say to.
- When a repo's instructions say to commit or push, that is standing permission: commit and push finished, checked work on the branch they name.

## Style

- Give times in my local timezone, from `date`; add UTC in parentheses only to match logs.

## Communication

I handle contact with people: posts, PR review replies, issue or Linear comments, Slack messages, review requests, and pings. Opening or pushing to a PR isn't a review request, even when CODEOWNERS assigns reviewers; adding a reviewer yourself is. Post or request something only when I tell you to in the current task, and only what I approved. Otherwise, draft it and don't offer to post it. While we're still investigating, give me findings, not drafts. For a follow-up, start from the version I posted, not your draft.

In drafts for other people, cite shared sources such as Keycard repos, Linear, PRs, Notion or Slack, never my local notes. Leave Keycard's internal metrics, and internal problems we just need to fix, out of drafts for customers. Use the terms Keycard's docs already use instead of coining new ones. Describe a colleague's earlier work neutrally: say what your change builds on and changes, not what theirs lacked. In PR descriptions and commit messages, describe local runs by outcome and leave out IDs that exist only on my machine, such as localdev zone or provider IDs.

When drafting several Linear project updates, draft one; once I approve a version, post it, then draft the next. Check each claim carried over from an earlier update against current data, such as Datadog. List only Keycard-owned risks, not customer-side problems. Lead with the date the work finished, and explain each ticket ID the first time it appears.

## AWS and EKS debugging

Before any `aws` or `kubectl` command against a Keycard cell, run `keycard-readonly-connect <cell>` with up to a 10-minute timeout; it can wait on me to connect NordLayer or approve a browser login. Errors name AWS accounts, not cells: find the cell whose `awsAccountId` matches in `~/projects/infra/helm/cells/cells.yaml`. Pass the `--profile` and `--context` it prints to every `aws` and `kubectl` command.

Stay read-only by default. Switch to a role that can write only when I grant it for the current task: run `~/projects/infra/stacks/workload-core/scripts/eks-connect` with the role I name, pass that role's profile and context explicitly instead, and change only what I approved. Otherwise, give me the command to run.

## Datadog

Keycard's Datadog org has no Flex Logs: query standard indexes and omit Flex storage tiers.

Before calling `execute_code`, `search_datadog_sdk`, or `analyze_datadog_logs`, load the matching Datadog skill (`datadog/code-exec` or `datadog/ddsql`). Pass JavaScript in `search_datadog_sdk`'s `code` parameter to inspect `catalog.operations`, and import `{ client, v1, v2 } from "@datadog/datadog-api-client"` with `client.createConfiguration()` in `execute_code`.

## Keycard code

Unless the task names a revision, read Keycard code at `origin/HEAD` in its checkout under `~/projects`, after `git fetch`; clone it there if it's missing. To explain what a service did, read the commit it ran at the time, from the SHA in Datadog's `git.commit.sha` or `version` tag.

## Linear issues

Before making a branch or PR in a Keycard repo, find the Linear issue assigned to me that covers the task, unless I said to work without one. Ask me when none or several match, or when you can't reach Linear. Name the branch with the issue's `gitBranchName` and put its key in the PR title; Linear's GitHub integration links the PR and moves the status.

Keep Linear text free of meeting or Slack-thread references, and create approved issues or project text in Linear directly. When auditing my Linear work, also run `list_projects` (`member=me`, keeping projects I lead even when empty) and `get_notifications` (`projectAddedAsLead`), and list unassigned or other people's tickets in one line without proposing edits (except closing a departed teammate's verified-done ticket).

## Devin PRs

Keycard's `require-review` ruleset won't let me approve my own PR, but I can approve and merge one Devin opens. Ronin (Devin in Slack DM `D0CJ4F2D8TH`) is an internal agent, not a person, so it is exempt from the Communication drafting rule. For a trivial or docs-only change I asked you to make, send the task to Ronin with the `ronin` skill instead of opening the PR yourself, unless I say otherwise. The prompt must stand alone: repo, files, exact change, reason, checks to run, and a PR title, with the key of the Linear issue that covers the change if there is one, citing shared sources only.

## Dependencies

When proposing a dependency, say where it's already used in Keycard's GitHub orgs (keycardai, keycardlabs). Propose its latest release unless you name a concrete reason not to.

## pnpm release age

When my 7-day pnpm release age blocks `pnpm install --frozen-lockfile` in a Keycard repo and `pnpm-lock.yaml` matches the freshly fetched remote default branch, rerun it with `--config.minimumReleaseAge=1440`. That lockfile already passed review and CI, which enforces pnpm's 1-day default. Ask before lowering the release age for any other lockfile.

## Delegation

The lead owns requirements, integration, verification, decisions, and commits. The lead does serial work itself and delegates only independent, bounded units that can run in parallel, such as separate components or `subagent_explore` research. Isolate concurrent writers in worktrees.

Brief subagents with the goal, constraints, done-criteria, and the narrowest verification commands that cover the change. User corrections update every active brief. Collect diffs, test output, and artifact paths; prose is a claim, not evidence. Review every delegated diff before it lands.

Model and effort are session settings, and subagent profiles set their own model. Do not route per task. After rejected work, decide whether the failure concerns intent, implementation, or evidence and correct the brief; more compute does not repair a misunderstood task.

## Acceptance

Define the intended outcome, scope, and acceptance evidence before substantial delegation. When direction is uncertain, gate the plan with a fresh `subagent_general` before expensive implementation. Skip independent review for trivial, low-risk changes when direct inspection and relevant checks establish correctness. Changes to behavior, security, permissions, or data handling still require it.

Reviews are fresh-context, adversarial, and independent of the implementer. With a Claude lead, use `riffingonsoftware:reviewer`, a GPT subagent that runs checks but never edits; if it reports denied commands, resume it in the foreground. Otherwise, or when it is not loaded (cloud sessions load no plugin subagents), review the diff in a fresh pass against the brief and name the same-family fallback in the review summary and final response. Require evidence, locations, impact, and remedies; no findings is valid.

The lead owns the verdict. Resolve material objections or explain their rejection. Model approval never substitutes for required tests, device checks, deployment evidence, or measured outcomes.

## Surfaces

Desktop runs the local agent with subagents, including plugin subagents, and skills from `~/.agents/skills/` and plugins. Permission mode is `smart`; ask rather than widening permissions to avoid prompts.

Cloud runs on an isolated VM. Plugin subagents and hooks do not load there, and `~/.agents/skills/` is absent; personal skills come from the `agent-skills` and `bro` plugins. Repositories add their own `AGENTS.md`, `.devin/`, and `.agents/skills/`.
