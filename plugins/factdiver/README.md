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

Searching tables needs no account. Running SQL and sharing results need you to sign in:
run `/mcp` in Claude Code, pick factdiver and choose Authenticate. Your browser opens; allow
it and sign in with Google.

Then ask, for example: "Check this number: US unemployment was 4.1% in June 2025."

After an answer Claude asks whether to share it. If you say yes, your question and the
results you saw become a public post on factdiver.com.

[Privacy](https://factdiver.com/privacy)
