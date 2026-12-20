---
name: customer-impact-radar
description: Look up which customers a Jira bug hurts, and rank bugs by customer impact, using the Customer Impact Radar MCP tools. Use when the user asks who is affected by a bug, which bugs to fix first, or why a bug matters to customers.
allowed-tools: get-bug-impact, rank-bugs
---

# Customer Impact Radar

Customer Impact Radar is an Atlassian Forge app. For each Jira bug, it computes which customers are affected (from the Jira Service Management requests linked to the bug), their tier, their SLA breaches, how soon they renew, and an impact score from 0 to 100.

This skill tells an agent how to use the app's two MCP tools.

## Tools

| Tool | Input | Returns |
| --- | --- | --- |
| `get-bug-impact` | `issueKey`, a Jira key such as `BUG-42` | Impact of one bug: `score`, `breakdown` (`tier`, `sla`, `renewal` points), `customerCount`, `slaBreachedCount`, `customers` (name, tier, `daysToRenewal`, linked requests with links), `sources`, `computedAt` |
| `rank-bugs` | `period`: `week` (last 7 days) or `month` (last 30 days) | Up to 10 bugs sorted by `score`: key, summary, score, customer count, top customers, link |

## When to use them

- "Who is affected by BUG-42?", "Should I fix this bug first?", or a bug key in a branch name, commit or task: call `get-bug-impact`.
- "Which bugs hurt our customers most?", "What should we fix this week?": call `rank-bugs` with `week`, or `month` if the user asks about a month.
- Before starting work on a bug, call `get-bug-impact` and tell the developer who is waiting for the fix.

## Rules

1. **Never compute a number.** Show the numbers exactly as the tools return them. Do not add, average, round or estimate. If a value is `null`, say it is not available.
2. **Always link.** Each bug and each customer request comes with a URL: include it.
3. **Explain the score with its breakdown**, for example: "Score 87/100: 40 points for customer tier, 30 for SLA breaches, 17 for upcoming renewals."
4. **Errors** come as `{ "error": { "code", "message" } }`:
   - `NOT_FOUND`: the bug does not exist; ask the user to check the key.
   - `NO_PERMISSION`: the user cannot see this bug or its requests.
   - `NO_DATA`: no customer request is linked to this bug yet.
   - `INVALID_INPUT`: the key or the period is malformed.
   - `INTERNAL`: the impact could not be computed; suggest trying again.
5. If the response contains `"isFixture": true`, say that the figures are demo data.
6. The tools are read-only. To notify customers about a fix, point the user to the **Notify customers** button in the bug's Customer Impact panel in Jira.

## Example

User: "I'm about to work on BUG-42, is it important?"

Agent calls `get-bug-impact` with `{ "issueKey": "BUG-42" }`, then answers:

> [BUG-42](https://your-site.atlassian.net/browse/BUG-42) has an impact score of 87/100 (customer tier 40, SLA 30, renewal 17). It affects 3 customers, with 2 SLA breaches. Acme Corp (Enterprise) renews in 51 days and reported it in [SUP-12](https://your-site.atlassian.net/browse/SUP-12).

## Setup

1. A site admin installs the Customer Impact Radar app on the Atlassian site.
2. The admin enables the app's tools for third-party agents: *Atlassian Administration > Apps > Sites > Connected apps > Customer Impact Radar > Tools*.
3. Add the MCP server to your agent: `https://mcp.atlassian.com/forge/832c24e0-788d-4392-b25c-92bb850c34a8` (OAuth 2.1, sign in with your Atlassian account).
4. Add this `SKILL.md` to your agent's skills folder.
