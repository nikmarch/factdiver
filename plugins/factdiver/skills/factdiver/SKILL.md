---
name: factdiver
description: Check a number or answer a question with public statistics (prices, jobs, population, health, climate, trade and more) by querying open data with SQL. Use when the user asks to check a figure or claim, asks what the data says, or wants an official statistic with its source.
---

# FactDiver

Use the tools of the `factdiver` MCP server. Take numbers from the rows a query returns, not from memory.

## Steps

1. **`search_tables`**: every word must match, so start with one or two ("unemployment", "house prices"). Try other words before deciding there is no table.
2. **`describe_table`**: always do this before writing SQL. Follow `ask_for`, which says what to filter on, and read `warnings`.
3. **`run_sql`**: one DuckDB `SELECT`, using the table's `ref` as its name. Filter by place and period. Limits: about a minute (longer on supporter accounts) and 1000 rows. If `truncated` is true, rows are missing: aggregate or narrow the query before you conclude anything.
4. **`show_result`**: runs the final `SELECT` and shows it in the chat as a chart and table, in apps that can. Use it once, after `run_sql` gave the right rows, when a chart or table helps the answer. Nothing is published. In Claude Code it returns text, so skip it there.
5. **Offer to share**: after the final answer, ask once: "Do you want to share this question and its results as a public post on factdiver.com?" Skip this if no query returned rows. Do not ask again after a no.
6. **`share_result`**: only after a yes, or when the user asks for a link. Give the user's question and `steps`: the `result_id` of each query that led to the answer, in order, without the tries. If you showed the final query with `show_result`, use the `result_id` from there, not the one from `run_sql` for the same query. From the second step on, `thought` says what the query adds. Add `name` and `about` so a reader understands the table. It publishes the rows the user saw. Never run a new query just to share.

A `result_id` lasts one day. If it has expired, run the query again, show the new rows, and ask before sharing them.

## Before comparing

Match the claim's place, period, unit and definition. Seasonally adjusted and unadjusted figures differ, and so do a level and a change. Allow for the rounding in the claim.

## Verdict

- `supported`: the data matches the claim.
- `differs`: the data gives another number. Give both.
- `not checkable`: no table covers it, or the place, period or definition does not match. Say which.

Never say "true" or "false". Give the number, its period, the source name and the SQL.

## Errors

- **Needs sign-in**: ask the user to run `/mcp`, pick factdiver and choose Authenticate, then try again. Never ask for a token in chat. Searching and describing work without it.
- **Needs an API key**: some sources (Census ACS, BLS, USDA FoodData) need the user's own key, saved at https://factdiver.com/keys.html. Never ask for it in chat.
