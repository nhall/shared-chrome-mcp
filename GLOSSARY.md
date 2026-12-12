# shared-chrome-mcp

Lets every agent session on a Mac drive one Chrome, with one set of logins,
through the Chrome DevTools MCP.

## Language

**Shared Chrome**:
The one Chrome that every session drives, with its own profile kept apart from
the user's everyday Chrome.
_Avoid_: the browser, managed Chrome, our Chrome

**Wrapper**:
What each MCP client registers in place of upstream: the layer that adds the
shared Chrome to upstream's tools.
_Avoid_: shim, plugin, launcher

**Relay**:
The part of the wrapper that sits between a session and upstream, passing MCP
messages through and adjusting only what upstream can't do itself.
_Avoid_: proxy, middleware, lazy launcher

**Upstream**:
chrome-devtools-mcp, the Chrome DevTools MCP server that the wrapper pins and
runs unchanged.
_Avoid_: the MCP, DevTools MCP, the server
