---
permalink: /hatli/help/cant-connect/
---

# When an account can't connect

When Hatli can't connect to an account, a warning icon appears on the account in the sidebar, and a message at the
bottom of the window says why. Point at the icon to read the same message.

## What the warning says

| The message says | What to do |
| --- | --- |
| "the server didn't accept the password" | [Enter the right password](#the-password-was-refused) |
| "needs its password" | [Enter the password](#the-password-was-refused) |
| "sign in again" | [Sign in again](#sign-in-again) |
| "the server can't make the connection secure" | [Check the server's encryption](#the-connection-isnt-secure) |
| "can't reach its server; Hatli tries again" | Nothing: [Hatli tries again by itself](#offline-or-the-server-cant-be-reached) |
| "couldn't sync; Hatli tries again" | Nothing: Hatli tries again by itself |

When the account needs something from you, selecting the warning icon opens its settings (**Edit account**). You can
also right-click the account and choose **Edit account**, or open Settings ▸ Accounts.

## The password was refused

Hatli doesn't try a refused password again, because repeated attempts can get an account locked. Give it the right
one:

1. Open the account's settings (**Edit account**).
2. Under **Sign-in**, type the password in **New password**. If your provider uses app passwords, it must be an app
   password, not your usual one ([App passwords](add-account.md#app-passwords)).
3. Choose **Save**. Hatli connects again at once.

This usually happens after you changed your password at your provider, or removed Hatli's access there.

## Sign in again

Gmail and Outlook accounts sometimes need you to sign in again, usually after you changed your password or removed
Hatli's access in your provider's settings.

1. Open the account's settings (**Edit account**).
2. Under **Sign-in**, choose **Sign in with Google** or **Sign in with Microsoft**, and sign in in your browser.
3. When Hatli shows that you're signed in, choose **Save**. The new sign-in is kept only when you save.

## Offline, or the server can't be reached

There is nothing to do: Hatli tries again by itself, after a few seconds at first, then less often, but at least
every 5 minutes. Meanwhile you can still read the mail kept on this computer.

## The connection isn't secure

Hatli connects only over an encrypted connection, to a server whose certificate your system trusts. When the server
doesn't offer that, Hatli doesn't connect, and tries again every 5 minutes. Check the server's settings:
[Encryption and certificates](own-server.md#encryption-and-certificates) explains what Hatli needs.
