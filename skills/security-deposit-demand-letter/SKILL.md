---
name: security-deposit-demand-letter
description: "Write and mail a security deposit demand letter by USPS (First-Class, Certified Mail with tracking, or with a return receipt) through IRLsend. Use when a landlord has not returned a security deposit after move-out."
license: MIT
---

# Security deposit demand letter

Use this skill when a landlord has not returned a security deposit after move-out. It fills a standard security deposit demand letter with the user's own facts and has IRLsend print and mail
it by USPS. Making and editing the letter is free; mailing is paid on irlsend.com.

## Ask only for what is missing

Landlord's name, rental address, move-out date, deposit amount, state. Also ask who signs it and, for anything tied to a state, which state.
Do not ask for street addresses: the user adds them on the letter page.

## Do it

1. Call `write_letter` with `letter_type: "deposit"`, `story` (what happened, in the user's words: names, amounts,
   dates, account or claim numbers, deadlines), and `state`, `recipient_name`, `sign_name` when known. If the user
   named a mail class or extras, pass `mail_class` (first_class, certified, certified_rr, registered) and `extras`
   (color, double_sided, return_envelope).
2. Share `letter_url`. On that page the user reads and edits the text, adds the recipient's and their own address,
   picks the mail class, sees the PDF and pays. Facts the letter still needs show in [brackets] there.
3. For changes, call `revise_letter` with the code and the change in plain words.
4. "Was it mailed?" Call `check_postcard_order` with the code (it works for letters; certified letters get USPS
   tracking).

Suggest Certified Mail ($10.99), or Certified with an electronic return receipt ($14.69), so the user has proof of mailing and delivery. Prices: First-Class $1.99, Certified $10.99, Certified with electronic return receipt
$14.69, Registered $33.69; one sheet included, $0.19 each sheet after. Printing, envelope and postage
included.

It is a standard letter with the user's facts, not legal advice: say so once.

## The template (standard wording, example facts)

> I moved out of 12 Oak Ave, Apt 3, Sacramento, CA on October 31, 2026. My security deposit was $1,500. Under California Civil Code section 1950.5, the landlord must return the deposit, with an itemized statement of any deductions, no later than 21 calendar days after you vacate. That time has passed, and I have not received my deposit or an itemized statement of deductions. Please send the full deposit of $1,500, or the part you are not keeping with an itemized list of deductions, to the address above within 14 days of this letter. If I do not receive it by then, I plan to file a claim in small claims court to recover the deposit and any amount the law allows.

The tool writes the final letter; this shows the shape so you can tell the user what it will say.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `write_letter`, `revise_letter` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=l-deposit"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=l-deposit`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/letters/security-deposit-demand-letter/
