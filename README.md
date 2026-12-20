# Customer Impact Radar: agent skill

An open-source skill that teaches a coding agent (Claude Code, Cursor or any MCP client) how to use the MCP tools of **Customer Impact Radar**, an Atlassian Forge app built for Codegeist 2026.

Customer Impact Radar shows, for each Jira bug, which customers it hurts: their tier, their SLA breaches, how soon they renew, and an explainable impact score from 0 to 100. Its two read-only MCP tools are:

- `get-bug-impact`: the impact of one bug, with the affected customers and their linked requests.
- `rank-bugs`: the bugs that hurt customers most this week or this month.

## Use it

1. Install Customer Impact Radar on your Atlassian site.
2. As a site admin, enable the app's tools: *Atlassian Administration > Apps > Sites > Connected apps > Customer Impact Radar > Tools*.
3. Add the MCP server `https://mcp.atlassian.com/forge/832c24e0-788d-4392-b25c-92bb850c34a8` to your agent and sign in with your Atlassian account.
4. Copy the [`customer-impact-radar`](customer-impact-radar/SKILL.md) folder into your agent's skills folder (for Claude Code: `.claude/skills/`).

Then ask: "Which bugs hurt our customers most this week?"

## License

[MIT](LICENSE)
