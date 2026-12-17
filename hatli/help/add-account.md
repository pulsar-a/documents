---
permalink: /hatli/help/add-account/
---

# Add an account

You can add as many accounts as you like. Hatli connects directly to each provider: your mail and your passwords never
pass through a Hatli server.

## Where to start

1. Choose **Add account** at the bottom of the sidebar, or add an account now. It is also in the
   ⋯ menu and in Settings ▸ Accounts; on a Mac, in the **File** menu.
2. Type your email address and choose **Continue** (**Continue with Gmail**, for example), or press Enter. Or choose
   your provider's card below it.
3. Sign in the way your provider needs:

| Provider | How you sign in |
| --- | --- |
| Gmail | [In your browser](#gmail-and-outlook), or [with an app password](#app-passwords) |
| Outlook (Outlook.com, Hotmail, Live, Microsoft 365) | [In your browser](#gmail-and-outlook) |
| iCloud Mail, Fastmail, Yahoo Mail | [With an app password](#app-passwords) |
| Any other provider, or your own server | [With its server settings](own-server.md) |

## Gmail and Outlook

1. Choose **Sign in with Google** or **Sign in with Microsoft**. Your browser opens.
2. Sign in there, and allow Hatli the access it asks for.
3. Go back to Hatli. Your mail starts to arrive, and you can close the browser tab.

You sign in on your provider's own page, so Hatli never sees your password.

If it doesn't work:

- **You signed in with another address** than the one you typed in Hatli: sign in again with that address, or change
  the address in Hatli.
- **Signing in was cancelled, or took longer than 5 minutes**: start again from step 1.

Where Hatli doesn't show **Sign in with Google**, Gmail takes an [app password](#app-passwords). Where it doesn't show
**Sign in with Microsoft**, Outlook accounts can't be added.

## App passwords

iCloud Mail, Fastmail, Yahoo Mail, and Gmail where Hatli doesn't show **Sign in with Google**, need an **app
password** instead of your usual password: a separate password that you create in your provider's security settings,
for Hatli only.

1. Create an app password at your provider: [Gmail](https://support.google.com/accounts/answer/185833),
   [iCloud](https://support.apple.com/102654), [Fastmail](https://www.fastmail.help/hc/en-us/articles/360058752854) or
   [Yahoo](https://help.yahoo.com/kb/SLN15241.html). Add account links to the same page, under **App password**.
2. In Hatli, fill in **Email address**, **Your name** (what people see as the sender) and **App password**.
3. Choose **Add account**.

Hatli keeps the password in your system's keychain, never in a file.

## Before the account is added

Hatli first checks that it can connect to your mail servers and sign in. If it can't, it names the server and says
what is wrong:

- **The address and password weren't accepted.** Check both. If your provider needs an app password, make sure you
  used one.
- **The server couldn't be reached.** Check the server's name and port, and that you're online. To skip the check,
  choose **Add Anyway**: Hatli connects when it can.
- **The server answered in a way Hatli can't use.** Check the [server settings](own-server.md).
- **The server doesn't offer an encrypted connection Hatli can trust.** Hatli won't send your password to it. See
  [Encryption and certificates](own-server.md#encryption-and-certificates).

## When it's added

Hatli says **You're all set**, and your mail starts to arrive. Choose **Done**, or **Add another account**: your name
is kept for it.

## Contacts and calendar

Hatli can also show the account's address book and calendars:

- **Sync contacts** and **Sync calendar** copy them to this computer, where they are kept encrypted. Both are on by
  default where your provider allows it. Hatli only reads them: nothing changes at your provider.
- **Edit contacts** and **Edit calendar** let the changes you make in Hatli be saved at your provider too. Both are
  off until you turn them on.

To change these later, open Settings ▸ Accounts and choose **Edit account**.
