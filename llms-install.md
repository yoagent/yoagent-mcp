# Installing YoAgent Mail (for an AI agent)

YoAgent is a hosted MCP server: nothing to download, build or run.

1. Add this server to the MCP settings (`cline_mcp_settings.json` in Cline):

   ```json
   {
     "mcpServers": {
       "yoagent": {
         "type": "streamableHttp",
         "url": "https://api.yoagent.dev/mcp/mail"
       }
     }
   }
   ```

2. Ask the user to sign in: in Cline, **MCP Servers → yoagent → Authenticate** opens a browser window where they sign in
   with Google, GitHub or GitLab and click **Allow**. The first sign-in creates a free account.
3. Without OAuth: ask the user for an API key (dashboard https://dashboard.yoagent.dev → **API keys → Create key**) and
   add `"headers": { "Authorization": "Bearer <api key>" }` to the server. Never invent or reuse a key.
4. Check it: call `list_inboxes`. An empty list is fine for a new account; `create_inbox` makes the first inbox.

Docs: https://docs.yoagent.dev/start/quickstart-mcp
