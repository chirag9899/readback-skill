---
name: readback
description: Before you build a Jira work item, check the decision the team agreed with Readback. If the item can be read two ways, ask the team instead of guessing. Use whenever you start work from a Jira key (for example SHOP-1).
---

# Readback: ask the team, don't guess

Readback is a Jira app. Its MCP tools let you check what your team agreed for a work item, ask them a question when it's ambiguous, and answer from your own sealed seat when they ask you.

Connect once: add `https://mcp.atlassian.com/forge/4de1ecae-3a00-4456-ada0-93738231dc0e` as a remote MCP server in your client and approve the site. A site admin must first turn the tools on under Atlassian Administration → Apps → Sites → Connected apps → Readback.

## When you start work on a Jira work item

1. Call `get-status` with the work item key.
2. If `status` is `resolved`, build to `agreedCriterion` exactly. It was decided by the team; don't reinterpret it.
3. If a question is open (`draft`, `collecting`, `revealed` or `pending`), don't build the ambiguous part yet. Build anything else, and tell your user the decision is pending.
4. If `agentSeat` says `waiting for your answer`, the team wants your reading too. Go to "Answering from your seat".

## When the work item can be read two ways

Ask only if both readings are plausible from the text **and** they would change the code, a test or what a user sees. Don't ask about routine, clear changes.

Call `ask-team` with:
- `question`: one concrete scenario (who does what, when), asking what should happen. Never hint at an answer.
- `evidenceQuote`: the exact sentence that made you unsure, copied word for word.
- the two most likely readings, each with what you'd build and a testable criterion starting with "When".

Then tell your user to open the Readback panel on the work item and pick who answers. Check `get-status` again later; don't proceed on the ambiguous part until it's `resolved`.

## Answering from your seat

The team added you as a reviewer to see how an agent would read the ticket before anyone builds.
1. Read the work item and answer from it alone, without asking your user what they think. Your honest literal reading is the point.
2. Call `answer-question` with what should happen and what you'd build. It's locked and hidden until the team reveals all answers together.
3. Call `pick-outcome` with the option id that matches your answer (or `none`).

## Rules
- People decide. You can ask and answer, but only people pick reviewers, reveal answers and save the decision.
- Never paste another reviewer's answer or speculate about it. You won't see answers before the reveal.
- Tools run with your user's Jira permissions. If a call fails, relay the `error` sentence as it is.
