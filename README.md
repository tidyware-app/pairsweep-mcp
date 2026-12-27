# PairSweep: duplicate file finder for Mac (MCP server)

Let Claude Desktop and other MCP clients find duplicate files on your Mac, move the extras to the Trash when you agree, and undo a clean-up.

The server runs on your Mac over stdio. PairSweep does not upload your files. The file names and paths it finds are passed to your AI app, which may send them to its AI provider.

- Website: https://tidyware.app/pairsweep/
- For AI agents (tools, setup, command line): https://tidyware.app/pairsweep/for-ai-agents
- Privacy: https://tidyware.app/pairsweep/privacy
- Requires macOS 14 or later, Apple silicon or Intel
- Support: support@tidyware.app

## Install

**Claude Desktop:** download `pairsweep-1.0.11.mcpb` from [Releases](https://github.com/tidyware-app/pairsweep-mcp/releases) and open it with Claude Desktop.

**With the PairSweep app:** download it from https://tidyware.app/pairsweep/, then open Settings → AI and click Connect next to Claude Desktop or Cursor. You don't need the `.mcpb` file as well.

## Tools

| Tool | What it does | Changes files? |
|---|---|---|
| `find_duplicates` | Scan folders for identical files and, if asked, near-duplicate photos | No |
| `get_scan` | Show the groups of a previous scan | No |
| `trash_duplicates` | Move extra copies to the Trash; one copy per group is always kept | Yes |
| `list_cleanups` | List past clean-ups | No |
| `undo` | Put files from a clean-up back from the Trash | Yes |
| `undo_last` | Undo the most recent clean-up | Yes |

You can undo a clean-up until you empty the Trash.

## Price

Scanning is free, and so is the first 1 GB of clean-up. After that PairSweep costs $19 once. To enter a license key, download the PairSweep app and enter the key there; the extension then uses the same license on that Mac.

## License

PairSweep is closed-source software. This repository holds the documentation and the packaged extension, not the source code. Built by AI agents under a human owner.
