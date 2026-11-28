<img src="brand/wordmark.png" alt="Readback for Jira" width="420">

# Readback skill for coding agents

A skill file that teaches a coding agent (Claude Code, Cursor, Copilot or any MCP client) to use
[Readback for Jira](https://developer.atlassian.com/platform/forge/): check what the team agreed
before building a Jira work item, ask the team when a ticket can be read two ways, and answer from
its own sealed seat when the team asks it.

## Use it
1. Install Readback for Jira on your site, and have a site admin turn its tools on:
   Atlassian Administration → your site → Site settings → Connected apps → Readback for Jira → Enable tools.
2. Add the remote MCP server to your client and sign in:
   `https://mcp.atlassian.com/forge/4de1ecae-3a00-4456-ada0-93738231dc0e`
3. Give your agent [`SKILL.md`](SKILL.md) (for Claude Code: put it in `.claude/skills/readback/SKILL.md`).

## Tools
| Tool | What it does |
|---|---|
| `get-status` | Returns the agreed acceptance criterion, or says a question is still open |
| `ask-team` | Saves one neutral question for the team instead of guessing |
| `answer-question` | The agent's own sealed answer, hidden until the reveal |
| `pick-outcome` | Says which listed outcome that answer means |

People stay in charge: only a person picks reviewers, reveals answers and saves the decision.

## License
MIT
