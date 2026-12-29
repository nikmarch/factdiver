# FactDiver for Claude Code and other agents

**Ask a question. Check a number. See the source.**

Ask Claude a question or give it a number to check. It finds public data, writes the SQL
and runs it. You get the source, the query and the rows.

AI suggests the source and the query, and it can be wrong. You decide what the result
means.

This repository holds the Claude Code plugin: the [FactDiver](https://factdiver.com) MCP
server and a skill that tells Claude how to use it.

## Claude Code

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

## Other MCP clients

The server is `https://api.factdiver.com/mcp` (Streamable HTTP):

```json
{
  "mcpServers": {
    "factdiver": {
      "type": "http",
      "url": "https://api.factdiver.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

## Tools

- `search_tables` finds a table.
- `describe_table` shows its columns and caveats.
- `run_sql` runs one read-only DuckDB `SELECT`.
- `share_result` publishes a question and its SQL as a public post on factdiver.com.

## Changing the plugin

Raise `version` in `plugins/factdiver/.claude-plugin/plugin.json` with every change, or
installed copies do not update.

[Terms](https://factdiver.com/terms) · [Privacy](https://factdiver.com/privacy) · [MIT license](LICENSE)
