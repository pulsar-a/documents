---
permalink: /hatli/help/own-server/
---

# Setting up your own server

Hatli works with any mail provider that offers IMAP for reading mail and SMTP for sending it, your own servers
included. You need four things from your provider or your server's settings: the incoming (IMAP) server and its port,
and the outgoing (SMTP) server and its port.

## Add the account

1. Choose **Add account** in the ⋯ menu, or add an account now.
2. Choose **Other (IMAP)**, or type your address and Hatli finds where it is.
3. Fill in **Email address**, **Your name** (what people see as the sender) and **App password**.
4. Under **Server settings**, check the servers and their ports (below).
5. Choose **Add account**.

Hatli fills in `imap.` and `smtp.` followed by your address's domain, with ports 993 and 587. Many servers use other
names: take them from your provider.

Before it adds the account, Hatli checks the connection to both servers and signs in. If something is wrong, it says
which server and what to check. If a server can't be reached at all (you're offline, say), you can choose
**Add Anyway**: Hatli adds the account without the check, and connects when it can.

Your password is kept in your system's keychain, never in a file.

## Incoming mail (IMAP)

Hatli reads your mail from the **Incoming (IMAP) server**.

| Port | Encryption |
| --- | --- |
| 993 | SSL/TLS: encrypted from the start |
| 143 | STARTTLS: the connection is made encrypted before anything is sent |

Hatli takes port 143 as STARTTLS and any other port as SSL/TLS. To choose the encryption yourself, open
Settings ▸ Accounts, choose **Edit account**, and set **Incoming server encryption**.

## Outgoing mail (SMTP)

Hatli sends your mail through the **Outgoing (SMTP) server**, signing in with the same address and
password, over the same kind of encrypted connection.

| Port | Encryption |
| --- | --- |
| 587 | STARTTLS |
| 465 | SSL/TLS |

Hatli takes port 465 as SSL/TLS and any other port as STARTTLS. To choose the encryption yourself, set
**Outgoing server encryption** in **Edit account**.

## Encryption and certificates

Hatli connects only over an encrypted connection (TLS 1.2 or newer), to both servers, every time:

- A server that doesn't offer encryption is refused before your password is sent. Choosing **None (unsafe)** in
  Edit account doesn't change that: Hatli doesn't connect, and says so.
- The server's certificate must be one your system trusts, and not revoked. There is no "accept anyway". If your
  server uses a certificate of its own making, add it to your system's trusted certificates first.
