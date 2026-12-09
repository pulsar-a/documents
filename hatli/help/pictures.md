---
permalink: /hatli/help/pictures/
---

# Pictures in messages

Many messages load their pictures from the web. Senders can use that to tell when, and often where, you open a
message, so Hatli blocks these pictures until you choose. Such a message says above it: "Pictures from the web are
blocked."

## Load the pictures

- **Load pictures** loads them for the messages in that conversation. Hatli remembers it: the next time you open the
  conversation, they load without asking.
- **Always load from this sender** loads them now, and in every message from that address.

To keep them blocked:

- **Never load from this sender** keeps them blocked in every message from that address, and Hatli stops asking.
- **Never load from** a domain, such as **Never load from example.com**, does the same for everyone at that domain.
  It isn't offered for your own domain, or for one that millions of people share, such as gmail.com.

## Senders you trust

Settings ▸ Privacy ▸ **Senders you trust** lists the addresses whose pictures always load.

- To add a sender, type their whole email address there, or choose **Always load from this sender** in one of their
  messages.
- To stop trusting a sender, remove them from the list. Their pictures are blocked again until you choose.

## Senders whose pictures never load

Settings ▸ Privacy ▸ **Senders whose pictures never load** lists the addresses and domains
whose pictures stay blocked, even when **Pictures from the web** is **Always load**.

- To add one, type an address, or a domain such as @example.com, or choose **Never load from this sender** in one of
  their messages.
- A message from them says that their pictures never load, and offers **Load pictures** for that conversation.
- An address is in one list only: trusting a sender takes them off this list, and the other way round. A sender you
  trust still gets their pictures loaded when their whole domain is on this list.

## Tracking pictures

Some pictures are there only to tell the sender that you opened the message: tiny or hidden pictures, or ones at an
address made for counting. Hatli finds them and says how many it blocked; point at that line to see them.

**Tracking pictures** in Settings ▸ Privacy sets what happens to them:

- **Ask first** (the default): they stay blocked when a message's other pictures load, until you choose
  **Load tracking pictures**.
- **Load with other pictures**: they load whenever the message's other pictures do.
- **Never load**: they are always blocked.

## Privacy settings

Settings ▸ Privacy also has:

- **Pictures from the web**: **Ask first** (the default), **Only from senders I trust**, or **Always load**. With
  **Only from senders I trust**, Hatli doesn't ask: a message from anyone else only says that its pictures are
  blocked, and offers **Always load from this sender**.
- **Fonts from the web**: off by default. When on, they load only for messages whose pictures you loaded.
- **Company logos**: off by default. When on, Hatli shows a company's logo instead of its initials. It asks the
  company's own website for the logo, so that website learns your IP address, though not which message you got.
  Personal addresses (Gmail, Outlook and the like) are never looked up.

Whenever Hatli loads pictures, it fetches them over an encrypted connection only, without cookies, and never from
this computer or your local network.
