# MailSlurp Email QA for GitHub Copilot

Check an email template before merging a change, or read the results of a previous check. This plugin includes workflows for rendering an email across clients and testing where a copy of the message lands.

## Install and connect

In a terminal running GitHub Copilot CLI, install the plugin from its GitHub repository:

```sh
copilot plugin install mailslurp/mailslurp-claude-plugin:plugins/mailslurp-email-qa
```

Start a new Copilot session, open `/mcp`, select **MailSlurp**, and authenticate in the browser. In VS Code, install the plugin through the Agent Plugins interface when available. Use the MCP server picker for your active chat harness to start MailSlurp and authenticate there. [MailSlurp setup for Copilot CLI and VS Code](https://www.mailslurp.com/docs/mcp/#connect-copilot).

A MailSlurp account is required. Sign in to the workspace that owns the test and grant only the permissions the workflow needs. Feature availability and usage depend on the workspace plan. Reviewing placement results for some older runs can also use allowance. The plugin uses browser OAuth and includes no API keys. The server runs on MailSlurp's infrastructure.

## Try it

- **Email rendering** — "Review this existing MailSlurp render run and flag missing screenshots, clipping, or unreadable text. Use read-only access."
- **Inbox placement** — "Prepare one MailSlurp seed list for our password reset email. I will send the email separately. Stop after returning the seed addresses."

The workflows keep screenshot evidence, placement observations, pending providers, and failed checks distinct. A placement test uses the sender and message you provide. It does not predict placement for every recipient or future send. [Rendering documentation](https://www.mailslurp.com/docs/device-previews/) · [Inbox placement documentation](https://www.mailslurp.com/docs/inbox-placement/)

Maintained by MailSlurp and distributed under the repository's MIT license.
