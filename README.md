# IRLsend skills

Agent skills for the paperwork people search for most: free fax online, fax from an iPhone or a computer, IRS fax
numbers, how to send certified mail, eviction notices, resignation, cease and desist, security deposit demand letters,
and what to write in a sympathy, birthday or thank-you card (then mail it).

Agent skills for real-world paperwork: write and mail a letter by USPS (certified mail with tracking and return
receipt), fax a form to the IRS without a fax machine, or design and mail a real postcard. Each skill holds the template
and the steps, and does the work through the IRLsend MCP server, so it works in Claude Code, Cursor, Codex, Copilot,
Gemini CLI and any agent that reads SKILL.md files.

## Install

```
npx skills add LLM-preneur/irlsend-skills
```

or copy a folder from `skills/` into your agent's skills folder (for Claude Code: `~/.claude/skills/`).

The skills call the IRLsend MCP server. If your agent does not have it yet, each skill tells it how to connect:

```
claude mcp add --transport http irlsend "https://mcp.irlsend.com/mcp"
```

## Skills

| Skill | Kind | Use it when |
| --- | --- | --- |
| [send-a-fax-online](skills/send-a-fax-online/SKILL.md) | Fax | The user needs an online fax service to send a document (a lease, a form, a signed contract) to a US or Canadian fax number and has no fax machine |
| [resignation-letter](skills/resignation-letter/SKILL.md) | Letter | The user resigns from a job (letter of resignation) and wants a formal letter, mailed or kept on record |
| [holiday-cards](skills/holiday-cards/SKILL.md) | Postcard | The user sends holiday or Christmas cards to clients, staff, family or friends, one or a whole list |
| [sympathy-card](skills/sympathy-card/SKILL.md) | Postcard | The user asks what to write in a sympathy or condolence card, or wants to send one by mail after a loss (a mother, father, pet, coworker) |
| [eviction-notice](skills/eviction-notice/SKILL.md) | Letter | A landlord gives a tenant a written eviction notice to pay overdue rent or leave |
| [free-fax-online](skills/free-fax-online/SKILL.md) | Fax | The user wants to send a fax free (free fax online, free fax website, fax documents online free) to a US or Canadian number |
| [cease-and-desist-letter](skills/cease-and-desist-letter/SKILL.md) | Letter | Someone must stop calls, harassment, use of the user's work or name, or another behavior |
| [thank-you-card](skills/thank-you-card/SKILL.md) | Postcard | The user wants to send a thank-you card by mail (wedding, baby shower, graduation, teacher, funeral, a gift) or asks what to write in one |
| [employment-verification-letter](skills/employment-verification-letter/SKILL.md) | Letter | An employer confirms that someone works there (proof of employment for a landlord, lender or agency) |
| [birthday-card](skills/birthday-card/SKILL.md) | Postcard | The user asks what to write in a birthday card, or wants a real birthday card mailed to someone (mom, a friend, a coworker) |
| [send-certified-mail](skills/send-certified-mail/SKILL.md) | Letter | The user asks how to send certified mail, what certified mail costs, or wants a letter mailed by USPS Certified Mail with tracking or a return receipt, without going to the post office |
| [demand-letter](skills/demand-letter/SKILL.md) | Letter | Someone owes money (a contractor, a former client, a seller) and the user wants a demand letter for payment before small claims court |
| [debt-validation-letter](skills/debt-validation-letter/SKILL.md) | Letter | A debt collector contacted the user and they want proof the debt is theirs |
| [character-reference-letter](skills/character-reference-letter/SKILL.md) | Letter | The user vouches for someone, for a court, a judge, a landlord or an employer |
| [apology-letter](skills/apology-letter/SKILL.md) | Letter | The user wants to apologize in writing to a person, a customer, a neighbor or a school |
| [fax-from-phone](skills/fax-from-phone/SKILL.md) | Fax | The user wants to fax from their iPhone or Android phone with no fax app |
| [send-a-postcard](skills/send-a-postcard/SKILL.md) | Postcard | The user wants to send a postcard (a custom postcard, a photo postcard, a postcard from their phone) to someone in the US, or abroad as a 4x6 |
| [notice-to-vacate](skills/notice-to-vacate/SKILL.md) | Letter | A tenant tells the landlord they are moving out (30 day or 60 day notice to landlord) |
| [fax-from-computer](skills/fax-from-computer/SKILL.md) | Fax | The user wants to fax from a PC, Mac or laptop (fax from computer free, fax a PDF) |
| [irs-fax-numbers](skills/irs-fax-numbers/SKILL.md) | Fax | The user asks for an IRS fax number (for a form, a notice reply, or their state) and wants to send it |
| [interview-thank-you-card](skills/interview-thank-you-card/SKILL.md) | Postcard | The user had a job interview and wants a thank-you card to arrive by mail |
| [get-well-card](skills/get-well-card/SKILL.md) | Postcard | Someone is sick, injured or recovering from surgery and the user wants to send a card |
| [lease-termination-letter](skills/lease-termination-letter/SKILL.md) | Letter | A tenant or landlord ends a lease early or at its end |
| [social-security-fax](skills/social-security-fax/SKILL.md) | Fax | The user must fax forms or proof to a Social Security office (SSA-561, SSA-44, medical or income proof) |
| [security-deposit-demand-letter](skills/security-deposit-demand-letter/SKILL.md) | Letter | A landlord has not returned a security deposit after move-out |
| [pay-or-quit-notice](skills/pay-or-quit-notice/SKILL.md) | Letter | A landlord serves a 3-day (or state-specific) notice to pay rent or quit |
| [mail-a-letter](skills/mail-a-letter/SKILL.md) | Letter | The user wants any letter printed and mailed by USPS from their phone or computer, First-Class, Certified or Registered, in the US or abroad |
| [landlord-reference-letter](skills/landlord-reference-letter/SKILL.md) | Letter | A landlord vouches for a past or current tenant for a new landlord |
| [thank-you-for-your-business-card](skills/thank-you-for-your-business-card/SKILL.md) | Postcard | A business owner, agent or freelancer wants to thank a client or customer by real mail |
| [anniversary-card](skills/anniversary-card/SKILL.md) | Postcard | The user asks what to say in an anniversary card or wants one mailed (a partner, parents, friends) |
| [hardship-letter](skills/hardship-letter/SKILL.md) | Letter | The user cannot pay a loan, mortgage, rent or bill on time and asks for a payment plan or relief |
| [goodwill-letter](skills/goodwill-letter/SKILL.md) | Letter | The user wants a lender to remove a late payment from their credit report |
| [jury-duty-excuse-letter](skills/jury-duty-excuse-letter/SKILL.md) | Letter | The user asks the court to excuse or postpone jury duty (work, health, travel, caregiving) |
| [late-rent-notice](skills/late-rent-notice/SKILL.md) | Letter | A landlord reminds a tenant that rent is late, with the late fee from the lease |
| [proof-of-residency-letter](skills/proof-of-residency-letter/SKILL.md) | Letter | A landlord or homeowner confirms that someone lives at their address (for a school, DMV or bank) |
| [real-estate-postcards](skills/real-estate-postcards/SKILL.md) | Postcard | A real estate agent mails just listed, just sold or farming postcards to a neighborhood or client list |
| [credit-dispute-letter](skills/credit-dispute-letter/SKILL.md) | Letter | An item on a credit report is wrong and the user wants a credit bureau (Equifax, Experian, TransUnion) to fix it |
| [complaint-letter](skills/complaint-letter/SKILL.md) | Letter | The user complains to a company about a product or service and asks for a fix or refund |
| [rent-increase-letter](skills/rent-increase-letter/SKILL.md) | Letter | A landlord tells a tenant the rent will go up |
| [send-registered-mail](skills/send-registered-mail/SKILL.md) | Letter | The user needs USPS Registered Mail (the most secure class, signed for at every step) for a letter or legal notice |
| [irs-2848-8821-fax](skills/irs-2848-8821-fax/SKILL.md) | Fax | The user faxes a power of attorney (Form 2848) or tax information authorization (Form 8821) to the IRS CAF unit |
| [fax-medical-records](skills/fax-medical-records/SKILL.md) | Fax | The user must fax medical records, a records release, an FMLA form or a prescription form to a clinic, doctor or insurer |
| [cancel-gym-membership-letter](skills/cancel-gym-membership-letter/SKILL.md) | Letter | The user must cancel a gym membership or subscription in writing or by mail |
| [insurance-appeal-letter](skills/insurance-appeal-letter/SKILL.md) | Letter | An insurer denied a claim and the user appeals |
| [medical-records-request-letter](skills/medical-records-request-letter/SKILL.md) | Letter | The user asks a doctor, hospital or clinic for copies of medical records |
| [irs-ss4-fax-ein](skills/irs-ss4-fax-ein/SKILL.md) | Fax | The user applies for an EIN (employer identification number) by fax with Form SS-4 |
| [irs-form-2553-fax](skills/irs-form-2553-fax/SKILL.md) | Fax | The user elects S corporation status and faxes Form 2553 |
| [irs-4506t-fax](skills/irs-4506t-fax/SKILL.md) | Fax | The user requests a tax return transcript by fax with Form 4506-T |
| [employee-appreciation-card](skills/employee-appreciation-card/SKILL.md) | Postcard | A manager thanks an employee, marks a work anniversary or welcomes a new hire, mailed to their home |
| [sales-follow-up-postcard](skills/sales-follow-up-postcard/SKILL.md) | Postcard | The user met a lead or prospect and wants them to remember it with a card in the mail |

