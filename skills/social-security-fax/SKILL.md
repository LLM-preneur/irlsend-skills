---
name: social-security-fax
description: "Fax documents to Social Security from a phone or computer, no fax machine, through IRLsend. Use when the user must fax forms or proof to a Social Security office (SSA-561, SSA-44, medical or income proof)."
license: MIT
---

# Fax documents to Social Security

Use this skill when the user must fax forms or proof to a Social Security office (SSA-561, SSA-44, medical or income proof). IRLsend sends the fax to a US or Canadian number and confirms it.

A fax of up to 3 pages plus a cover page is free, one a day, at https://irlsend.com/fax/free/ (the user confirms by email; not for medical records). Longer faxes, or more than one a day, use the paid fax below.

## Do it

1. Call `prepare_fax` with `purpose` (what is faxed and to whom) and, if there is no document, `typed_text` with the words to type onto a page.
2. Read back the fax number the tool returns.
3. Share `fax_url`. There the user uploads the PDF or a photo of each page, checks the fax number, adds a cover sheet
   if they want, sees the fax and pays $0.89 for up to 5 pages, $0.09 each page after.
4. "Did my fax go through?" Call `check_postcard_order` with the code.

## Tips

- Social Security fax numbers belong to each local office: use the number on the letter from SSA or ask the office. The user types it on the fax page.
- Write the Social Security number on each page only if the letter from SSA asks for it.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `prepare_fax` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=f-ssa"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=f-ssa`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/fax/social-security-fax/
