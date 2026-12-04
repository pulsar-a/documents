---
permalink: /hatli/help/search/
---

# Search

Type in **Search mail** at the top of the window (<kbd>/</kbd> or <kbd>Ctrl</kbd>+<kbd>F</kbd>). Hatli searches the mail kept on this computer,
so it's quick and works offline.

## Words

Plain words look in the subject, the sender's name and address, the first lines of the message, and the names of its
attachments. Every word must match; capitals and accents don't matter.

- `"launch plan"`: the words together, in that order.
- `-word`: messages without it. A `-` works before the search words below too: `-is:read`.

## Search words

| Search word | Finds |
| --- | --- |
| `from:anna` | messages from a name or address |
| `to:anna` | messages to or copied to a name or address |
| `subject:invoice` | words in the subject |
| `account:work` | messages of an account, by its name |
| `has:attachment` | messages with attachments |
| `is:unread`, `is:read` | unread or read messages |
| `is:flagged`, `is:pinned` | flagged or pinned messages |
| `category:newsletters` | a category: `primary`, `people`, `updates`, `newsletters` or `receipts` |
| `in:sent` | messages in a folder of every account searched: `inbox`, `sent`, `drafts`, `archive`, `spam` or `trash`, whichever mailbox is shown; `-in:trash` leaves it out |
| `after:2026-11-01` | messages from that day on |
| `before:2026-11-01` | messages before that day |

`after:` and `before:` also take a month (`2026-11`) or a year (`2026`). A value with spaces goes in quotes:
`from:"Anna Lee"`. A search word Hatli doesn't know is searched as an ordinary word.

## Search filters

The filter button beside the search box narrows the list and the search at once:

- **Search in**: *This mailbox*, *All mail in this group* or *All accounts*.
- **Account**, **From**, **Date** (*Today*, *Last 7 days*, *Last 30 days*, *This year*).
- **Only**: *Unread*, *Flagged*, *Attachments*.

**Clear filters** takes them all off.

## In the command palette

<kbd>Ctrl</kbd>+<kbd>K</kbd> finds messages in all your accounts as you type, with the same search words.

*Keys are written as on Windows and Linux. On a Mac, ⌘ (Command) stands for Ctrl, and ⌥ (Option) for Alt.*
