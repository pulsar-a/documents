---
permalink: /hatli/help/spam/
---

# Spam and blocked senders

Your mail provider puts most spam in each account's **Spam** folder by itself. In Hatli you can move there what it
missed, and block a sender so that their next mail goes there too.

## Move to spam

Right-click a conversation and choose **Move to spam**, or use the **⋯** button above the conversation (on a Mac,
the **Message** menu too). The conversation moves to the account's Spam folder, on your mail server too, with
**Undo** for a few seconds.

Not spam after all? In **Spam**, choose **Not spam**: the conversation moves back to its account's inbox.

## Blocked senders

To keep someone's mail out of your inbox, right-click one of their conversations (or use **⋯** above it) and choose:

- **Block sender**: mail from that address goes to Spam.
- **Block domain**: mail from everyone at that domain goes to Spam, its subdomains included (blocking `example.com`
  blocks `news.example.com` too).

The conversation moves to Spam at once, with **Undo**. From then on:

- New mail from them goes straight to Spam, in every account, without a notification.
- Hatli moves it on your mail server, so your phone and webmail show it in Spam too.
- Mail that arrives while Hatli is closed is moved the next time Hatli checks for mail.
- Nothing is deleted: you can always look in Spam.
- Their mail that is already in your inbox stays there. Move it with **Move to spam**.

**Block domain** isn't offered for the big mail services that millions of people share (gmail.com or outlook.com,
for example), nor for your own accounts' domains: block those senders one address at a time. Your own addresses are
never blocked.

### Unblock a sender

In **Spam**, right-click a conversation from someone you blocked and choose **Unblock sender** (or **Unblock
domain**). The conversation moves back to the inbox, and their next mail arrives there again.

### The list

Settings ▸ Mail ▸ **Blocked senders** lists everyone you blocked, the newest first.

- To block someone there, add an address (`name@example.com`) or a domain (`@example.com`).
- To unblock someone, use the delete button beside them, or select them and press <kbd>Del</kbd>. **Remove all** asks
  first.

Unblocking lets their next mail into the inbox. What is already in Spam stays there.

*Keys are written as on Windows and Linux. On a Mac, ⌘ (Command) stands for Ctrl, and ⌥ (Option) for Alt.*
