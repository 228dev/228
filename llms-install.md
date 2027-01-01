# Install the 228.dev MCP server

228.dev is a remote MCP server. Nothing runs locally, and no API key or environment variable is needed.

1. Add a remote server named `228` with the Streamable HTTP address `https://mcp.228.dev`. For Cline, add this to `cline_mcp_settings.json`:

   ```json
   {
     "mcpServers": {
       "228": {
         "type": "streamableHttp",
         "url": "https://mcp.228.dev"
       }
     }
   }
   ```

2. Sign in when the client asks, with an email address and the six-digit code sent to it.
3. To check the connection, search for "tab bar" with `search_catalog`.
4. Before installing, use `quote_items` for one exact version or `open_folder` for a saved folder. Confirm versions, framework and total with the user. For paid installs, pass the matching `quoteId` within 15 minutes. Requote and ask again if it changes or expires.