## What it costs

Writing a letter, designing a card and preparing a fax are free. Mailing and faxing are paid on irlsend.com, where the
user adds addresses and sees the result first:

| | Price |
| --- | --- |
| Letter, First-Class | $1.99 |
| Letter, Certified Mail | $10.99 |
| Certified with electronic return receipt | $14.69 |
| Each sheet after the first | $0.19 |
| Fax, up to 5 pages | $0.89 ($0.09 each page after) |
| Fax, up to 3 pages plus a cover page, one a day | Free at irlsend.com/fax/free/ |
| Postcard | shown on the card page |

## Use it as a Claude plugin

This repository is also a Claude Code plugin: it adds all the skills and connects the IRLsend MCP server
(`.mcp.json`), so nothing else needs setting up.

```
/plugin marketplace add LLM-preneur/irlsend-skills
/plugin install irlsend@irlsend
```

## What the plugin sends, and where

- It connects one remote MCP server, `https://mcp.irlsend.com/mcp` (IRLsend, run by Vela Partners Management LLC). It
  runs no hooks, scripts or local programs.
- When you ask for a letter, fax or card, the agent sends the server what the tool needs: the kind of letter or card,
  your story or message in your words, first names, the sign-off, an IRS form number and a US state. The server
  returns a link to a page on irlsend.com.
- Street addresses, phone numbers, fax numbers and emails are never sent to the server: you type them on irlsend.com,
  where you see the result and pay. Nothing is mailed or faxed until you pay there.
- Privacy policy: https://irlsend.com/privacy/

Letters are standard letters filled with the user's facts, not legal advice.

## License

MIT. IRLsend is run by Vela Partners Management LLC. https://irlsend.com
