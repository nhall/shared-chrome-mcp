# Agent guide: shared-chrome-mcp

This repo makes every agent session on a Mac (Claude Code, Codex, Gemini CLI,
Cursor, any MCP client) share one Chrome through the Chrome DevTools MCP.
`README.md` is the short user guide; `docs/` holds the details: what
`install.sh` changes (`docs/install.md`), other clients (`docs/clients.md`),
the design (`docs/how-it-works.md`), troubleshooting, and the tests
(`docs/development.md`).

## Rules

- **Touch only the shared Chrome**: the process `shared_chrome_pids` in
  `bin/common.sh` finds. Any other Chrome (the user's own, or one an old plugin
  server launched) belongs to someone else, so report it and ask before acting
  on it.
- **Change config through `install.sh`**, which backs up and merges
  `~/.claude.json` and `~/.claude/settings.json`. If a change truly needs a hand
  edit, read the file first and merge into it, keeping everything else as it was.
  Register other clients as `docs/clients.md` says, with the client's own
  `mcp add` command where it has one.
- **Change behavior here, in this repo.** The plugin's cache
  (`~/.claude/plugins/cache/`) is rewritten by every plugin update, so leave it
  untouched.
- **In the shared Chrome, work in tabs you open** (`new_page`) and close them when
  done; other sessions are using the same browser.

## Installing for a user

1. **Show the user what will change**: the "What `install.sh` changes" table in
   `docs/install.md`. Continue once they agree.
2. **Run `./install.sh`** from the repo root (re-running is safe). If its
   preflight stops on something missing, tell the user what it is and how to get
   it, and ask before installing system packages yourself. Done when it prints
   "installed. Next:". It registers with Claude Code if `claude` is on PATH.
   For any other client the user runs, register it as `docs/clients.md` says,
   after showing them that change too.
3. **Verify with `./test/all.sh`** with the shared Chrome closed: the output shows
   `chrome already running: false`. If it's running, ask the user before quitting
   it. Done when every tier in the summary shows PASS and it exits 0.
4. **Tell the user** to restart their open agent sessions, and to log into
   the sites they test once in the shared Chrome (its Dock icon brings it
   forward).

## Changing this repo

These invariants are the point of the project. Each has a test that goes red
when it breaks:

- Chrome opens only on a session's first browser tool call.
- Chrome stays in the background: launching it and every tool call leave the
  user's front app in front.
- All sessions share one Chrome, launched once even when sessions call at once,
  and it outlives the session that launched it.
- Uninstall puts the user's config back the way it was before the first install.

1. **After every change**, run `./install.sh`, then `./test/all.sh`, with the
   shared Chrome closed. `all.sh` refuses to run while the installed copy differs
   from the repo.
2. **When you add behavior**, add the check that would go red without it to the
   matching tier ("Tests" in `docs/development.md`).
3. **Before committing**, run `./test/all.sh --e2e`. Commit only when it exits 0.
4. **Update the docs in the same change** when behavior changes. Point at
   sections, files and commands; line numbers go stale. Keep `README.md` short:
   what it is, install, what users must know, uninstall, and links. Details go
   in `docs/`. It's public, so no test status or to-do notes.
5. **Add a line under "Unreleased" in `CHANGELOG.md`** for anything a user
   would notice: behavior, install, config, or the pinned `MCP_VERSION`.

## Updating upstream

When changing the pinned `MCP_VERSION` (the default in `install.sh` and the
versions in `docs/install.md`), follow "Changing this repo", and also:

1. **Check for overlaps with the relay.** Read upstream's
   [release notes](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases)
   for every version since the old pin, looking for anything that now does what
   the relay's tool table (`TOOLS` in `bin/lazy-launch.cjs`) or the launch
   script (`bin/ensure-chrome.sh`) does. If something does, open an issue to
   hand that job to upstream; don't fold it into the version update.
2. **Add the CHANGELOG line**: "Pin `chrome-devtools-mcp` X.Y.Z (was A.B.C)."

## Releasing

Only when the user asks for a release, on `main` after `./test/all.sh --e2e`
passes:

1. In `CHANGELOG.md`, rename "Unreleased" to the new version, add the
   `chrome-devtools-mcp` version it was tested with, and start a new empty
   "Unreleased" above it. Update the compare links at the bottom.
2. Commit, tag `vX.Y.Z`, push the tag, and create the GitHub release with that
   version's changelog section as its notes
   (`gh release create vX.Y.Z --notes-file <file>`).

## Uninstalling

Before running `./install.sh --uninstall`, tell the user it quits the shared
Chrome. It keeps the Chrome profile (their logins); delete the profile folder
only once the user confirms.

## When something fails

Install, a test, or a tool call ("Shared Chrome is unavailable: …"): see
`docs/troubleshooting.md`.
