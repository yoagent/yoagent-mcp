# YoAgent Mail — MCP server

<img src="assets/logo-400.png" alt="YoAgent" width="64" align="right">

Email inboxes your AI agent runs: receive, search, reply and send on your own domain or yoagent.email, with signed
webhooks and tools for sign-up tests (`wait_for_message`, `extract_codes`, `extract_links`).

YoAgent is a hosted service. This repository holds only how to connect to it (the client configs, the Cursor plugin
and the logo); the server itself is not in it.

- **Server:** `https://api.yoagent.dev/mcp/mail` (Streamable HTTP)
- **Sign-in:** OAuth in the browser — the first sign-in creates a free account, no key to copy; or an API key in the
  header `Authorization: Bearer <api key>` (dashboard → **API keys → Create key**)
- **Official MCP Registry:** `dev.yoagent/mail`
- **Docs:** https://docs.yoagent.dev/start/quickstart-mcp · **Tools:** https://docs.yoagent.dev/reference/mcp-tools
- **Website:** https://yoagent.dev · **Privacy:** https://yoagent.dev/privacy · **Support:** support@yoagent.dev

The Free plan is enough to connect.

## Connect

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "yoagent": {
      "url": "https://api.yoagent.dev/mcp/mail"
    }
  }
}
```

With an API key, add `"headers": { "Authorization": "Bearer <api key>" }` next to `url`.

### Cline

In Cline's **MCP Servers → Remote Servers**, add `https://api.yoagent.dev/mcp/mail` with **Streamable HTTP**, then
click **Authenticate**. Or in `cline_mcp_settings.json`:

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

With an API key, add `"headers": { "Authorization": "Bearer <api key>" }`.

### Claude Code

```bash
claude mcp add --transport http yoagent https://api.yoagent.dev/mcp/mail && claude mcp login yoagent
```

### Codex

```bash
codex mcp add yoagent --url https://api.yoagent.dev/mcp/mail
```

### VS Code

```bash
code --add-mcp '{"name":"yoagent","type":"http","url":"https://api.yoagent.dev/mcp/mail"}'
```

### Claude and ChatGPT

Add a custom connector (Claude) or a developer-mode app (ChatGPT) with the URL `https://api.yoagent.dev/mcp/mail`:
[step by step](https://docs.yoagent.dev/start/quickstart-mcp).

### Other clients

Any client that connects to a remote HTTP MCP server works: the URL `https://api.yoagent.dev/mcp/mail`, and an API key
in `Authorization: Bearer <api key>` if it has no OAuth.

## A first test

Ask your agent: *"Create a YoAgent inbox, sign up on my staging site with it, wait for the confirmation email and open
its link."* It uses `create_inbox`, `wait_for_message` and `extract_links`.

## Feedback

Everything here is public: do not paste email contents, addresses, API keys or tokens.

- **A bug:** [open an issue](https://github.com/yoagent/yoagent-mcp/issues/new?template=bug.yml).
- **An idea or a question:** [Discussions](https://github.com/yoagent/yoagent-mcp/discussions).
- **Anything private** (your account or your mail): [yoagent.dev/contact](https://yoagent.dev/contact#private).

## License

The files in this repository: MIT. The YoAgent service: [Terms of Service](https://yoagent.dev/terms).
