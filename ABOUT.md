## Inspiration
Most rework isn't bad code. Two people read the same ticket and quietly picture different
behaviour, and nobody finds out until the code is built. Example mapping and planning poker
help in meetings, but nothing in Jira catches the disagreement where it starts: on the ticket.

Coding agents make this sharper. A person who is unsure asks the product owner. An agent reads the
ticket literally and builds. Research on underspecified tasks found agents "proceed with incomplete
understanding", and that targeted clarifying questions were the main fix (Ambig-SWE, ICLR 2026).
Jira now lets you assign work to agents like teammates, so the ticket is the spec.

## What it does
1. **Ask.** Readback's Rovo agent reads the work item and its linked context. If two people could
   reasonably expect different behaviour, it asks one concrete question ("A shopper uses the store
   owner's banner discount link. Who, if anyone, earns referral points?"). It quotes the exact line
   that prompted the question and drafts what each likely answer would build. Clear tickets
   ("Rename Submit to Save") get no question.
2. **Answer privately.** Invited teammates answer in the Readback panel on the work item. Nobody sees
   anyone else's answer before the reveal, and this is enforced on the server.
3. **Reveal.** Answers appear side by side, each with *what would get built*, plus a
   "Different expectations" or "Same answer" badge.
4. **Resolve.** The team edits a drafted acceptance criterion and presses **Save to Jira**. It lands
   on the ticket as a comment that includes the answers given before agreement, saved exactly once.
   If they need more input, **Still undecided** marks the ticket `decision-pending`.

### Agents get a seat too
People and coding agents take part the same way, through four MCP tools:
- **The agent as reviewer.** Tick "Also ask your coding agent". The agent answers the same question
  from the ticket alone, sealed like everyone else, and its card appears in the reveal beside the
  people's. You see what it would have built before it writes a line.
- **The agent as asker.** An agent that finds a ticket ambiguous calls `ask-team` instead of
  guessing. The panel shows "Coding agent asked this instead of guessing".
- **The agent reads the decision.** `get-status` returns the agreed criterion, or tells the agent
  not to build the ambiguous part yet.
People stay in charge: only a person picks reviewers, reveals answers and saves the decision.

On our test site a real coding agent, reading "retry failed payments three times", said it would
retry hard declines too. One teammate agreed and one did not. The team saved "hard declines fail
immediately", and the agent then read that rule back word for word.

## How we built it
- **Forge:** a UI Kit `jira:issuePanel`, resolver functions and Forge KVS storage. Each answer is
  its own record, so simultaneous answers never overwrite each other.
- **Rovo:** a `rovo:agent` with a strict prompt (one neutral question, verbatim evidence, skip clear
  tickets) and a `save-review-draft` action. The work item and the user come from the deterministic
  Forge context, never from model-supplied input.
- **MCP:** a `rovo:mcp` module exposing `get-status`, `ask-team`, `answer-question` and
  `pick-outcome`, with `app.rovo` metadata. Tools run as the connected user with that user's Jira
  permissions. An agent's answer is cut at any leaked markup and kept card-sized. `SKILL.md` tells
  Claude Code, Cursor or Copilot when to call each tool.
- **Runs on Atlassian:** no external egress; answers stay in Forge storage.
- **Privacy and correctness** sit in a pure, unit-tested module: per-viewer projection, answer
  locking, explicit reveal, a Jira edit-permission check before saving, and idempotent save (a
  short create-only lock plus a hidden comment property, so a retry never duplicates the criterion).
- **Atlassian Design System** components and tokens, so it looks native in light and dark mode.

## Challenges
- Making "private until reveal" true on the server, not just hidden in the UI.
- Saving exactly once under double clicks, two teammates saving at once, and retries after
  partial failure.
- Rovo agents triggered by Jira Automation can't run write actions, so drafting happens from
  Rovo chat on the work item.

## Accomplishments
- A complete flow on a real Jira site with two real accounts and a real coding agent: question,
  three sealed answers, reveal, saved acceptance criterion, and the agent reading it back.
- 21 unit tests on the privacy rules, including that an agent never sees an answer before the reveal.

## What we learned
The valuable moment isn't the AI's answer. It's showing a team that they didn't agree. The AI's
job is to find the right question and stay quiet when the ticket is already clear.

## What's next
- Flag a new ticket that contradicts a decision the team already saved.
- "This requirement changed": reopen a saved review when the ticket is edited.

## Try it
- Fastest path: open any Jira work item, open Readback, click **Try a sample question**. No Rovo needed.
- With Rovo: open Ask Rovo on a work item, pick the Readback agent, and ask it to review the work item.
- With a coding agent: a site admin enables the app's tools, then add the remote MCP server and the open skill file: https://github.com/chirag9899/readback-skill
