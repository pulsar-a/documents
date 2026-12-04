---
permalink: /hatli/help/add-account/
---

# Add an account

Hatli connects straight to your mail provider: there is no server of Hatli's in between. You can add as many accounts
as you like.

## Where to start

- **Add account** at the foot of the sidebar, in the ⋯ menu, or in Settings ▸ Accounts.
- On a Mac, **File ▸ Add account** in the menu bar.
- Or add an account now.

Choose your provider: **Gmail**, **Outlook**, **iCloud Mail**, **Fastmail**, **Yahoo Mail** or **Other (IMAP)**. You
can also type your address and choose **Continue**: Hatli finds the provider from it.

## Gmail and Outlook

Gmail and Outlook (Outlook.com, Hotmail, Live and Microsoft 365) sign in in your browser:

1. Choose **Sign in with Google** or **Sign in with Microsoft**. Hatli opens your browser.
2. Sign in there, and allow Hatli what it asks.
3. Go back to Hatli: your mail is on its way. You can close the browser's tab.

Your password never passes through Hatli. If you typed an address and then sign in with another, Hatli says so: sign
in with the address you typed, or change it.

If signing in takes longer than 5 minutes, or is cancelled in the browser, Hatli says so, and you can try again.

## App passwords

iCloud Mail, Fastmail and Yahoo Mail ask for an **app password**: a password you make in your provider's security
settings for one app, not the password you sign in to the provider with.

1. Make an app password at your provider:
   [iCloud](https://support.apple.com/102654), [Fastmail](https://www.fastmail.help/hc/en-us/articles/360058752854)
   or [Yahoo](https://help.yahoo.com/kb/SLN15241.html). Add account links your provider's page too, under
   **App password**: *How to make an app password for …* opens it in your browser.
2. In Hatli, fill in **Email address**, **Your name** (what people see as the sender) and **App password**.
3. Choose **Add account**.

Hatli keeps the password in your system's keychain, never in a file.

## Other providers and your own server

Choose **Other (IMAP)** for any other provider. You'll need its servers and ports:
[Setting up your own server](own-server.md) explains them.

## Before the account is added

Hatli checks the connection to your mail servers and signs in first. If something is wrong, it says which server and
what to check:

- the address and password weren't accepted (check them, and that it's an app password if your provider asks for one);
- the server couldn't be reached (check its name and port, and that you're online). You can choose **Add Anyway**,
  and Hatli connects when it can;
- the server doesn't offer an encrypted connection Hatli can trust, so Hatli won't send your password to it.

## Contacts and calendar

**Sync contacts** and **Sync calendar** copy the account's address book and calendars into Hatli, kept encrypted on
this computer. Both are on by default where your provider allows it, and read only: nothing changes on the server.
**Edit contacts** and **Edit calendar** let Hatli change them there too; they are off until you turn them on.

You can change all of this later in the account's settings: Settings ▸ Accounts, then
**Edit account**.
