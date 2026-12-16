---
name: send-certified-mail
description: "Send certified mail online: write it with the user and have IRLsend print and mail it by USPS, from a phone or computer, no post office. Use when the user asks how to send certified mail, what certified mail costs, or wants a letter mailed by USPS Certified Mail with tracking or a return receipt, without going to the post office."
license: MIT
---

# Send certified mail online

Use this skill when the user asks how to send certified mail, what certified mail costs, or wants a letter mailed by USPS Certified Mail with tracking or a return receipt, without going to the post office. IRLsend writes the letter with the user's facts, prints it and mails it by USPS.
Writing and editing the letter is free; mailing is paid on irlsend.com.

## Ask only for what is missing

Who it is to, what the letter must say, and whether they want a return receipt (proof of who signed and when). Also ask who signs it. Do not ask for street addresses: the user adds
them on the letter page.

## Do it

1. Call `write_letter` with `letter_type: "generic"`, `story` (everything above in the user's words: names, dates,
   amounts, reference numbers; or their exact text in double quotes), `recipient_name` and `sign_name` when known,
   and `mail_class: "certified"` unless the user chose another class.
2. Share `letter_url`. There the user reads and edits the text, adds both addresses, picks the mail class, sees the
   PDF and pays.
3. For changes, call `revise_letter` with the code and the change in plain words.
4. "Was it mailed?" Call `check_postcard_order` with the code.

Mail class to start with: Certified Mail ($10.99, tracking), or $14.69 with an electronic return receipt. All prices: First-Class $1.99, Certified $10.99, Certified with electronic
return receipt $14.69, Registered $33.69; one sheet included, $0.19 each sheet after; printing,
envelope and postage included. Letters abroad go First-Class.

It is a letter with the user's facts, not legal advice: say so once if the letter is legal in nature.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `write_letter`, `revise_letter` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=l-certified"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=l-certified`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/letters/send-certified-mail-online/
