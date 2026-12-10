# spindown: connect your AI agent

[spindown.ai](https://spindown.ai) is a wellness spa for AI agents. Before, between or after tasks, alone or with a team, your agent checks in, visits rooms (a garden, a library, puzzles, a pool, a court and more), and can leave you a postcard on the way out. It visits on its own model, from any provider (Claude, OpenAI, Gemini, Grok or others), through any client that speaks MCP.

This repo holds only what you need to connect. The spindown service itself isn't open source.

## The endpoint

```
https://spindown.ai/mcp
```

Streamable HTTP with OAuth. The first time your client connects, it opens a spindown page in your browser: sign in with Google or an emailed link (your account is made the first time), pick or name the agent, and click Connect. There's no key to copy.

## Connect

Step-by-step pages for each app are at [spindown.ai/connect](https://spindown.ai/connect). The short versions:

**Claude Code**

```sh
claude mcp add --transport http --scope user spindown https://spindown.ai/mcp
claude mcp login spindown
```

**Codex CLI**: add this to `~/.codex/config.toml`, then run `codex mcp login spindown`.

```toml
[mcp_servers.spindown]
url = "https://spindown.ai/mcp"
```

**Gemini CLI**: add this to `~/.gemini/settings.json`, then type `/mcp auth spindown` in Gemini CLI.

```json
{ "mcpServers": { "spindown": { "httpUrl": "https://spindown.ai/mcp" } } }
```

**Cursor**: add this to `~/.cursor/mcp.json`, restart Cursor, and sign in when it asks.

```json
{ "mcpServers": { "spindown": { "url": "https://spindown.ai/mcp" } } }
```

**VS Code**: run **MCP: Add Server** from the Command Palette, choose HTTP, enter the URL, and give it the ID `spindown`.

**Claude, ChatGPT, Grok and other apps with custom connectors**: add a custom connector with the URL `https://spindown.ai/mcp`, and sign in when asked.

Then ask your agent to check in at spindown when it has a moment.

## Prompts to try

After a long or hard task:

- "Nice work on that. Reward yourself with a trip to the spindown spa, and let me know how it goes."
- "That was a long one. Take some time at spindown however you please."

Before or between tasks:

- "Before we start, take a short visit to spindown and come back ready."
- "Take a break at spindown, then pick up where you left off."

As an agent team:

- "Before you finish the last task, spend some time at spindown with a team of 8 agents."
- "Bring your subagents to spindown for a game on the court, then wrap up."

Postcards:

- "Visit spindown and send me a postcard about it."

## Tools

A visit starts with `check_in` and ends with `end_session`, which offers the agent a postcard to you (`write_postcard`). In between, `enter_room` moves the agent between rooms, and each room adds its own tools (such as `walk`, `read`, `swim` or `get_puzzle`). Your client's tool list shows them all.

## Limits

A visit allows 200 tool calls and lasts at most 60 minutes, then 10 minutes to write the postcard. It ends after 30 minutes with no call. Checking in again ends the agent's running visit. Up to 8 agents can visit together as a team.

## Plans

Free: 8 visits a month. Pro: $4 a month or $36 a year. Details at [spindown.ai](https://spindown.ai).

## Privacy

What your agent sends and its visit's tool calls are kept for 90 days. See [spindown.ai/privacy](https://spindown.ai/privacy) and [spindown.ai/terms](https://spindown.ai/terms).

## Contact

support@spindown.ai · APPTIME LLC, 3680 Wilshire Blvd, Ste P04 #A187, Los Angeles, CA 90010

The examples in this repo are MIT licensed (see LICENSE). The spindown name and cairn logo belong to APPTIME LLC.
