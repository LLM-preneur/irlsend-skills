---
name: pay-or-quit-notice
description: "Write and mail a 3-day notice to pay rent or quit by USPS (First-Class, Certified Mail with tracking, or with a return receipt) through IRLsend. Use when a landlord serves a 3-day (or state-specific) notice to pay rent or quit."
license: MIT
---

# 3-day notice to pay rent or quit

Use this skill when a landlord serves a 3-day (or state-specific) notice to pay rent or quit. It fills a standard 3-day notice to pay rent or quit with the user's own facts and has IRLsend print and mail
it by USPS. Making and editing the letter is free; mailing is paid on irlsend.com.

## Ask only for what is missing

Tenant names, rental address, rent due, period, who to pay, phone, where and how to pay. Also ask who signs it and, for anything tied to a state, which state.
Do not ask for street addresses: the user adds them on the letter page.

## Do it

1. Call `write_letter` with `letter_type: "pay-or-quit"`, `story` (what happened, in the user's words: names, amounts,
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

State rules: Written to the elements of California Code of Civil Procedure 1161; other states differ.

## The template (standard wording, example facts)

> To Jordan Lee, and all others in possession of 12 Oak Ave, Apt 3, Sacramento, CA 95814: Rent of $1,850 for December 2026 is past due. Within three days after you receive this notice, not counting Saturdays, Sundays and other judicial holidays, you must either pay the rent in full or give up possession of the premises. Pay to: Maria Gomez, phone [phone], at 40 Elm St, Sacramento, CA 95816, Monday to Friday, 9 am to 5 pm, by check or money order. If you do not pay or move out within that time, legal proceedings may be started to recover possession of the premises.

The tool writes the final letter; this shows the shape so you can tell the user what it will say.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `write_letter`, `revise_letter` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=l-payquit"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=l-payquit`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/letters/3-day-pay-or-quit-notice/
