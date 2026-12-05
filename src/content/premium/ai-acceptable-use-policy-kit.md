---
title: AI acceptable use policy and rollout kit
summary: A starter policy, an approved-tools list, a do and don’t table, a short training outline, and an acknowledgment form for a US office of 10 to 100 people.
tool: Multi-Tool
department: Leadership & Strategy
difficulty: Intermediate
timeToComplete: 90 min
publishedDate: 2026-12-05
teaserSlug: ai-use-policy-kit-preview
---

## Why this matters

A 10 to 100 person company does not need a 40-page AI manual. It needs one rule people can finish reading, a list of tools that are actually allowed, and a place to sign that they saw it. This kit is that packet, written so you can paste it into your handbook.

It is a draft for your counsel, your IT owner, and your HR owner. It is not your policy until they adopt it. It is not legal advice. The [disclaimer](/disclaimer/) is part of using this page. If you are in a regulated industry, or you handle health information, payment cards, or children’s data, stop and get advice before you adopt the template. This kit does not cover those regimes.

The free preview is [AI acceptable use policy, a free preview](/guides/ai-use-policy-kit-preview/). The shorter walkthrough already on the site is [Write a one-page team AI usage policy](/guides/team-ai-usage-policy/).

## What you’ll need

- The tools people already use, from a blame-free survey
- Whether the company is on Microsoft 365, Google Workspace, or both
- The person who can say “this is the rule” (often the owner, not the most enthusiastic user)
- A lawyer, if you want anyone to sign the acknowledgment. The form below is a draft, not a completed HR document.

## How to use the kit

1. Fill the brackets in the policy. Delete sections that do not apply. Do not add sections you will not enforce.
2. Put the approved-tools list on the same page as the policy, or one click away. A policy that says “see the intranet” and a dead link is not a list.
3. Walk through the training outline once, for an hour, with the people who touch customer or employee data.
4. Collect acknowledgments in the tool you already use for handbook updates. This site does not store them. There is no form backend here.
5. Put a 90-day reminder on the owner’s calendar. Tools change faster than handbooks.

Example, not a customer story: Northwind Office Co., a fictional 30-person firm on Microsoft 365, fills the template in one sitting and sends it to counsel before anyone is asked to sign. The names in the sample list are illustrations.

## Policy template

Copy this into your handbook and edit it. Lines in brackets are yours to replace.

```
AI acceptable use policy
[COMPANY NAME]
Adopted: [DATE]     Owner: [NAME AND ROLE]     Next review: [DATE]

1. Purpose
We use AI tools to draft, summarize, and organize work. A person is accountable for anything that leaves the company or goes into a record. AI output is a draft until that person checks it.

2. Who this covers
Employees and contractors who use company systems or handle company, customer, or employee information. Personal use of personal accounts, on personal devices, for personal tasks, is out of scope. Using a personal AI account for company work is not allowed.

3. Approved tools
Only the tools and plan types on the approved-tools list may be used for company work. If a tool is not on the list, do not put company information into it. Ask [OWNER] before trying a new tool. A browser extension, a meeting bot, and a Zapier or Make connection count as tools.

4. Data rules
Follow the do and don’t table attached to this policy.
Never put into an AI tool: passwords, API keys, multi-factor codes, payment card numbers, bank account numbers, or government identifiers.
Customer information, financials, and employee information go only into an approved business or enterprise plan, and only when you already have a work reason to see that information.
When you are testing a prompt, use fake or redacted examples.

5. Human review
A named person reviews anything before it is sent to a customer, filed as the company’s record, used in a hiring or firing decision, or posted in public under the company’s name. The reviewer is responsible for the facts. "The tool wrote it" is not a review.

6. Meeting notes and automations
A note-taker, a transcript, or an automation may run only where [OWNER] has allowed it. Do not add a bot to a customer or HR meeting unless that allowance covers it. Do not build an automation that sends email, moves money, or edits an employee record without a person confirming the action.

7. Accuracy and confidentiality
Check names, numbers, dates, and citations. Do not upload documents the company does not have the right to share with the vendor. Follow that vendor’s terms and our own contracts with customers.

8. If something goes wrong
If you paste the wrong file, connect the wrong account, or send an unchecked draft, tell [OWNER] the same day. You will not be punished for a prompt report made in good faith. Hiding it is the problem.

9. What we do not do
We do not use AI to make a final hiring, firing, or disciplinary decision.
We do not turn on a company-wide tool and skip this policy.
We do not share logins.

10. Changes
[OWNER] can update the approved-tools list without rewriting this whole policy. Material changes will be announced to the people they affect. This policy does not replace a contract, a privacy notice, or a security program.

Questions: [OWNER EMAIL]
```

## Approved-tools list

Keep this short enough to maintain. A tool with no named admin does not go on the list. The sample rows are illustrations. Delete them if they are not yours.

| Tool and plan | What it may be used for | What stays out | Admin | Status |
| --- | --- | --- | --- | --- |
| [Example] Microsoft 365, Business Standard, Copilot only if we buy it | Drafts in Word and Outlook for people who have a seat | Anything in the “never” row of the data table | [NAME] | Pilot / Approved / Retired |
| [Example] Google Workspace Business Standard, Gemini features we have actually seen in the admin console | Gmail and Docs drafts for the pilot group | Meet notes, until the pilot says otherwise | [NAME] | Pilot |
| [Example] ChatGPT Business workspace, not personal Plus | Drafts that do not belong in Microsoft or Google | Customer files, until a reviewer is named | [NAME] | Pilot |
| [Example] Zapier, company account | The Zaps listed in the automation register | Sending customer email unattended | [NAME] | Approved for the named Zaps only |
| Personal ChatGPT, Claude, Gemini, or Copilot logins | Not approved for company work | Company, customer, and employee information | — | Not approved |
| A new meeting bot or browser extension | Not approved until it is a row in this table | — | — | Not approved |

