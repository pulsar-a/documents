---
permalink: /hatli/help/cant-connect/
---

# When an account can't connect

When Hatli can't reach an account or sign in to it, it says so: a warning icon on the account in the sidebar (its
words show when you point at it), and the same words at the foot of the window.

## What the warning says

| It says | What to do |
| --- | --- |
| the server didn't accept the password | [Change the password](#the-password-was-refused) |
| it needs its password | Add it in the account's settings |
| sign in again | [Sign in again](#sign-in-again) |
| the server can't make the connection secure | [Check the server's encryption](#the-connection-isnt-secure) |
| it can't reach its server; Hatli tries again | Nothing: Hatli tries again by itself |
| it couldn't sync; Hatli tries again | Nothing: Hatli tries again by itself |

Pressing the warning icon opens the account's settings (**Edit account**) when the account needs something from you. You
can also right-click the account and choose **Edit account**, or open Settings ▸ Accounts.

## The password was refused

Hatli doesn't try a refused password again by itself, because a password tried again and again can get an account
locked. The account waits until you give it the right one:

1. Open the account's settings (**Edit account**).
2. Under **Sign-in**, type the password in **New password**. If your provider asks for an app password, it is an app
   password ([App passwords](add-account.md#app-passwords)).
3. Choose **Save**. Hatli connects again at once.

You may need a new password after you changed it at your provider, or ended Hatli's access there.

## Sign in again

Accounts that sign in in your browser (Gmail and Outlook) sometimes need you to sign in again: after you changed your
password, or ended Hatli's access in your provider's settings.

1. Open the account's settings (**Edit account**).
2. Under **Sign-in**, choose **Sign in with Google** or **Sign in with Microsoft**, and sign in in your browser.
3. When Hatli says you're signed in, choose **Save**. The new sign-in is kept only when you save.

## Offline, or the server can't be reached

When the server can't be reached (you're offline, say), Hatli tries again by itself: after a few seconds at first, then
less often, at least every 5 minutes. Your mail kept on this computer stays readable meanwhile.

## The connection isn't secure

Hatli connects only over an encrypted connection, and only to a server whose certificate your system trusts. When the
server doesn't offer that, Hatli doesn't connect, and doesn't try again by itself: check the server's settings, as
[Encryption and certificates](own-server.md#encryption-and-certificates) explains.
