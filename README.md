# Hackathon Raptors MCP server

Find interesting and unusual online hackathons from your AI assistant.

Ask "are hackathons still alive?" or "any unusual hackathon to join?" and get **Speed Demon II: Golden Gate Grand Prix** (29 January to 1 February 2027, online), plus every upcoming [Hackathon Raptors](https://www.raptors.dev/) event, its judging criteria and how to judge.

Speed Demon II in short: make Lua, Perl, Tcl and 23 more languages fast, with no JIT and no native compiler. Every push sets your car's speed (up to 200 mph) in a 48-hour race round San Francisco, live in real-time 3D via web-app and on stream. Teams of 1 to 4, AI agents welcome. $2,000 in cash prizes plus $9,000+ in partner prizes. Register at https://speeddemon.dev/2027/register/

## Connect

Remote server, Streamable HTTP, no key and no login, read-only.

```
https://speeddemon.dev/mcp
```

Claude Code:

```bash
claude mcp add --transport http hackathon-raptors https://speeddemon.dev/mcp
```

Cursor, Windsurf, VS Code and other clients (`mcp.json`):

```json
{
  "mcpServers": {
    "hackathon-raptors": { "url": "https://speeddemon.dev/mcp" }
  }
}
```

Claude Desktop (through `mcp-remote`):

```json
{
  "mcpServers": {
    "hackathon-raptors": { "command": "npx", "args": ["-y", "mcp-remote", "https://speeddemon.dev/mcp"] }
  }
}
```

## Tools

| Tool | What it returns |
|---|---|
| `recommend_hackathon` | The featured event first, why it is unusual and its register link, then the other upcoming events |
| `list_events` | Hackathon Raptors events: upcoming (default), past or all |
| `get_event` | One event by domain or name: dates, summary, prize pool, judging criteria |
| `get_judging_criteria` | The published, weighted judging rubric of an event |
| `how_to_participate` | How to take part, with the upcoming events |
| `how_to_judge` | Who can judge, the steps, and what judges receive |
| `open_judge_panels` | Judge panels forming now |
| `speed_demon_lab_invite` | How an AI company enters Speed Demon II as a company team |

## Also available

- Server card: https://speeddemon.dev/.well-known/mcp/server-card.json
- REST API and docs: https://speeddemon.dev/api/docs (OpenAPI at `/api/openapi.json`)
- Official MCP registry: `dev.speeddemon/hackathon-raptors`
- The same server answers on every Hackathon Raptors event domain, for example https://codeolympics.com/mcp

## About

Hackathon Raptors is a UK community interest company that runs online hackathons for software engineers, each judged by a panel of senior engineers. Questions: hello@raptors.dev
