---
permalink: /hatli/accessibility/
---

# Hatli: Accessibility

**Last updated: December 17, 2026**

Hatli should work for everyone: whether you read and write your mail with a mouse, only the keyboard, a switch, your
voice or a screen reader; whether you need more contrast, larger text or less motion. This page lists what Hatli does
for that on Windows, macOS and Linux, where to find the settings, and what doesn't work yet.

Hatli aims to meet the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) at level AA,
where they apply to a desktop app. Much of it is checked by Hatli's automated tests before every release (see
[How it is checked](#how-it-is-checked)).

The settings below are in **Settings** (Ctrl+,): *Accessibility* has text size, contrast, message colors, motion,
keyboard, links, confirmations and announcements; *Appearance* has the themes and fonts. The search box at the top of
Settings finds any setting by its words.

Shortcuts are written for Windows and Linux; on a Mac, use ⌘ for Ctrl.

## See it the way you need

- **Themes.** Settings ▸ Appearance: *System* (the default) follows your system's light or dark setting, or choose
  *Light*, *Sand*, *Aurora*, *Dark*, *Charcoal*, *Midnight*, *High contrast* or *High contrast light*, and one of nine
  accent colors. You can choose which theme your system's light and dark each show, and make two themes of your own
  from any of them.
- **High contrast, dark or light**, with text at a contrast of 7:1 or more. HTML mail is shown in the theme's colors
  there too: every color of its own is taken out, its pictures and layout stay.
- **Mail in your colors.** Settings ▸ Mail ▸ *Message colors* (also in Settings ▸ Accessibility): *Automatic* (your
  theme's colors in high contrast, the sender's otherwise), *As sent* or *My theme's*. In a conversation, ⋯ ▸ *My
  theme's colors* or *Original colors* chooses for its messages.
- **Your system's contrast settings.** Hatli switches to high contrast by itself when your system's is on, whatever
  theme you chose: the light one for a light contrast theme, the dark one otherwise. On Windows it takes your contrast
  theme's own colors (such as *Desert* or *Night sky*). To keep your theme, turn off *Use high contrast when the
  system does* in Settings ▸ Appearance. On a Mac, *Increase contrast* does the same.
- **Readable colors.** Text has a contrast of at least 4.5:1 with its background, and the focus ring and Hatli's
  borders and states at least 3:1, in every theme and with every accent color.
- **Bigger text.** On Windows and Linux, Hatli starts from your system's text size (Windows' *Text size*, GNOME's
  *Large text* and text scaling). Ctrl+= and Ctrl+- make the text larger or smaller from there, up to 200 % in all
  (Ctrl+0 goes back to the system's size). The whole window grows with it, and the panes give way rather than
  squeeze: even a narrow window still works. The text of messages has a size of its own in Settings ▸ Appearance: in a
  message's text, Ctrl+=, Ctrl+- and Ctrl with the mouse wheel change it, Ctrl+0 sets it back to 100 %, and the
  message's ⋯ menu has *Larger message text* and *Smaller message text*. To leave the system's text size out, turn off
  *Start from the system's text size* there.
- **Scroll bars and transparency.** When your system always shows scroll bars (Windows' *Always show scrollbars*,
  macOS's *Show scroll bars: Always*, GNOME without overlay scroll bars), Hatli does too. When it reduces transparency
  (Windows' *Transparency effects* off, macOS's *Reduce transparency*), the sidebar is opaque.
- **Fonts.** Settings ▸ Appearance: Inter, Atkinson Hyperlegible, Literata, Andika, OpenDyslexic or any font installed
  on your computer, chosen apart for Hatli itself and for your mail.
- **Line spacing and line length.** Settings ▸ Appearance or Settings ▸ Accessibility: *Line spacing* from 1.2 to 2.0,
  and *Line length* of about 70 or 90 characters, for plain-text messages and those shown in your theme's colors.
- **Density.** *Compact*, *Comfortable* or *Spacious*: how much room the rows and lists have.
- **Plain text.** Settings ▸ Mail ▸ *Prefer plain text* shows a message's plain-text version, in your font and colors,
  when it has one.

## Not just color

Nothing in Hatli is told only by color:

- An account's color always comes with its name or its initials.
- Unread messages are bold as well as marked.
- Flagged, pinned and snoozed messages have icons and names.
- Links are underlined, unless a message styles them without an underline. Settings ▸ Accessibility ▸ *Underline all
  links* underlines those too.
- Errors say what is wrong in words. When something stops Send or Save, such as a wrong address, the keyboard goes to
  that field, and a screen reader says the error every time.

## Less motion

Hatli's motion is short and only shows where a change came from: nothing blinks, and nothing moves while you read.
Only a spinner or a line that shows something is loading moves, and for ten seconds at most: a longer wait shows it
still. Turning motion off stops it at once.

Animated pictures in messages (GIFs) play for about five seconds, then stop. Settings ▸ Accessibility ▸ *Animated
pictures* can keep them playing, or show them still. A picture that flashes more than three times a second is always
shown still, and the message says so.

Settings ▸ Accessibility ▸ Motion: *System* (the default) follows your system, also when you change it while Hatli
runs: Windows' *Animation effects*, macOS's *Reduce motion*, GNOME's and KDE's animations. *Reduced* turns off every
fade and slide in Hatli, its standard controls included, holds the loading spinners still, shows animated pictures
still and stops the text cursor blinking; *Full* keeps the fades and slides.

The text cursor blinks at your system's rate, and not at all when your system turns blinking off (Windows' *Cursor
blink rate*, GNOME's *Cursor blinking*).

## Keyboard

Everything in Hatli can be done without a mouse. Single letters work on the message list, in a conversation and in Calendar, when you aren't typing in a text field, and can be turned off in Settings ▸ Keyboard (*Single-letter shortcuts*): the keys with Ctrl, Delete and Enter still work. The command palette resizes the panes: *Wider sidebar*, *Narrower sidebar*, *Wider message list*, *Narrower message list*.

| Action | Shortcut |
|---|---|
| Command palette: every command, every group, any message | Ctrl+K |
| Move between the sidebar, the list and what is open beside it | F6 / Shift+F6 |
| Next / previous conversation | J / K, or ↓ / ↑ |
| Open a conversation in its own window | Enter |
| New message | Ctrl+N or C |
| Reply, reply all, forward | R, Shift+R, F |
| Archive, delete (with Undo) | E, Delete |
| Move to another folder | V |
| Undo the last action | Ctrl+Z |
| Flag, pin, snooze until tomorrow, read or unread | S, P, H, U |
| Search | / or Ctrl+F |
| Send (in a message or the quick reply); save an event or a contact | Ctrl+Enter |
| On an address you are writing to: move between To, Cc and Bcc; change it; remove it | ←, Enter, Delete |
| The context menu of what you are on | Shift+F10 or the Menu key |
| The ⋯ menu (Windows, Linux) | F10, or Alt on Windows |
| A dialog's button or a menu's row by its underlined letter (Windows, Linux) | Alt and the letter; in an open menu, the letter |
| Move between the people in a message's header; open one's card | ←, →, Enter |
| Copy an event's time, place or organizer, in its details | Enter or Ctrl+C |
| In a message you write: bold, italic, underline, link | Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+K |
| In a message you write: hear the formatting where you are | Ctrl+Shift+I |
| Go to the account group at that place | Ctrl+1 to Ctrl+9 |
| Mail, Contacts, Calendar | Ctrl+Shift+1, 2, 3 |
| In Calendar: move between days; a month, week or day back or on | ← → ↑ ↓; PageUp, PageDown |
| In Calendar: go to a day's events and back; a new event on the day | Enter, Esc; Ctrl+N |
| In Calendar: move an event a day or 15 minutes; its end 15 minutes | Alt+arrows; Alt+Shift+↑ ↓ |
| Show or hide the sidebar | Ctrl+B |
| Focus mode | Ctrl+Shift+F |
| Go to your reminders | Ctrl+Shift+M |
| Expand / collapse an account or a heading in the sidebar | → / ← |
| Refresh | F5 |
| Text size larger / smaller / 100 % | Ctrl+= / Ctrl+- / Ctrl+0 |
| Message text larger / smaller / 100 %, in a message's text | Ctrl+= or Ctrl and the mouse wheel / Ctrl+- / Ctrl+0 |
| Settings | Ctrl+, |
| Hatli Help | F1 (on a Mac, also ⌘?) |
| Close the palette or a dialog, leave focus mode, clear the search | Esc |
| Quit | Ctrl+Q |

⋯ ▸ **Keyboard shortcuts** (on a Mac, in the menu bar) opens Settings ▸ **Keyboard**, which lists them all. There, **Change** sets another key for a shortcut and **Reset** sets it back; keys for writing, Delete, Enter, Tab, Esc and the arrows stay as they are.

**Nothing only by drag.** Every drag has a command: *Move to…* for messages, *Move up* and *Move down* for accounts and
groups, and moving an account to another group in Settings.

**Names you can see.** A button that shows only an icon shows its name and shortcut when the keyboard reaches it, as
when the pointer rests on it; Esc hides it.

**Visible focus.** The keyboard focus always has a 2-pixel ring. Settings ▸ Accessibility ▸ *Always show the focus
ring* shows it after mouse clicks too.

**Easy to hit and to name.** Every button and box you can click is at least 24 × 24 pixels, most 36. Every control's
name contains the words it shows, so voice control (Voice Access, Voice Control, Dragon) finds it by what you see.

**No time limits.** Nothing you have to do in Hatli is timed. Confirmations such as *Archived* show *Undo* for six
seconds, or as long as Windows shows its notifications if that's longer, and while the pointer or the keyboard is on
them; Settings ▸ Accessibility ▸ *Show confirmations for* keeps them longer, or until you close them. F6 reaches their
*Undo*, and Ctrl+Z undoes the last action after its confirmation has gone. Deleting, archiving or moving mail, and
deleting a contact or an event, can be undone; deleting mail forever and removing an account can't, and always ask
first. *Undo send* gives you time to take back a message after pressing Send (Settings ▸ Mail).

## Screen readers

Hatli works with Narrator and NVDA on Windows, VoiceOver on the Mac and Orca on Linux, and tells them how the window is
built, not just its text:

- **The parts of the window** (the sidebar, the list, and the conversation, contact or agenda beside it) are named
  regions, and F6 moves between them.
- **A message in the list** is read as one sentence, its state first: *Unread, flagged. Timur Ganiev. Launch plan… 3
  messages.*
- **An event** is read with its day and time, title, place, your answer to it and its calendar; its tooltip shows
  the same. Today's day is read as *Today* first.
- **The sidebar** is read as a tree: an account or a heading is read as expanded or collapsed, and a mailbox with its
  unread count, or its problem, such as a password needed.
- **A reminder** is read out when it comes, and Ctrl+Shift+M takes you to it. Its taskbar button flashes (on a Mac,
  the Dock icon bounces).
- **A message's own text**, its links and its tables are read as a document, inside the conversation.
- **Writing**: turning formatting on or off is read out (*Bold on*, *Link added*), and a file you attach is read with
  its size. Spelling is checked as you write, and a misspelled word is read as *Misspelled* when the caret comes into
  it. Settings ▸ Accessibility ▸ *Check messages before sending* asks, before a message goes, about a picture without a
  description, a link that says only "click here", or a message that is only a picture. A picture in your signature can have a description, sent as its
  alternative text.
- **Headings** have their level, and lists their items. In a conversation each message is a heading, with its
  sender; its date is read in full, and everyone it went to, not only the names that fit on its line.
- **What happens** without moving the focus is read out: *Archived* (with the key that undoes it), *Sent*, *12
  results*, *Showing Work*, how many conversations a view or filter shows, and errors, such as a message that wasn't
  sent or an account that needs its password, at once. Settings ▸ Accessibility ▸ *Announce*: *Actions and errors* (the
  default), *Only errors* or *Nothing*.
- **Who a message is from**: the address is always shown and read beside the sender's name, and where a link really
  goes is shown before you open it.

Every button, field and menu item has a name, in all of Hatli's languages.

## What doesn't work yet

These are known gaps. They're being worked on, and this page changes when each is fixed:

- **Screen readers haven't been tested end to end.** Hatli is built for Narrator, NVDA and VoiceOver, and its automated
  tests check what they are told, but a full session with each is still to come. On Linux, how much reaches Orca
  depends on your desktop and hasn't been measured yet.
- **Voice Control on the Mac** hasn't been tried through a whole session yet.
- **The contrast of standard controls' own parts** (switches, check boxes, sliders, scroll bars) and of the thinnest
  lines isn't checked by the tests yet.

## How it is checked

Before every release, Hatli's automated tests ask each control what a screen reader is told, and check that every
control has a name (in English and German) on every screen, window, menu and pop-up, the roles of lists, rows and their
state, regions and headings, moving between the parts of the window with F6, what is announced, contrast in all eight
themes with every accent color, targets of at least 24 pixels, names that contain their visible words, that nothing
works with the mouse only, and no animation when motion is reduced. By hand, on each system, the published build is
used with the keyboard alone, the screen readers above, high contrast, grayscale, reduced motion and text at 200 %.

## Languages

Hatli is available in English, German, Spanish, Russian, Ukrainian and Tatar, switchable at any time in Settings ▸
General without restarting.

## Tell me what doesn't work

If something in Hatli is hard or impossible to use for you, write to
[garipov.dinar@gmail.com](mailto:garipov.dinar@gmail.com). It will be treated as a bug. Please mention your operating
system and its version, and the assistive technology or setting you use.
