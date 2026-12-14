# MCP Auth Reload Fix

## Problem
MCP server caches TickTick client globally. If you authenticate separately (via `python ticktick_rest_api.py --auth`), the running MCP server doesn't pick up the new token - requires restart and loses context.

## Plan
- [x] Add `reload_auth` tool to MCP server that clears cached client
- [x] Test the fix

## Implementation
Add one simple MCP tool that:
1. Clears the global `_client` variable
2. Forces next API call to reload token from `.ticktick-token.json`

## Review

**Change made:** Added `reload_auth()` tool to `ticktick_mcp_server.py:304-322`

**How it works:**
- Sets `_client = None` to clear the cached client
- Calls `get_client()` which reloads token from disk
- Returns success/error message

**Usage:** After authenticating in terminal with `python ticktick_rest_api.py --auth`, call the `reload_auth` tool from Claude to pick up the new token without restarting.
