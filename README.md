# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=claude-plugin) VPNDetection Claude Plugin

[![version](https://img.shields.io/github/package-json/v/vpndetection-io/claude-plugin?filename=.claude-plugin%2Fplugin.json)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/claude-plugin)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=claude-plugin) plugin for [Claude](https://claude.com).

Ask Claude whether an IP address belongs to a VPN, a residential, datacenter, mobile or public proxy, an ISP proxy, a Tor node, a privacy relay or web gateway, a hosting provider or a CDN; whether a crawler or other bot uses it, and whose; whether it is anycast, or a mobile carrier's or satellite operator's space; whether an SSH, mail or web server or an open DNS resolver answered on it, or a BitTorrent client was seen on it; and look into any of the VPNDetection databases and which ones your organization holds. It works in Claude on the web, desktop and mobile, in Cowork and in Claude Code.

## Getting Started

On claude.ai, in the desktop app or in Cowork, add VPNDetection from [Claude's directory](https://claude.ai/directory/vpndetection) and connect it.

In Claude Code:

```console
/plugin marketplace add vpndetection-io/claude-plugin
/plugin install vpndetection@vpndetection
```

The first time a tool runs, you'll be asked to sign in with your VPNDetection account and pick the API key Claude should use. Claude never sees the key: our MCP server uses it on your behalf, and requests count against that key's plan like any other API call. The database tools need a key with the `db.download` scope, which your organization's `Default` key has. You need a VPNDetection account for this, but no paid plan: on the free plan, a lookup tells you whether the address is a VPN, a Tor node or a privacy relay, whether it is anycast, its reverse DNS name, its country and the network that announces it, on your organization's quota. Past the quota, lookups are refused until it resets, and a paid plan adds the proxy, hosting, bot and other detections.

To disconnect Claude, remove it under Connected applications at [app.vpndetection.io/settings/account/sessions](https://app.vpndetection.io/settings/account/sessions?utm_source=readme&utm_medium=referral&utm_campaign=claude-plugin). Access ends within about a minute.

## What's in it

- The VPNDetection MCP server at `https://mcp.vpndetection.io/mcp`, with seven read-only tools: `lookup_ip`, `lookup_ips`, `my_entitlement`, `list_databases`, `database_metadata`, `database_checksum` and `list_downloads`.
- Four skills that tell Claude how to use them well:
  - `check-ips` checks one address or a list, and reads the result's `coverage` so a field your plan doesn't include is never reported as a "no".
  - `review-traffic` screens a signup, login or order export and keeps each verdict next to the record it came from.
  - `database-files` answers which databases you hold, how big they are, whether your copy is intact and why a download failed.
  - `analyze-database` explains a database's columns and sample rows, and in Claude Code analyzes a downloaded copy.

## Try it

- "Is 45.83.91.1 a VPN?"
- "Here's yesterday's signup export. Which accounts came from proxies or Tor?"
- "Which databases are we licensed for, and how big is the latest VPN build?"

## What it sends

The plugin runs nothing on your machine. Claude sends the IP addresses and database IDs you ask about, and the user agent beside an address in what you share, to `https://mcp.vpndetection.io/mcp`, which calls the VPNDetection API with the key you picked and returns the answer. Each request is logged against that key as any API call is. Our privacy policy is at [vpndetection.io/privacy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=claude-plugin), and questions go to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=claude-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
