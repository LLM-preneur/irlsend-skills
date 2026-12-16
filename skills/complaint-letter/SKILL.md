---
name: complaint-letter
description: "Write and mail a complaint letter by USPS (First-Class, Certified Mail with tracking, or with a return receipt) through IRLsend. Use when the user complains to a company about a product or service and asks for a fix or refund."
license: MIT
---

# Complaint letter

Use this skill when the user complains to a company about a product or service and asks for a fix or refund. It fills a standard complaint letter with the user's own facts and has IRLsend print and mail
it by USPS. Making and editing the letter is free; mailing is paid on irlsend.com.

## Ask only for what is missing

The company, what you bought or used and when, what went wrong, what you want. Also ask who signs it and, for anything tied to a state, which state.
Do not ask for street addresses: the user adds them on the letter page.

## Do it

1. Call `write_letter` with `letter_type: "complaint"`, `story` (what happened, in the user's words: names, amounts,
   dates, account or claim numbers, deadlines), and `state`, `recipient_name`, `sign_name` when known. If the user
   named a mail class or extras, pass `mail_class` (first_class, certified, certified_rr, registered) and `extras`
   (color, double_sided, return_envelope).
2. Share `letter_url`. On that page the user reads and edits the text, adds the recipient's and their own address,
   picks the mail class, sees the PDF and pays. Facts the letter still needs show in [brackets] there.
3. For changes, call `revise_letter` with the code and the change in plain words.
4. "Was it mailed?" Call `check_postcard_order` with the code (it works for letters; certified letters get USPS
   tracking).

First-Class ($1.99) is usually enough; offer Certified ($10.99) if the user wants proof. Prices: First-Class $1.99, Certified $10.99, Certified with electronic return receipt
$14.69, Registered $33.69; one sheet included, $0.19 each sheet after. Printing, envelope and postage
included.

It is a standard letter with the user's facts, not legal advice: say so once.

## The template (standard wording, example facts)

> On November 3, 2026, I bought a washing machine from your Bellevue store, order 88213. It stopped working after nine days. I have already called customer service twice. To resolve this, I am asking for a full refund of $649 by December 31, 2026. I have enclosed copies of my records. Thank you for your prompt attention.

The tool writes the final letter; this shows the shape so you can tell the user what it will say.

## Rules

- Never ask for, repeat or pass a street address, phone number, fax number or email to a tool. The user types those on
  the irlsend.com page, where they also see the result and pay.
- Never promise a delivery date.
- Share the link the tool returns; that page is where the user checks, adds addresses and pays.

## If the IRLsend tools are not connected

This skill uses `write_letter`, `revise_letter` and `check_postcard_order` from the IRLsend MCP server (remote, free to connect, no API key). If those tools are not
available, connect the server, then continue:

- Claude Code: `claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp?via=l-complaint"`
- Cursor, Windsurf, VS Code, Gemini CLI or any MCP client: add a remote (Streamable HTTP) server named `irlsend` with
  the URL `https://mcp.irlsend.com/mcp?via=l-complaint`
- Claude or ChatGPT apps: add a custom connector with the same URL.

If the user cannot connect a server, send them to the page linked below to do it there.

Page: https://irlsend.com/letters/complaint-letter/
