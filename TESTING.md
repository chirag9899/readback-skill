# Readback for Jira: testing instructions for judges

Readback needs no configuration. Everything below runs on a standard Jira site.

## 1. Install
Open the installation link (provided in the submission form), choose your Jira site and approve.
Scopes: read and write Jira work items (to read the ticket and post the decision comment), app storage.

## 2. Two-minute test (no Rovo needed)
1. Open any Jira work item.
2. Click the apps button under the title and choose **Readback**.
3. Click **Try a sample question**.
4. Under "Who should answer privately?" pick yourself and one other user, then **Ask 2 reviewers**.
5. Type an answer and **Submit answer**, then pick the outcome it matches.
6. As the other user (a second browser), open the same work item → Readback and answer.
   Note that you cannot see the first answer.
7. Either user clicks **Reveal answers**. The answers appear side by side.
8. Pick what should happen, edit the criterion if you like, and click **Save to Jira**.
   The decision is posted as a comment on the work item.

With only one account: pick yourself, tick **Also ask your coding agent**, and follow section 4.

## 3. With Rovo
1. On a work item, open **Ask Rovo** and switch the agent to **Readback**.
2. Ask: "Review this work item for one consequential ambiguity."
3. Confirm the "Save review draft" action, then open the Readback panel.
A clear ticket (for example "Rename the Submit button to Save") gets no question.

Good test ticket: summary "Add a discount link to the store banner", description "Shoppers who use
it get 10% off their first order. Note: we already run a referrals program where store owners earn
points when someone joins through their link."

## 4. With a coding agent (MCP)
1. A site admin turns the tools on: Atlassian Administration → your site → Site settings →
   Connected apps → Readback for Jira → **Enable tools**.
2. In an MCP client (for example a coding agent's settings), add the remote server
   `https://mcp.atlassian.com/forge/4de1ecae-3a00-4456-ada0-93738231dc0e` and sign in to the site.
3. Optional: give the agent `agent-skill/SKILL.md`.
4. Ask the agent: "Start work on <work item key>. Use the Readback tools and ask the team if the
   ticket can be read two ways." It calls `get-status`, then `ask-team`.
5. For the agent's own seat: start a review with **Also ask your coding agent** ticked, then ask the
   agent to answer the open Readback question. Its card appears in the reveal.
6. After **Save to Jira**, ask the agent what was decided. `get-status` returns the saved criterion.

## Notes
- Answers are private until the reveal. This is enforced on the server.
- Saving needs edit permission on the work item. Answering does not.
- Readback stores account IDs and answers in Forge storage only. Nothing leaves Atlassian.
