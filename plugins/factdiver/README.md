# FactDiver for Claude Code

**Ask a question. Check a number. See the source.**

Ask Claude a question or give it a number to check. It finds public data, writes the SQL
and runs it. You get the source, the query and the rows.

AI suggests the source and the query, and it can be wrong. You decide what the result
means.

The plugin adds the FactDiver MCP server and a skill that tells Claude how to use it.

```sh
claude plugin marketplace add nikmarch/factdiver
claude plugin install factdiver@factdiver
```

Searching tables needs no account. Running SQL and sharing results need a token from
https://factdiver.com/mcp. To set it, run this in Claude Code:

```
/plugin configure factdiver@factdiver
```

Then ask, for example: "Check this number: US unemployment was 4.1% in June 2025."

[Privacy](https://factdiver.com/privacy)
