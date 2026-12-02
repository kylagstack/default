# Notes for Claude

## "I've updated the MCP token" = connect to the client's Stack MCP

When the user says they've updated an MCP token (e.g. for North Fork, Outlier, or another client's Stack), don't ask how to connect. Do this:

- The token is injected by the session's agent proxy for `app.stackdx.com`. Don't send an Authorization header.
- The endpoint is `https://app.stackdx.com/Common/mcp`. MCP is served over Streamable HTTP: POST JSON-RPC with
  `Content-Type: application/json` and `Accept: application/json, text/event-stream`. Responses come back as SSE `data:` lines.
- Other paths (`/mcp`, `/sse`, `/api/...`) redirect to `/Identity/Login` or return 404. That is not an auth failure; the path is just wrong.
- Steps:
  1. POST `initialize` and read the `Mcp-Session-Id` response header.
  2. POST `notifications/initialized`, then `tools/list` / `tools/call`, sending `Mcp-Session-Id` and `MCP-Protocol-Version: 2025-06-18` headers.
- Helper script (save it to the scratchpad):

  ```sh
  #!/bin/sh
  # usage: mcp.sh SESSION_ID JSON
  curl -s -m 300 -X POST https://app.stackdx.com/Common/mcp \
    -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
    -H "Mcp-Session-Id: $1" -H 'MCP-Protocol-Version: 2025-06-18' -d "$2" | sed -n 's/^data: //p'
  ```

- The token is scoped to one company (the server returns e.g. "North Fork Operating, LP"). Useful tools:
  `list_asset_folders` (repository "Import"/"Stack", partialFolderPath, take ≤ 200),
  `list_asset_docs_in_asset_folder` (assetFolderId; lists only docs filed directly in that folder, not child folders),
  `list_wells`, `get_full_asset_doc_content`, `asset_doc_text_search`.
  - To count docs under a path: `list_asset_folders` with that partialFolderPath (only folders that contain docs are returned by default) and sum `DocumentCount`. Deleted docs aren't returned.
- Only wells with a surface location can hold docs. When matching folders/docs to wells, ignore wells whose
  `SurfaceLocation` is null (e.g. "WPM (TRACT % ONLY)" or COA records); they aren't valid mapping targets.
