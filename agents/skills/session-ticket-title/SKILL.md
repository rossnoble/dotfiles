---
name: "session-ticket-title"
description: Renames the current agent session so its title starts with the issue/ticket key in brackets, like `[ABC-1234] This is the plain title`. Works in any agent app (OpenCode, Claude Code, Cursor, cloud sessions). Finds the ticket key from the user's message, the git branch, or the conversation. Use when asked to "prefix the session with the ticket", "add the ticket to the session title", "rename this session for ABC-1234", or "tag this session".
metadata:
  author: rossnoble
  version: '0.3.0'
---

# Prefix the session title with a ticket key

Outcome: the current session's title is `[{ticket}] {title}`. Finish by telling the user the new title in one line.

## Resolve the ticket key

A ticket key is an uppercase project key, a dash, and a number, like `ABC-1234`. Look in this order and take the first match:

1. The user's message that invoked this skill.
2. The current git branch. Branches look like `rossnoble/ABC-1234/some-title`.
3. The conversation so far: Linear URLs, PR titles, or ticket keys mentioned by the user.

Uppercase the key. Never invent one. If you find none, or find several different keys and cannot tell which one the session is about, ask the user.

## Build the new title

Start from the session's current title if you can find it. Otherwise write a short sentence case title that summarizes the session's work.

- Already starts with `[{ticket}]`: nothing to do. Tell the user and stop.
- Starts with a different bracketed key, like `[XYZ-99]`: replace it.
- Already mentions the key elsewhere, like `ABC-1234: Fix the thing`: remove that mention so the key appears only once.
- Otherwise keep the title text as it is.

Result: `[{ticket}] {title}`, for example `This is the plain title` becomes `[ABC-1234] This is the plain title`.

## Rename

Rename the session in whatever way your app supports, such as a session rename tool or command. Make a best effort, but do not edit the app's internal files or databases. If you can't rename it yourself, give the user the new title and tell them how to apply it in their app, for example a `/rename` command or the rename option in the session menu.
