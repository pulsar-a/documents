---
permalink: /hatli/help/own-server/
---

# Setting up your own server

Use this for a provider that Add account doesn't list, or for a mail server you run yourself. Hatli works with any
provider that offers IMAP (for reading mail) and SMTP (for sending it).

## What you need

Your provider's help pages usually list these under "IMAP settings" or "mail client settings":

- the incoming (IMAP) server's name and port, such as `imap.example.com` and 993;
- the outgoing (SMTP) server's name and port, such as `smtp.example.com` and 587;
- your password, or an app password if your provider asks for one.

## Add the account

1. Choose **Add account** in the ⋯ menu, or add an account now.
2. Choose **Other (IMAP)**.
3. Fill in **Email address**, **Your name** (what people see as the sender) and **App password**. If your provider
   has no app passwords, type your mail password there.
4. Under **Server settings**, check the two servers and their ports. Hatli suggests `imap.` and `smtp.` followed by
   your address's domain, with ports 993 and 587: change them if your provider uses others.
5. Choose **Add account**.

Hatli checks the connection before it adds the account. If it reports a problem, see
[Before the account is added](add-account.md#before-the-account-is-added).

Your password is kept in your system's keychain, never in a file.

## Incoming mail (IMAP)

Hatli reads your mail from the **Incoming (IMAP) server**. The port sets the encryption:

| Port | Encryption |
| --- | --- |
| 993 | SSL/TLS: encrypted from the start |
| 143 | STARTTLS: the connection is made encrypted before anything is sent |

Any other port is treated as SSL/TLS. To choose the encryption yourself, open
Settings ▸ Accounts, choose **Edit account**, and set **Incoming server encryption**.

## Outgoing mail (SMTP)

Hatli sends your mail through the **Outgoing (SMTP) server**, signing in with the same address and password as for
incoming mail. The port sets the encryption:

| Port | Encryption |
| --- | --- |
| 587 | STARTTLS |
| 465 | SSL/TLS |

Any other port is treated as STARTTLS. To choose the encryption yourself, set **Outgoing server encryption** in
**Edit account**.

## Encryption and certificates

Hatli connects only over an encrypted connection (TLS 1.2 or newer), to both servers, every time. This can't be
turned off:

- **A server without encryption is refused** before your password is sent. Choosing **None (unsafe)** in Edit account
  doesn't change that.
- **The server's certificate must be one your system trusts**, and not revoked. There is no "accept anyway". If your
  server uses a self-signed certificate, add it to your system's trusted certificates first.
