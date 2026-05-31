# Hermes Agent on GitHub Codespaces

Run [Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research in a cloud VM — no local install, no credit card needed.

## Getting started

1. Push this repo to GitHub
2. Open with **Codespaces** (green `<> Code` button → **Codespaces** tab → **Create codespace on main**)
3. Wait for the post-create script to install Hermes (~2 min)
4. In the terminal: `hermes setup` (or `hermes setup --portal` for Nous Portal subscription)
5. Start chatting: `hermes`

## What you get

- 60 free hours/month on 2-core / 4GB RAM VM
- Persistent home directory (survives restarts)
- Ports 8642 (API) and 9119 (Dashboard) auto-forwarded
- Full TUI terminal interface

## Useful commands

| Command | Description |
|---------|-------------|
| `hermes` | Start the TUI chat |
| `hermes setup` | Setup wizard |
| `hermes model` | Change provider/model |
| `hermes gateway` | Start messaging gateway |
| `hermes doctor` | Diagnostics |

## Notes

- Codespaces auto-stop after 30 min of inactivity (configurable)
- Data persists in home directory across sessions
- For always-on use, migrate to a VPS later
