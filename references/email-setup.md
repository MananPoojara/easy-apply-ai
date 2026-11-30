# Email access and setup

Use this guide during job-search setup when the user wants email applications or reply tracking, or whenever a mailbox connection is missing or fails. Check which host, provider, and mailbox the user wants to use. Reuse a working connection and check which actions it supports, since some connectors can search or draft but cannot send or attach files.

## Mailbox preflight

Check the tools exposed to this session, even if the user has previously connected their account. Determine which mailbox the user wants to use if there is more than one candidate. Use a read-only identity or mailbox operation, then search for a recent application or known employer. Inspect the tool list for sending, drafting, and local file attachment support without sending a test message. An empty search that succeeds against the intended account is a valid connection check.

| What you observe | What to do |
| --- | --- |
| Gmail or Outlook tools are missing | Enable the official plugin or connector in the current host if available. When the host loads changes at startup, resume in a fresh session. If the plugin is installed on another client or workspace, check access in this session. |
| Sign-in required or expired authorization | Reconnect the same mailbox through the provider or run the host’s documented OAuth sign-in command. Verify mailbox search again afterward. |
| Tool requires an account or `link_id` argument | Select the intended account from the current connector’s advertised accounts and pass its runtime ID to the tool. Retry the read-only check before asking the user to reconnect. Keep account IDs out of shared files. |
| Wrong account | Ask the user to select the intended account in the provider flow and repeat the read-only check. |
| Search works, but send or attachments are unavailable | Use the connection for replies and deduplication. Use an authorized official form or prepare the email for the user to send with the résumé attached. Never send a bare application when the employer requires the résumé. |
| Access denied or temporarily unavailable | Report the specific error. Check the provider’s scopes or workspace policy for access denials. For transient errors or rate limits, reuse the existing connection and retry when permitted. Continue research and other verified channels. |

Record what actually passed in the private handoff, including the account and whether search, send or attachments are available. Treat send and attachment capabilities inferred from the tool list as available actions, not proof of a delivery. Preserve existing credentials and let the user finish OAuth.

## Codex CLI

1. In an interactive Codex session, run `/plugins`. Find and install or enable **Gmail**, or **Outlook Email** if available in your marketplace. If setup is exposed to the agent and authorized, the agent can initiate it. The user completes the account authorization in the provider’s flow.
2. Open a fresh Codex session after installation. Ask it to use the mail plugin and run the mailbox preflight. Check that the correct Codex account and workspace are active if the plugin is missing or unavailable.
3. If `/plugins` is absent on your build, check the installed version and your host’s feature availability. Use a supported Codex desktop connection or the MCP fallback below when the current session cannot load the official plugin.

[Codex CLI plugin installation](https://learn.chatgpt.com/docs/plugins)

## Codex desktop or ChatGPT

1. Open **Plugins** or **Settings → Plugins**. Search for **Gmail** or **Outlook Email**.
2. Install the plugin if prompted, then select **Connect**. If the host provides a setup action and the user has authorized setup, use it and hand off at sign-in.
3. Have the user sign in to the provider account they use for applications and review the requested access in the provider's authorization screen.
4. In a Codex task view with **Sources → Use plugins**, select the installed plugin. If it does not appear, check the surface and workspace settings. A workspace administrator may need to enable the plugin or approve the account domain.

[OpenAI plugin guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Connecting app accounts](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)

## Claude Code

1. Sign in to Claude with the account you use in Claude Code and open [Claude connectors](https://claude.ai/customize/connectors).
2. Select Gmail or Microsoft 365 if available. Complete provider authorization for the intended mailbox.
3. In Claude Code, run `/mcp` and check that the account connector is available.

Claude Code loads claude.ai connectors for supported Claude subscription logins. If you use an API key or a third-party model provider, check the MCP option below. Anthropic-hosted Gmail and Microsoft 365 connectors require authorization through claude.ai. Adding their URLs locally does not enable local OAuth.

[Claude Code account connectors](https://code.claude.com/docs/en/mcp#use-mcp-servers-from-claudeai)

## Fallback for clients without a suitable built-in connector

Check for an existing mail MCP in the active client. For example, use `codex mcp list` or `claude mcp list`. If none fits, identify a provider-supported or trusted MCP server. Tell the user who maintains it, where mailbox data is processed, and which read, draft, send, or modify permissions it requests. Use the least access the connector supports for the work requested.

When the user authorizes setup and the host permits it, run the verified server's documented configuration commands. For a remote HTTP server that supports the host's OAuth flow, these are the command shapes. Replace `VERIFIED_SERVER_URL` with the vendor's documented MCP endpoint.

```bash
# Codex CLI
codex mcp add job-mail --url VERIFIED_SERVER_URL
codex mcp login job-mail  # if the add step didn't already complete OAuth
codex mcp list

# Claude Code, for a separately hosted MCP server
claude mcp add --transport http job-mail VERIFIED_SERVER_URL
claude mcp list
```

In Claude Code, use `/mcp` to open the server's authentication flow if prompted. In either host, let the user sign in directly through the provider. Keep local mailbox configuration and credentials out of shared repos and never ask for passwords, tokens, or one-time codes in chat. If you cannot run setup, give the user the exact next step for their host and continue work that can proceed without email.

[Codex MCP configuration](https://developers.openai.com/codex/mcp) · [Claude Code MCP installation](https://code.claude.com/docs/en/mcp#installing-mcp-servers)

Repeat the mailbox preflight from the same session that will run the campaign. Authorization to connect a mailbox is separate from authorization to send application mail or change mailbox contents.
