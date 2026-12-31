# Dropped Domains from ICANN Zone Files MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-zone-file-dropped-domains/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-zone-file-dropped-domains) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-zone-file-dropped-domains%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-zone-file-dropped-domains&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-zone-file-dropped-domains)](https://www.npmjs.com/package/@mambalabsdev/mcp-zone-file-dropped-domains) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-zone-file-dropped-domains)](https://www.npmjs.com/package/@mambalabsdev/mcp-zone-file-dropped-domains) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-zone-file-dropped-domains)](https://github.com/mambalabsdev/mcp-zone-file-dropped-domains/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-zone-file-dropped-domains) <a href="https://serverdex.io/server/com-mambabuilt-mcp-zone-file-dropped-domains?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Zone File Dropped Domains: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-zone-file-dropped-domains-11dc44a9/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-zone-file-dropped-domains-11dc44a9)


An MCP server for the Mamba Labs Dropped Domains from ICANN Zone Files actor on Apify. Daily dropped domains from ICANN zone files, on your own CZDS account.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give TLDs and your ICANN CZDS sign in. The actor downloads each approved zone file, reads the registered names, and compares them with the snapshot your previous run saved in your own Apify store. It returns one row per name that left the zone, and per new name on request. Each domain row carries the name without its TLD, its length, and hyphen, digit, and IDN flags. The first run of a zone saves the snapshot and returns no domain rows. CZDS allows one download per zone per 24 hours, and the actor enforces it.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-zone-file-dropped-domains": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-zone-file-dropped-domains"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `find_dropped_domains` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Which .xyz domains dropped since yesterday?"
- "List new .online registrations from today's zone file."
- "Watch .shop and .store for dropped domains every day."

## Tool

`find_dropped_domains`. One tool. Example arguments:

```json
{
  "tlds": [
    "xyz"
  ]
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `tlds` | array | no | Top level domains to watch, without the dot, one per line: for example xyz, online, shop. Your ICANN account must be approved for each one in CZDS (czds.icann.org). .com and .net are not in CZDS. |
| `czds_username` | string | no | The email of your own ICANN account, the one you use at czds.icann.org. Used only to sign in to CZDS for this run; never stored or logged. |
| `czds_password` | string | no | The password of that ICANN account. Used only to sign in to CZDS for this run; never stored or logged. |
| `zone_file_urls` | array | no | Optional. https URLs of zone files you are licensed to use and host yourself, gzip or plain text, one zone per file. Use this for a zone you get outside CZDS. Each URL keeps its own snapshot. |
| `include_new_registrations` | boolean | no | yes: also return the names that joined the zone since the previous snapshot, as new_domain rows. Default no. |
| `max_domains_per_zone` | number | no | At most this many dropped names (and, with new registrations on, this many new names) returned per zone per run. Default 100000, up to 1000000. The zone_status row gives the full counts. |
| `state_key` | string | no | Optional. A name for the snapshot memory, so two schedules on the same account keep separate snapshots. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `dropped-domain`, one dropped domain | $0.0015 | $0.001425 | $0.00135 | $0.001275 |
| `new-domain`, one new domain (only when you ask for new registrations) | $0.0015 | $0.001425 | $0.00135 | $0.001275 |
| `zone-read`, one started 10 MB of zone file read | $0.03 | $0.0285 | $0.027 | $0.0255 |
| `apify-actor-start`, per run start | $0.01 | $0.01 | $0.01 | $0.01 |

A missing or refused ICANN sign in, a TLD the account is not approved for, a second download inside 24 hours, a zone with no change, summary rows, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/zone-file-dropped-domains](https://apify.com/mambalabs/zone-file-dropped-domains)

## License

MIT. See [LICENSE](LICENSE).
