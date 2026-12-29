# BrowseFun MCP

Use the [browsefun-discover skill](SKILL.md) to find browser games, search by title, and look up game details on [BrowseFun](https://browsefun.com/). Game listings are available in English, Japanese, and Spanish.

**Availability** — You can download the skill now. The remote MCP service is not yet open for public use. Until it opens, you can [browse the game catalog](https://browsefun.com/games) directly.

## Install the skill

1. Download the [repository ZIP](https://github.com/BrowseFun/browsefun-mcp/archive/refs/heads/main.zip) and extract it.
2. Create a folder named `browsefun-discover` in your client's local skills directory.
3. Copy [SKILL.md](SKILL.md) into that folder. The resulting path should end in `browsefun-discover/SKILL.md`.

The skill provides instructions for your client. BrowseFun hosts the MCP server, so you also need an authorized connection to run the tools.

## Connect when the service opens

1. In a registered MCP client that supports Streamable HTTP and OAuth, add `https://browsefun.com/mcp` as a remote server.
2. Start the client's account linking flow and sign in to BrowseFun in your browser.
3. Grant only `games:read`. Keep passwords, verification codes, and tokens out of chat.

The tools provide read-only access. Anonymous requests and game submissions through MCP are disabled.

## Try a request

| Tool | Example prompt |
| --- | --- |
| `discover_games` | Recommend five puzzle games and link to each BrowseFun listing. |
| `search_games` | Find games with "drift" in the title. |
| `get_game` | Use the slug from the first search result to show me the game details. |

## Troubleshooting

- **401 Unauthorized** — Reconnect through your client and authorize BrowseFun again.
- **429 Too Many Requests** — Wait for the period specified by the `Retry-After` header.
- **503 Service Unavailable** — Pause requests and check service availability later.
