# Changelog

Notable changes to shared-chrome-mcp. Versions follow
[Semantic Versioning](https://semver.org/): the interface is `install.sh`, its
`CHROME_MCP_*` and `MCP_VERSION` variables, and the behavior the README and
`docs/` describe.
Each release lists the `chrome-devtools-mcp` version it was tested with.

## [Unreleased]

- Pin `chrome-devtools-mcp` 1.17.0 (was 1.16.0).
- `install.sh --uninstall` also ends the shared Chrome's helper processes left
  behind once Chrome exits (renderers could keep running for many seconds), so
  "quit the shared Chrome" means none of its processes are left.

## [1.1.0]

Tested with `chrome-devtools-mcp` 1.16.0.

- `install.sh` refuses `MCP_VERSION` below 1.14.0.
- New tabs are kept in the background by `chrome-devtools-mcp` itself
  (`--backgroundNewPages`), so `new_page` no longer accepts a `background`
  argument.
- `install.sh --uninstall` waits (up to 10s) for the shared Chrome to exit
  before reporting it quit.

## [1.0.3]

Tested with `chrome-devtools-mcp` 1.16.0.

- Pin `chrome-devtools-mcp` 1.16.0 (was 1.15.0).

## [1.0.2]

Tested with `chrome-devtools-mcp` 1.15.0.

- Pin `chrome-devtools-mcp` 1.15.0 (was 1.14.0).

## [1.0.1]

Tested with `chrome-devtools-mcp` 1.14.0.

- Pin `chrome-devtools-mcp` 1.14.0 (was 1.9.0).

## [1.0.0]

Tested with `chrome-devtools-mcp` 1.9.0.

First release.

- Every agent session on a Mac shares one Chrome through the Chrome DevTools
  MCP, with a dedicated profile so logins persist. Works with any MCP client:
  `install.sh` registers it with Claude Code, and docs/clients.md gives the
  registration for Codex, Gemini CLI and Cursor.
- Installs to `~/.local/share/shared-chrome-mcp/` (moved from
  `~/.claude/chrome-mcp/`, which `install.sh` migrates). `CHROME_MCP_*`
  overrides are saved in `config.env` there, so every client finds the same
  Chrome.
- Chrome opens only on a session's first browser tool call, and stays in the
  background: launching it and tool calls never bring it to the front.
- Concurrent sessions launch Chrome once, and it outlives the session that
  launched it.
- With Claude Code, `install.sh` also hides the chrome-devtools plugin's own
  MCP server; `install.sh --uninstall` restores the config as it was.
- Test suite: raw MCP sessions, sandboxed install/uninstall, and real
  `claude -p` sessions.

[Unreleased]: https://github.com/nhall/shared-chrome-mcp/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/nhall/shared-chrome-mcp/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/nhall/shared-chrome-mcp/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/nhall/shared-chrome-mcp/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/nhall/shared-chrome-mcp/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nhall/shared-chrome-mcp/releases/tag/v1.0.0
