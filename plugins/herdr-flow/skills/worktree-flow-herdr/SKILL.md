---
name: worktree-flow-herdr
description: Use when the user says "start working on that in a new worktree", "that issue in a new worktree", "spin up a worktree for this", or otherwise asks to begin work on an issue or plan in an isolated checkout - creates a git worktree in a sibling directory, opens a new herdr tab on it, starts Claude in the left pane and Codex in the right, and hands Claude the opening prompt. Works in the Herdr app (HC_TERMINAL_ID set) and the herdr TUI (HERDR_ENV=1).
---

# Worktree flow (herdr)

Take a thing to work on — an issue, a plan file, a PR — and stand up an isolated
workspace for it: its own git worktree, its own herdr tab, Claude on the left,
Codex on the right for peer review, and Claude already prompted.

The point is that the new tab starts *ready*, not empty. An agent that lands in
a worktree with no context re-derives what you already know.

## Which herdr

```bash
test -n "${HC_TERMINAL_ID:-}"
```

- Set: you run in the Herdr app on herdr-core. Follow this file.
- Not set, and `HERDR_ENV=1`: you run in the herdr TUI. Follow [tui.md](tui.md) instead.
- Neither: say you are not inside herdr and stop.

## Before creating anything: check it doesn't already exist

**This is the step that actually bites.** Long-lived repos accumulate worktrees,
and a stale one for your issue may already be sitting there at an old commit.

```bash
git worktree list
```

If one already covers this issue, **stop and ask**. Do not create a second one
and do not silently reuse the stale one — its branch may predate work that has
since merged, which is exactly the trap. Offer: reuse as-is, rebase it, or
remove and recreate. The user decides.

## Steps

Match the repo's existing worktree naming — read it off `git worktree list`
rather than inventing one. A common shape is `<repo>-<issue-number>`.

```bash
REPO=$(basename "$(git rev-parse --show-toplevel)")
WT="$(dirname "$(git rev-parse --show-toplevel)")/${REPO}-123"   # sibling dir
BRANCH=fix/123-login-timeout

git worktree add -b "$BRANCH" "$WT" main

# When a CLAUDE.md in force requires a companion documentation change, the
# docs worktree is part of this workspace: same number, same tab, same plan,
# torn down together. <docs-repo> is the repository that CLAUDE.md names.
DOCS="$(dirname "$(git rev-parse --show-toplevel)")/<docs-repo>"
git -C "$DOCS" worktree list                       # a stale one bites here too
git -C "$DOCS" worktree add -b docs/123-login-timeout "${DOCS}-123" main
```

Branch off whatever the work is actually based on — usually `main`, but check.

Then the tab. One `tab.new` makes the tab in your own space, starts Claude in the
worktree and gives it the opening prompt (`--task` becomes Claude's first prompt, with
no `<hc from>` tag). A split then starts Codex beside it; a split gets the folder of the
pane it splits, so Codex is in the worktree too.

```bash
SPACE=$(hc get "$HC_TERMINAL_ID" | jq -r '.labels["herdr.space"]')
CLAUDE_BIN=$(env which claude); CODEX_BIN=$(env which codex)   # real paths, not shell functions

# Keep focus where the user is until the end.
CREATED=$(herdr-app do tab.new --space "$SPACE" --folder "$WT" --name "#123" --focus false \
  --argv "$(jq -cn --arg b "$CLAUDE_BIN" '[$b,"--model","claude-opus-5-5"]')" \
  --task "$(cat <<'PROMPT'
You are working on issue #123 in a dedicated worktree on branch
fix/123-login-timeout.

Read the issue first: gh issue view 123

<the specific opening instruction — see below>
PROMPT
)")
TAB=$(jq -r .tab <<<"$CREATED")
CLAUDE=$(jq -r .terminal <<<"$CREATED")      # e.g. t2c
LEFT=$(herdr-app ls | jq -r --arg t "$CLAUDE" '.spaces[].tabs[].terminals[] | select(.terminal==$t) | .pane')

CODEX=$(herdr-app do pane.split --pane "$LEFT" --direction right \
  --argv "$(jq -cn --arg b "$CODEX_BIN" '[$b,"--no-daemon","-m","gpt-6.3-astra","-c","model_reasoning_effort=\"high\""]')" \
  | jq -r .terminal)

herdr-app do tab.select --id "$TAB"          # hand the user the tab
```

- **Full paths in `--argv`.** The app's PATH need not include where `claude` and `codex`
  are installed (for example `~/.local/bin`); a bare name then fails with "No such file
  or directory". `env which` finds the real program, not a shell function.
- **`--no-daemon` for Codex.** The app does not add it to a full-path argv. Without it,
  Codex's commands can carry another terminal's address, and its peer-chat replies go
  to the wrong place.
- **The models are pinned on purpose** and are part of this flow: Claude on Opus 5.5,
  Codex on gpt-6.3-astra with high reasoning. Do not drop the flags because the user's
  default config happens to match today: a changed default would silently change what
  reviews the code.
- **Use the app, not `hc run`.** A terminal you start with `hc run` is your child and
  ends when your session ends. Terminals from `herdr-app do` have no parent.
