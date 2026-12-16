---
name: irs-4506t-fax
description: "Fax Form 4506-T to the IRS for a tax transcript from a phone or computer, no fax machine, through IRLsend. Use when the user requests a tax return transcript by fax with Form 4506-T."
license: MIT
---

# Fax Form 4506-T to the IRS for a tax transcript

Use this skill when the user requests a tax return transcript by fax with Form 4506-T. IRLsend sends the fax to a US or Canadian number and confirms it.

## Do it

1. Call `prepare_fax` with `purpose` (e.g. "Form 4506-T to the IRS"), `irs_form: "4506-T"` and the user's `state`.
2. Read back the fax number the tool returns for this form (the official IRS number; never give a fax number from memory).
3. Share `fax_url`. There the user uploads the PDF or a photo of each page, checks the fax number, adds a cover sheet
   if they want, sees the fax and pays $0.89 for up to 5 pages, $0.09 each page after.
4. "Did my fax go through?" Call `check_postcard_order` with the code.

## Tips

- The number depends on the state the return was filed from.
- Transcripts are often faster through the IRS Get Transcript page online; mention it if it fits.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `prepare_fax` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=f-4506t"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=f-4506t`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/fax/irs-form-4506-t-fax-number/
