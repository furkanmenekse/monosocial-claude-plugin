# MonoSocial for Claude Code

Claude Code plugin that connects Claude to [MonoSocial](https://social.monomotions.com)
over its remote MCP endpoint (`https://social.monomotions.com/mcp`, OAuth 2.1 with PKCE).

## Install

```bash
claude plugin marketplace add furkanmenekse/monosocial-claude-plugin
claude plugin install monosocial@monomotions
```

In the Claude desktop app, open the Code tab, then **+ → Plugins → Add marketplace**
with `furkanmenekse/monosocial-claude-plugin`, and install **monosocial**.

## Connect

Run `/mcp`, select **monosocial** and sign in to MonoSocial. Only agency Owners and
Admins can connect; other team members see an access error. The connection follows
your MonoSocial browser session for up to eight hours; reconnect from `/mcp` after that.
The OAuth callback is `http://localhost:47821/callback`, so that port must be free.

The plugin contains no credentials. Revoke access by signing out of MonoSocial.

## Safety

Claude must confirm the brand name and every destination account before it schedules
or publishes, and MonoSocial refuses any mismatch. Delivery stages distinguish saved,
scheduled, queued and processing posts from provider-confirmed `published` ones.
