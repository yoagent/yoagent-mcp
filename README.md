# YoAgent — email inboxes and forms for AI agents

<img src="assets/logo-400.png" alt="YoAgent" width="64" align="right">

Email inboxes your AI agent runs: receive, search, reply and send on your own domain or yoagent.email, with signed
webhooks and tools for sign-up tests (`wait_for_message`, `extract_codes`, `extract_links`). And forms for your site:
your agent builds and publishes them and reads what people sent, on the same MCP server.

YoAgent is a hosted service. This repository holds only how to connect to it (the client configs, the Cursor plugin
and the logo); the server itself is not in it.

[Connect](#connect) · [Forms](#forms) · [Docs](https://docs.yoagent.dev) ·
[npm](https://www.npmjs.com/package/yoagent) · [Feedback](#feedback)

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

## Forms

A form builder: make a form, put it on your site or send its link, and read what people answered. For contact and
support forms, surveys, sign-ups, bug reports. Twelve field types, several pages, spam protection. The Free plan has 3
forms and 100 submissions a month.

1. **Build** the form in the [dashboard](https://dashboard.yoagent.dev) (**Forms → New form**), or ask your agent:
   *"Make a contact form with an email and a message, and publish it."* It uses `create_form` and `publish_form`.
2. **Choose how it looks** in the **Theme** tab: eight ready themes, then your own colors, borders, background, logo and
   pictures.
3. **Publish** it and share its link, `https://forms.yoagent.dev/f/<key>`, or put it on your site with the code
   below. In the **Share** tab you choose how it stands there: in the page, in a popup, in a side panel, or opened by a
   tab at the side of the page or a round button in its corner.
4. **Read the answers** in the dashboard, as CSV, in one of your YoAgent inboxes, or let your agent read them with
   `list_submissions` and `get_submission`.

`<key>` in the code is the last part of the form's link. Step by step:
[Build a form](https://docs.yoagent.dev/forms/build-a-form).

### HTML

```html
<!-- The form as you chose in the Share tab; change it there, your page stays the same -->
<div data-yoagent-embed="<key>"></div>

<!-- Or a button of your own that opens it in a popup -->
<button data-yoagent-popup="<key>">Contact us</button>

<script src="https://forms.yoagent.dev/embed.js" referrerpolicy="no-referrer" async></script>
```

### JavaScript

```bash
npm install yoagent
```

```js
import { createPopup } from "yoagent/forms";

const popup = createPopup("<key>", {
  prefill: { email: "ada@example.com" },
  onSubmit: ({ submissionId }) => console.log("Sent", submissionId),
});
document.querySelector("#contact").addEventListener("click", popup.open);
```

### React

```tsx
import { Embed, PopupButton, Sidetab } from "yoagent/forms/react";

// The form as you chose in the Share tab
<Embed formKey="<key>" />

// Or one way, set in your code
<PopupButton formKey="<key>">Contact us</PopupButton>
<Sidetab formKey="<key>" buttonText="Feedback" />
```

There are `Widget`, `SliderButton` and `Popover` too. Every option, event and method:
[Popup, JavaScript and React](https://docs.yoagent.dev/forms/javascript-and-react).
The package: [yoagent on npm](https://www.npmjs.com/package/yoagent).

## Feedback

Everything here is public: do not paste email contents, addresses, API keys or tokens.

- **A bug:** [open an issue](https://github.com/yoagent/yoagent-mcp/issues/new?template=bug.yml).
- **An idea or a question:** [Discussions](https://github.com/yoagent/yoagent-mcp/discussions).
- **Anything private** (your account or your mail): [yoagent.dev/contact](https://yoagent.dev/contact#private).

## License

The files in this repository: MIT. The YoAgent service: [Terms of Service](https://yoagent.dev/terms).
