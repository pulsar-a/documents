---
permalink: /hatli/help/search/
---

# Search

Type in **Search mail** at the top of the window; <kbd>/</kbd> or <kbd>Ctrl</kbd>+<kbd>F</kbd> takes you there. Hatli searches the mail kept
on this computer, so it's quick and works offline.

## Words

Hatli looks for your words in the subject, the sender's name and address, the first lines of the message, and the
names of its attachments. A message must have every word. Capitals and accents don't matter.

| Type | To find |
| --- | --- |
| `launch plan` | messages with both words |
| `"launch plan"` | the words together, in that order |
| `-plan` | messages without the word |

## Search words

A search word looks in one part of a message, or for one kind of message. Use several together, and with plain
words: `from:anna has:attachment invoice`.

| Search word | Finds |
| --- | --- |
| `from:anna` | messages from a name or address |
| `to:anna` | messages to or copied to a name or address |
| `subject:invoice` | words in the subject |
| `account:work` | messages of an account, by its name |
| `has:attachment` | messages with attachments |
| `has:unsubscribe` | mail from lists you can unsubscribe from |
| `is:unread`, `is:read` | unread or read messages |
| `is:flagged`, `is:pinned` | flagged or pinned messages |
| `category:newsletters` | a category: `primary`, `people`, `updates`, `newsletters` or `receipts` |
| `in:sent` | messages in that folder, in every account |
| `after:2026-11-01` | messages from that day on |
| `before:2026-11-01` | messages before that day |
| `larger:5mb` | messages larger than that, attachments included |

- `in:` takes `inbox`, `sent`, `drafts`, `archive`, `spam` or `trash`, and looks there whichever mailbox is shown.
- A `-` before a search word leaves those messages out: `-is:read`, `-in:trash`.
- `after:` and `before:` also take a month (`2026-11`) or a year (`2026`).
- `larger:` takes `kb`, `mb` or `gb`.
- A value with spaces goes in quotes: `from:"Anna Lee"`.
- A search word Hatli doesn't know is searched as an ordinary word.
- `has:unsubscribe` doesn't find mail that Hatli downloaded before December 2026.

## Search filters

The filter button beside the search box narrows the list and the search at once:

- **Search in**: This mailbox, All mail in this group, or All accounts.
- **Account**, **From** and **Date** (Today, Last 7 days, Last 30 days, This year).
- **Size**: messages larger than 1, 5, 10 or 25 MB.
- **Subject only**: your words are looked for in the subject alone.
- **Only**: Unread, Flagged, Attachments.

**Clear filters** takes them all off.

## In the command palette

<kbd>Ctrl</kbd>+<kbd>K</kbd> finds messages in all your accounts as you type, with the same search words.

*Keys are written as on Windows and Linux. On a Mac, ⌘ (Command) stands for Ctrl, and ⌥ (Option) for Alt.*