The automation register can be a second sheet: Zap name, owner, what it touches, whether it can send mail. If it is not on the register, it is not approved, even if it “only runs on one person’s login.”

## Data classification

Use this as the do and don’t table. Your counsel may need more rows. Do not shrink the “never” row to make a tool easier to try.

| Class | Examples | In an approved business AI plan | In a personal AI account | In a Zap or a meeting bot |
| --- | --- | --- | --- | --- |
| Never | Passwords, MFA codes, API keys, full payment card numbers, bank account numbers, government IDs, medical information, information a contract forbids you to upload | Do not enter | Do not enter | Do not enter |
| Restricted | Customer contracts and pricing, unpublished financials, employee files, security details of your own systems | Only with a work reason, a named reviewer, and the vendor’s business terms. Prefer the smallest excerpt that answers the question. | Do not enter | Only if that Zap or bot is on the approved list and the data class is written on that row |
| Internal | Ordinary internal mail, procedures, project plans that are not confidential | Yes, then a person checks the output | Do not enter | Yes, if the automation is on the register |
| Public or sample | Published pages, fake rows, redacted examples, prompts you are testing | Yes | Still no, if the account is being used for work. Use the company tool. | Yes |

“Restricted” does not mean “paste the whole file.” It means a person who already has access may use an approved plan for a defined task and must check the result.

## Training outline

One hour. The owner of the policy teaches it. Do not delegate the first session to a video.

### Before the session (15 minutes of the owner’s time, not the class)

- The adopted policy and the tools list are in the handbook.
- A sample of a bad prompt (a fake customer, a fake card number) and a cleaned-up version.
- The name of the person who receives same-day incident reports.

### Minute 0–10. Why there is a rule

People are already using these tools. The rule is so they know which login is allowed. Ask, without collecting a confession list on a slide, what kinds of work they wish were faster. Write those on a board. That is the training’s example set.

### Minute 10–25. The three data classes

Walk the table with three examples you invented:

- A password in a screenshot. Never.
- A customer’s statement of work. Restricted. Approved plan, reviewer, smallest excerpt.
- A public product description that needs a cleaner paragraph. Internal or public. Still the company tool, still a human edit.

### Minute 25–40. Live demo on sample content

Using the company account, draft one email from fake facts. Show the model inventing a detail that was not in the prompt. The point of the demo is the invention, not the fluent paragraph. Then show the same task with `[CONFIRM]` in the prompt and a person deleting a sentence.

Do not demo on a real mailbox.

### Minute 40–50. Automations and meeting bots

Show the register. A Zap that files a receipt is different from a Zap that emails a customer. A note-taker joins a meeting as a guest. If it is not on the list, it stays off.

### Minute 50–60. Acknowledgment and questions

People sign in the system you chose. Questions you cannot answer go to counsel or to the vendor’s current admin docs, not into a guess. Tell people the review date.

### What you do not need

A certification exam. A 30-slide tour of model names. A promise that the tool “does not train on your data” unless you have read the current vendor page that week and the plan on the list matches that page. Link the vendor page from the tools list instead of memorizing it.

## Employee acknowledgment

This is draft wording for your HR process. It is not a signed agreement until your counsel says the wording fits your state and your handbook. Do not collect these acknowledgments through Office AI Guide. Paste this into the tool you use for handbook updates, or into a printed page if that is how you already do it.

```
Acknowledgment of the AI acceptable use policy

Company: [COMPANY NAME]
Policy version: [DATE OF THE POLICY]

I have received the AI acceptable use policy and the approved-tools list dated [DATE].

I understand that:
- I will use only the tools and plan types on that list for company work.
- I will not put "never" data into any AI tool, automation, or meeting bot.
- AI output is a draft. I will check it before it is sent to a customer, filed as a company record, or used in a decision about a person's job.
- I will tell [OWNER] the same day if I paste the wrong information or connect the wrong account.
- The company can update the tools list. If I am not sure, I will ask before I try a new tool.

Name: [NAME]
Date: [DATE]

This acknowledgment is a record that I was given the policy. It does not change my other agreements with the company. It is not legal advice to me.
```

If your state or your existing handbook has a required way to roll out policy changes, use that way. This form does not override it.

## Rollout for a 10 to 100 person office

Week 1. Owner and the person who runs IT fill the tools list honestly, including the personal accounts people admitted to. Counsel gets the policy if anyone will sign it. Budget a real review, not a same-day signature party.

Week 2. Pilot group uses only the approved rows for a week and writes down what the list got wrong. Fix the list. A list that forbids the tool everyone must use will be ignored.

Week 3. One-hour training, in two sessions if people cannot all stop at once. Acknowledgments go out after the session, not before, so “I received it” means they had a chance to hear the never-enter examples.

Week 4. Owner reads the incident path once, by sending a test note to themselves, so the mailbox is real. Calendar a 90-day review.

Microsoft 365 shops should do this alongside Copilot seat assignment, not after every seat is already on. Google Workspace shops should do it alongside the [Gemini rollout draft](/premium/google-gemini-workspace/). The policy is the same either way. The approved-tools rows are the part that changes.

## Team Safety & Privacy Note

- Do not paste the current employee handbook, a customer list, or payroll into a chatbot to “clean up” this template. Edit it in the document.
- The acknowledgment is a draft. Have counsel review it before you require a signature.
- Store the signed copies where you store other handbook acknowledgments, with the same access limits.
- When a vendor changes plan names, update the tools list. The policy’s “never” row does not need a rewrite for that.
- Office AI Guide does not sign this for you, does not store the forms, and is not your HR department.
