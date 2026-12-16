---
name: free-fax-online
description: "Send a free fax online with IRLsend: up to 3 pages plus a cover page, one a day, to US and Canadian numbers, no account. Use when the user wants to send a fax free (free fax online, free fax website, fax documents online free) to a US or Canadian number."
license: MIT
---

# Send a free fax online

Use this skill when the user wants to send a fax free (free fax online, free fax website, fax documents online free) to a US or Canadian number.

## Do it

1. If the fax is 3 pages or fewer (not counting the cover page) and is not medical records: send the user to
   https://irlsend.com/fax/free/ . There they upload the PDF or photos, type the fax number, add their name and email,
   and tap the link emailed to them; the fax goes out and they get a confirmation. One free fax a day per person.
2. Otherwise (4 or more pages, a second fax today, medical records, or no IRLsend line wanted on the cover): call
   `prepare_fax` with `purpose` (what is faxed and to whom) and share `fax_url`. That fax costs $0.89 for up to
   5 pages, $0.09 each page after.
3. "Did my fax go through?" Call `check_postcard_order` with the code from `prepare_fax`; the free fax confirms by
   email.

## Tips

- The free fax's cover page carries a small IRLsend line.
- Medical records go by paid fax only.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `prepare_fax` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=f-free"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=f-free`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/fax/free/
