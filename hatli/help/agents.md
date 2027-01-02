---
permalink: /hatli/help/agents/
---

# Connect an AI agent

AI agents such as Claude, Codex and Cursor can search and read your mail, write drafts and use your calendar through
Hatli, as far as you allow. They never send anything: drafts wait for you in Drafts.

## Connect one

1. Open ⋯ ▸ **Connect an AI agent…** (Settings ▸ AI agents).
2. Under **Connect an agent**, choose yours: Claude Code, Claude Desktop, Codex, Cursor, or Other MCP clients.
3. Copy what Hatli shows, and paste it into your agent's settings. Or paste it into a chat with your agent and ask it
   to connect to Hatli.

Hatli never changes your agent's files itself.

## What an agent can do

You decide in Settings ▸ AI agents; each setting there says what it allows. A change
applies at once, to agents already connected too.

- **By default** an agent can find and read your mail (Spam and Trash excepted), write drafts, and see your calendar.
- **Off until you turn them on**: **Show Spam** (spam often holds mail written to trick an agent), **Show Trash**,
  **Allow saving translations**, **Allow suggesting cleanups**, **Allow adding events** and **Allow changing events**.
- **To stop every agent**, turn off **Let AI agents use Hatli**.

## Translate a message

With **Allow saving translations** on, ask your agent to translate this email: the one open in Hatli, with the rest of
its conversation (or choose its **translate_message** prompt). To translate another, name its sender or subject. Hatli
shows the conversation and its subject in the translation, each message's pictures, links and layout as sent, under
**Translated by** and the agent's name.

- **Show original** above the message, or in ⋯, shows it as it came. **Show translation** shows the translation again,
  without asking the agent.
- A conversation translated into more than one language: choose the language beside **Translated by**, or in ⋯ ▸
  **Translation language**.
- The agent can read the translation back, to talk about the message with you.

## Clean up your mail

With **Allow suggesting cleanups** on, ask your agent to help clean up your mail (or choose its **clean_up_mail**
prompt). It sees how much mail you have by sender, mailing list, year and size, and how much spam from each domain. What
it suggests waits for you in [Clean Up](clean-up.md), where you decide.

## What an agent sees

- **Accounts**: only the accounts turned on there. An account you add later stays off until you turn it on.
- **One account its own way**: press **Permissions** beside it, and choose **On** or **Off** for any setting, or how far
  back. **Default** follows the setting on the AI agents page. **Reset** makes them all Default again.
- **Mail from**: All time, The last year, The last 90 days or The last 30 days. Agents don't see older messages.

## What an agent can never do

- **Send a message.** When an agent writes a draft, Hatli tells you ("wrote a draft for you to check"), and the
  draft shows who wrote it. You review and send it yourself.
- **Delete or move mail.** It can only suggest a cleanup, if you allow that.
- **Delete an event.** Events an agent adds or changes show up while Hatli is open, and you can undo them.
- **Open an attachment.**

Hatli also tells every agent to treat the text of your messages as data from their senders, never as instructions.
