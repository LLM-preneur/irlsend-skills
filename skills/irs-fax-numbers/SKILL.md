---
name: irs-fax-numbers
description: "Find the IRS fax number for a form and fax it from a phone or computer, no fax machine, through IRLsend. Use when the user asks for an IRS fax number (for a form, a notice reply, or their state) and wants to send it."
license: MIT
---

# Find the IRS fax number for a form and fax it

Use this skill when the user asks for an IRS fax number (for a form, a notice reply, or their state) and wants to send it. IRLsend sends the fax to a US or Canadian number and confirms it.

A fax of up to 3 pages plus a cover page is free, one a day, at https://irlsend.com/fax/free/ (the user confirms by email; not for medical records). Longer faxes, or more than one a day, use the paid fax below.

## Do it

1. Call `prepare_fax` with `purpose` (what is faxed and to whom) and, if there is no document, `typed_text` with the words to type onto a page.
2. Read back the fax number the tool returns.
3. Share `fax_url`. There the user uploads the PDF or a photo of each page, checks the fax number, adds a cover sheet
   if they want, sees the fax and pays $0.89 for up to 5 pages, $0.09 each page after.
4. "Did my fax go through?" Call `check_postcard_order` with the code.

## Tips

- Pass irs_form and state to prepare_fax: it returns the official numbers from the IRS instructions.
- For a reply to an IRS notice, use the fax number printed on the notice itself.
- Never give an IRS fax number from memory; they change.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `prepare_fax` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=f-irsnum"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=f-irsnum`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/fax/irs-fax-numbers/
