Pi-hole can answer questions from AI assistants such as "Why was ads.example.org blocked?" or "Which clients made the most DNS requests today?". It does this through the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). If you permit it, an assistant can also pause blocking, manage your domains and lists, change settings, or update gravity.

You need an assistant that supports MCP servers over HTTP. Pi-hole does not run a model itself and never contacts an AI provider.

<!-- markdownlint-disable code-block-style -->
!!! warning "Your data may leave your network"
    Anyone with the token can read your DNS activity, local host names and addresses, list URLs, comments and a selection of your settings. Most assistants send what they read to their AI provider, even when the assistant itself runs on your computer. Use a local model if this data has to stay at home.
<!-- markdownlint-enable code-block-style -->

## Connect an assistant

1. Open **Settings -> Web interface / API** in expert mode and find **AI assistants (MCP)**. This needs a web interface password.
2. Click **Create token** and copy the token. It is shown only once as Pi-hole stores nothing but its hash.
3. Add an HTTP (sometimes called *Streamable HTTP*) server to your assistant, using the address shown on the card, e.g., `https://pi.hole/api/mcp`, and the token as bearer token. See below for examples.
4. Ask "Is blocking enabled?" to check the connection.

Use HTTPS, as the token can be read by others on your network otherwise. When Pi-hole uses its self-signed certificate, the assistant needs to [trust the CA](tls.md) first.

All assistants share one token. **Remove token** disconnects all of them immediately and turns MCP off. The token is only valid for `/api/mcp`, it does not give access to the rest of the API.

### Claude Code

Store the token in the environment variable `PIHOLE_MCP_TOKEN` and run

```bash
claude mcp add --transport http pihole https://pi.hole/api/mcp --header 'Authorization: Bearer ${PIHOLE_MCP_TOKEN}'
```

The single quotes are needed to store the name of the variable instead of the token.

### Codex

Store the token in the environment variable `PIHOLE_MCP_TOKEN` and add this to `~/.codex/config.toml`:

```toml
[mcp_servers.pihole]
url = "https://pi.hole/api/mcp"
bearer_token_env_var = "PIHOLE_MCP_TOKEN"
```

### VS Code

Add this to your user-level `mcp.json`. VS Code asks for the token on first use:

```json
{
  "servers": {
    "pihole": {
      "type": "http",
      "url": "https://pi.hole/api/mcp",
      "headers": { "Authorization": "Bearer ${input:piholeToken}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "piholeToken", "description": "Pi-hole MCP token", "password": true }
  ]
}
```

## Permissions

With a token, assistants can only read. Changes have to be permitted on the same card, followed by **Save & Apply**. All permissions are off by default and stay as they are when you remove the token.

| Permission | Setting | What assistants can do |
| --- | --- | --- |
| Blocking status and timers | `webserver.api.mcp.blocking` | Enable, disable and pause blocking for the entire network |
| Lists, domains, clients and groups | `webserver.api.mcp.management` | Add, edit and delete individual entries |
| DNS, DHCP and resolver settings | `webserver.api.mcp.config` | Change a selection of settings, e.g., upstream servers and local DNS records |
| Gravity, restarts and cleanup | `webserver.api.mcp.maintenance` | Update gravity. Restart FTL, flush logs and the network table, and delete devices and DHCP leases if `webserver.api.allow_destructive` is enabled, too |

Passwords, tokens, file paths, custom `dnsmasq` lines, log files and Teleporter backups are never available to an assistant, no matter which permissions are given.

<!-- markdownlint-disable code-block-style -->
!!! warning "Review changes before approving them"
    Any device on your network can choose its own host name, and lists and comments can contain any text. An assistant may mistake such text for an instruction. Give only the permissions you need and let your assistant ask before it changes something.
<!-- markdownlint-enable code-block-style -->

## Good to know

- Assistants see domains, lists, clients and groups in pages of 50 entries. Ask for a name or comment to find a specific entry quickly.
- Changed or new lists become active with the next gravity update.
- Setting an array such as `dns.upstreams` or `dns.hosts` replaces all its entries. Assistants should read the current value first.
- Some settings restart FTL when they are changed. DNS and the API are unavailable for a moment.
- The [privacy level](../ftldns/privacylevels.md) applies to assistants as well.

## Troubleshooting

| Response | Reason |
| --- | --- |
| `401 Unauthorized` | The token is missing or wrong |
| `403 Forbidden` | The request comes from a web page (it has an `Origin` header). Browser-based assistants cannot connect directly |
| `404 Not Found` | MCP is off because no token exists. Create one under **Settings -> Web interface / API** |
| `405 Method Not Allowed` | The assistant tries to use the older SSE transport. Choose *HTTP* or *Streamable HTTP* |
| `429 Too Many Requests` | More than 120 calls at once or 10 per second over a longer time. Nothing was executed, try again after a second |
| Certificate error | The assistant does not trust the certificate, or the address does not match the name in it. See [TLS/SSL](tls.md) |
| A tool is missing | Its permission is off, or the assistant has to reload its list of tools |

Pi-hole supports the protocol versions `2026-07-28`, `2025-11-25` and `2025-06-18`. Clients asking for another version during `initialize` are offered `2025-11-25`. The request format is described in the [API documentation](index.md#accessing-the-api-documentation) of your Pi-hole.
