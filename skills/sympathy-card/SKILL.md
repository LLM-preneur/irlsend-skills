---
name: sympathy-card
description: "Write and mail a sympathy card: help with the wording, then IRLsend designs a real printed card and mails it. Use when the user asks what to write in a sympathy or condolence card, or wants to send one by mail after a loss (a mother, father, pet, coworker)."
license: MIT
---

# Write and mail a sympathy card

Use this skill when the user asks what to write in a sympathy or condolence card, or wants to send one by mail after a loss (a mother, father, pet, coworker). IRLsend designs the card (picture on the front, message on the back), prints it and
mails it First-Class. Designing and changing the card is free; mailing is paid on irlsend.com.

## Ask only for what is missing

The recipient's first name, what the card should say (or the idea, and offer to write it), and how to sign it.

## Do it

1. Call `design_postcard` with `occasion: "sympathy"`, `recipient_first_name`, `message_or_idea` (put the
   user's exact words in double quotes to print them as written) and `sign_off`. Add `style_hint` if they described a
   look, and `card_size` only if they named one (4x6, 5x7, 6x9, 6x11; 6x9 is the default).
2. Share `card_url`. There the user reviews the card, adds one mailing address or a whole list (each card gets its
   person's first name) and pays. The tool result states the current price.
3. Offer one change; call `revise_postcard` with the code for it.
4. "Did my card ship?" Call `check_postcard_order` with the code.

Postcards go to US addresses; a 4x6 card can go to another country (the user picks it on the card page).

## What to write

If the user asks what to write, offer two or three short messages in their voice, built from what they tell you
(names, a memory, the occasion). Starting points:

- I am so sorry for your loss. Thinking of you and holding you close.
- [Name] was one of a kind. I will always remember [a memory]. Sending love to you and your family.

Keep it short: a few sentences read best on a card.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `design_postcard`, `revise_postcard` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=p-sympathy"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=p-sympathy`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/what-to-write-in-a-sympathy-card/