- The opening prompt is in Claude's process arguments: no secrets in it.
- **Tab name with a letter or `#`.** `herdr-app do` reads `123` as a number and drops
  it (the tab gets its position number); `#123` works.
- There are no agent names in the app. An agent is its terminal address (`$CLAUDE`,
  `$CODEX`).

## The opening prompt is the deliverable

Everything above is plumbing. The prompt is what makes the new tab useful, so
put the context in it that the fresh agent cannot cheaply rediscover:

- **What to read first** — the issue, and the plan file by path if one exists
- **Where the work is defined** — "follow `docs/plans/<file>.md`, tasks 1-3"
- **Constraints already settled** — decisions made, approaches ruled out and why
- **The peer** — "Codex is in the right pane of this tab; talk to it only through the
  peer-chat skill." Name the skill, nothing more about mechanics: the skill finds the
  peer and carries the rest. A prompt that improvises a raw `hc send` or a `/tmp` file
  drop gets a reviewer that cannot reply.
- **The review handshake** — a review is a round trip, and the agent's half
  is to stop. After committing a task it sends Codex the diff range and the
  ask, and that send is the last action of its turn: it ends the turn and
  starts nothing until the reply arrives. An agent that goes on to the next
  task, a test run or "reading ahead" gets the reply in the middle of other
  work, and reports a task as reviewed when the review has not happened. On
  the reply it fixes, commits, re-sends, ends again, until Codex says ship
  for that task. If no reply comes the panes sit idle and the user asks; that
  is cheaper than an unreviewed task. Write this as a rule in the prompt:
  "each review request ends your turn; do nothing until the reply"
- **How it finishes** — "commit per task; after the last task have Codex
  review the whole branch; on its ship, push, open the PR(s) (docs PR first,
  product PR linking it), watch CI until green and fix a red check on the
  branch without asking, then send the ready-for-merge notice if your team
  uses one (a chat post, for example); never merge". A finished branch should
  not sit waiting for a word to become a PR; the merge is the one gate left
- **The documentation worktree** — when one was created above: its path and
  branch, which pages this issue touches or the reason it touches none, and
  that the docs change is a task of the plan like any other: committed there,
  reviewed by the same peer, built strict, done before the stop point above.
  Once PRs are authorized, the docs PR opens first and the product PR links it
- **No reporting back** — the agent does not message the coordinator's terminal
  on its own: no progress notes, no "task done", no questions fired at the tab
  that launched it. The user reads both panes, and the coordinator reads the
  tab (`hc ls --json --label herdr.tab=<tab>`, `hc read <terminal> --lines 0`) when it
  wants to know where things are. The only message the agent sends to the
  coordinator is the answer to a question the coordinator asked it directly,
  and it answers the way that message says. Write this into the prompt as a
  rule; do not write a "report to t11" line, which turns the coordinator into
  a second user and interrupts whatever it is doing

Do not paste an essay. Point at files; the agent can read.

## Common mistakes

| Mistake | Consequence |
|---|---|
| Not running `git worktree list` first | A stale worktree for that issue already exists at an old commit |
| Bare `claude` or `codex` in `--argv` | The start fails: the app does not find them on its PATH |
| Codex without `--no-daemon` | Its peer-chat replies can carry another terminal's address |
| Starting the agents with `hc run` | They are your children and end with your session |
| `--focus true`, or `tab.select` before the end | User is yanked between tabs mid-setup |
| Starting the agents without the model flags | Whatever the user's default config says runs the issue; the flow pins Opus 5.5 and gpt-6.3-astra high |
| Sending the prompt with `hc send` after the start | A send to a booting agent can be dropped, and it arrives tagged as a message from you; `--task` does neither |
| A prompt that just says "work on #123" | Agent re-derives context you already had |
| "Use Codex to review" without naming peer-chat | Agent improvises a raw `hc send`; the reply never reaches it, or arrives as two words |
| Leaving the docs worktree for the agent to create later | It becomes a separate job that never starts; create it beside the product worktree |
| A "report progress to t11" line in the prompt | The agent interrupts the coordinator's turn with status it did not ask for; the coordinator reads the tab instead and asks directly when it needs something |
| No "each review request ends your turn" rule in the prompt | The agent asks for a review and keeps working; the reply lands mid-task, and the task is reported as reviewed when it was not |
| "Do not open a PR without asking" in the prompt | The finished branch waits for someone to notice; in this flow the agent opens the PR on Codex's ship, watches CI to green and sends the ready-for-merge notice |

## Cleanup

When the branch is merged, the worktree is not automatically removed. The
`wrap-up-herdr` skill captures unpushed commits, unread review files and
still-working agents *before* deleting, then tears down and writes the
retrospective. The bare minimum, only after those checks:

```bash
herdr-app do tab.close --id "$TAB" --confirmed true
git worktree remove "$WT"
git branch -d "$BRANCH"
# -d refuses after a squash merge, or when the current branch is not main. Use -D only
# after `git log main.."$BRANCH"` shows no commit that is not on main or in the merged PR.
```
