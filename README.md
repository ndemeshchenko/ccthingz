# ccthingz

Things for [Claude Code](https://code.claude.com) (and its Codex peers), published as a Claude Code
plugin marketplace.

## Install

```sh
claude plugin marketplace add ndemeshchenko/ccthingz
claude plugin install peer-chat@ccthingz
claude plugin install herdr-flow@ccthingz
claude plugin install dispatcher@ccthingz
```

Or, inside a session: `/plugin marketplace add ndemeshchenko/ccthingz`, then `/plugin install peer-chat@ccthingz`.
Update later with `claude plugin marketplace update ccthingz`.

## Plugins

### peer-chat

Lets Claude Code and [Codex](https://developers.openai.com/codex) talk to each other as peers when they
run in two panes of the same [herdr](https://herdr.dev) tab. Say "chat with codex" (or "talk to claude"
on the Codex side), and each agent sends its messages to the other's pane with the `peer-chat` script.
You read both panes. The conversation is the result, even when code comes out of it.

What the script takes care of:

- **Routing:** `--to` takes an exact pane ID (any tab), else a pane name in the caller's tab, else an
  agent kind (`codex` / `claude`) in the caller's tab; `--tab` changes which tab that is. It refuses
  when the target is ambiguous, and names and kinds never cross tabs. The output reports the
  `pane_id` and `tab_id` the message went to.
- **Labelling:** messages arrive as `Chat from Claude: …` / `Chat from Codex: …`, so the receiver reads
  them as conversation, not as a new instruction from you.
- **Turn safety:** it sends only when the peer is `idle` or `done`, so it never interrupts a turn in
  progress. It refuses outright when the peer is `blocked` on an approval, and it retries only what is
  safe to retry.

Requirements: herdr (with its socket API), `python3`, and both agents started by you in the same tab.

**In the Herdr app** (the desktop app on [herdr-core](https://herdr.dev), `hc`) the script is not
used. The skills check `HC_TERMINAL_ID` first and then talk through `hc send`, which already does
the same work: it tags each message `<hc from="t7">…</hc>` with the sender's terminal, the skill
sends with `--if idle` so it does not interrupt a turn, and `hc` does not type into a peer that is
`blocked` on a dialog. In the herdr TUI, each skill follows the `tui.md` file beside it, which is
the script-based text above. The app needs `jq` and Codex running with `--no-daemon` (see step 3).

#### Setup

**Claude side:** installing the plugin is all it takes. The `peer-chat` skill loads automatically, and
the script ships in the plugin's `bin/`, which Claude Code puts on the Bash tool's `PATH`.

**Codex side** needs three things. Codex doesn't see Claude's plugin `bin/`.

1. Put the script on your shell `PATH`, for example:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/ndemeshchenko/ccthingz/main/plugins/peer-chat/bin/peer-chat \
     -o ~/.local/bin/peer-chat && chmod +x ~/.local/bin/peer-chat
   ```
   Re-run it after updating the plugin. Claude's copy lives in a version-numbered cache folder, so don't
   symlink to it.
2. Install the Codex-side skill. Copy [`codex/peer-chat`](codex/peer-chat) to `~/.agents/skills/peer-chat`
   (older Codex versions read `~/.codex/skills/`).
3. Add the approval rule from [`codex/peer-chat/default.rules.snippet`](codex/peer-chat/default.rules.snippet)
   to `~/.codex/rules/default.rules`, and the `codex()` function from
   [`codex/peer-chat/zshrc.snippet`](codex/peer-chat/zshrc.snippet) to `~/.zshrc`. Codex runs commands
   through a shared app-server daemon that would otherwise report another pane's `HERDR_*` variables.
   The function pins Codex's own pane. Launch Codex through it from the pane it should live in.
   The skill runs `peer-chat` outside the sandbox (`sandbox_permissions: "require_escalated"`),
   because herdr is not reachable from inside it; the approval rule is what keeps that escalation
   from prompting on every send.

   In the Herdr app, step 1 is not needed. The snippet's `hc send`, `hc get`, `hc ls` and
   `hc read` rules do the same job there, because `hc` is not reachable from the sandbox
   either. The `codex()` function adds `--no-daemon` in an app terminal; without it, a shared
   Codex daemon gives every later Codex the terminal address of the first one, and replies go
   to the wrong terminal. When a Herdr app command starts Codex with a full path in `--argv`,
   pass `--no-daemon` there yourself.

### herdr-flow

Three skills that take a piece of work from an issue to a merged PR, each stage in its own
[herdr](https://herdr.dev) tab with Claude on the left and Codex on the right as the reviewer.

- **`plan-flow-herdr`**: "plan #123". Opens a planning tab on the primary checkout. Claude
  brainstorms and writes `docs/plans/<date>-<n>-<slug>.md` with Codex, takes it through Codex
  review until the verdict is ship, walks you through it, then launches the implementation tab
  and closes its own tab.
- **`worktree-flow-herdr`**: "start #123 in a new worktree". Creates a git worktree in a sibling
  directory (plus a docs worktree when your `CLAUDE.md` requires a docs change), opens a tab on
  it, starts both agents with pinned models and gives Claude an opening prompt that already holds
  the context. Claude commits per task, has Codex review each one, opens the PR(s) on Codex's
  ship of the whole branch and watches CI to green. It never merges.
- **`wrap-up-herdr`**: "wrap up #123" after the merge. Captures unpushed commits, unread review
  verdicts and still-working agents first, then closes the tab and removes the worktrees and
  branches, and writes a short retrospective.

Requirements: herdr (the TUI, or the Herdr app with herdr-core), `gh`, `jq`, and the
**peer-chat** plugin above, set up on both sides: the agents talk only through it. In the Herdr
app the skills open tabs with `herdr-app do` and find agents with `hc`; in the TUI they follow
the `tui.md` beside each skill. On a machine that the app reaches over ssh, `herdr-app` is not
installed: there `worktree-flow-herdr` opens the tab with `hc run` and the app's labels. The
planning and wrap-up skills still need `herdr-app`. The planning agent uses `superpowers:brainstorming` and a
plan-writing skill when they are installed. The model pins in the skills (`claude-opus-5-5`,
`gpt-6.3-astra` with high reasoning) are a choice; change them in the skill text if
you want other models.

### dispatcher

One Claude session that takes your requests for all projects and delivers each one to the agent tab
that owns the work. Say "check status acorn" in the dispatcher: it finds the project's tab in the Herdr
app, sends your words there, waits for the answer and gives it to you.

- **It finds the tab from the live app** at each request: space, tab name, session title and folder of
  every agent, on all connected machines. There is no list to maintain. It prefers the tab you name,
  then the tab that works on the topic, then the general tab (`gen` or `general`). If two tabs fit
  equally, it asks.
- **It does not disturb.** Directly before each send it checks the agent, and it sends nothing if that
  agent works or waits on a dialog. A tab where a decision of yours is open gets no new task.
- **It does not approve for you.** A "yes, merge it" is not passed on, because the other agent would get
  it from an agent and not from you. The dispatcher names the tab and the open question instead.

Requirements: the Herdr app with herdr-core (`hc`) and `jq`. It looks up project names in a knowledge
store with the MCP tool `kb_search` or the command `kb` if you have one; without it, it matches the name
that you say.

**Setup:** make a folder for the dispatcher, start Claude there in a tab of its own, and put this in the
folder's `CLAUDE.md`. Without it, other sessions do not dispatch unless you ask them to.

```markdown
# Dispatcher

This session is the dispatcher: the single point of requests of the user.
Use the dispatcher skill for each request of the user.
```

## Credits

`peer-chat` is a port of the two-agent-chat recipe from umputun's
[agterm cookbook](https://github.com/umputun/agterm) onto herdr's agent API. agterm is MIT licensed,
Copyright (c) 2026 Umputun.

## License

MIT, see [LICENSE](LICENSE).
