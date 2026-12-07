---
permalink: /hatli/help/spam/
---

# Spam, blocking and unsubscribing

## Move to spam

Right-click a conversation and choose **Move to spam**, or use **⋯** above it (on a Mac, also the **Message** menu).
In **Spam**, **Not spam** moves it back to the inbox.

## Blocked senders

Right-click a conversation (or use **⋯** above it), point to **Move to spam**, and choose:

- **Move to spam and block sender**: Hatli moves new mail from that address to Spam.
- **Move to spam and block domain**: the same for everyone at that domain, its subdomains included.

Hatli also moves blocked mail on your mail server, so your other devices show it in Spam. Mail that arrives while
Hatli is closed is moved the next time Hatli checks for mail. Mail already in your inbox stays there.

Blocking a domain isn't offered for big mail services such as gmail.com, or for your own domain.

To unblock someone, right-click their conversation in **Spam**, point to **Not spam**, and choose **Not spam and
unblock sender** (or **domain**).

Settings ▸ Mail ▸ **Blocked senders** lists everyone you blocked. Add an address or a domain
(`@example.com`) there, or remove one.

## Unsubscribe

When a newsletter says how to leave its list, **Unsubscribe** shows beside its sender at the top of the message (also
in **⋯**). Hatli asks first and says where it goes:

- **At once**: for a newsletter in a Gmail account whose sender Gmail confirmed, Hatli tells the list itself. If the
  list doesn't answer, **Open Link** opens its page.
- **By email**: Hatli sends a short email to the list's address from your account. With [Undo send](undo.md#undo-send)
  on, **Undo** in its toast takes it back.
- **In your browser**: Hatli opens the list's page, where you finish unsubscribing.

The button then says **Unsubscribed**. If the list's mail still comes more than three days later, its message says
when you unsubscribed and offers **Move to spam and block sender**.

Unsubscribe isn't offered in **Spam** or **Trash**.

To hide the button, turn off Settings ▸ Mail ▸ **Show Unsubscribe in newsletters**.
