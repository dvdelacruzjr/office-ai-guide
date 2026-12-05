---
title: Google Gemini for Google Workspace
summary: A rollout guide for a US office of 10 to 100 people — what Gemini does in the Workspace apps, which admin switches exist, a 30-day plan, role prompts, and how this differs from Microsoft 365 Copilot.
tool: Multi-Tool
department: Leadership & Strategy
difficulty: Intermediate
timeToComplete: 90 min
publishedDate: 2026-12-05
teaserSlug: gemini-workspace-rollout-preview
---

## Why this matters

This playbook is for a US company of about 10 to 100 people whose files already live in Google Workspace. Gemini, for that company, is a set of features inside Gmail, Docs, Sheets, Meet, and Drive, plus the Gemini app. It is not automatically the same set of buttons on every edition, and the admin screen a Business plan shows is not the Enterprise screen.

If your office lives in Microsoft 365 instead, read the Copilot section at the end before you plan a Gemini rollout. You probably want the other product.

The free preview is [Google Gemini for Google Workspace, a free preview](/guides/gemini-workspace-rollout-preview/).

## What you’ll need

- A verified Workspace domain. Google’s business-editions article says some features are missing if you only signed up with an email address and never verified the domain.
- The edition name from the billing page: Business Starter, Business Standard, or Business Plus. Those editions are for organizations of up to 300 users, which covers this playbook’s 10 to 100 seats.
- An admin, and a pilot group of about five people who will use sample content for two weeks
- The links in this guide open. They are the source of truth when a sentence here goes stale.

## What your edition includes

Google’s [Business editions](https://knowledge.workspace.google.com/admin/getting-started/editions/business-editions) page was last updated December 3, 2026. It listed these USD prices per user per month:

| Edition | Flexible plan | Annual or fixed-term plan |
| --- | --- | --- |
| Business Starter | $8.40 | $7 |
| Business Standard | $16.80 | $14 |
| Business Plus | $26.40 | $22 |

The page says the annual or fixed-term price is billed annually or monthly depending on your region, your subscription type, and how you signed up, and that amounts may be shown in local currency. As of December 2026, check current pricing on that page before you quote it internally.

On features, that page says Business Starter includes the Gemini app, and Business Standard adds “the Gemini AI assistant in Gmail, Docs, Meet, and more,” plus an AI research assistant. Business Plus includes what Standard includes, and adds Vault and stronger endpoint controls. Storage figures on the same page: 30 GB pooled per user on Starter, 2 TB on Standard, 5 TB on Plus, with a note that pooled storage is granted in stages and can depend on a payment posting.

Which specific button exists is a second table. [Get started with Google Workspace with Gemini](https://support.google.com/docs/answer/13952129) compares features by edition. When this draft was checked, that table listed, among other rows:

- Gmail Help me write, Proofread, AI Overview for email threads, and Summarize and draft emails on Business Starter, Standard, and Plus
- Gmail AI Inbox and Help me schedule on Business Standard and Plus, not on Starter
- Calendar Help me schedule, and Chat’s Ask Gemini and conversation summaries, on Business Standard and Plus

Docs, Sheets, Drive, and Meet have their own rows on that page, and the cells are easy to misread in a summary. Open the table for the button you care about. Do not tell a Starter customer they have AI Inbox.

Google’s January 2025 note, linked from [Gemini features now included in Workspace subscriptions](https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/gemini-ai-features-now-included-in-google-workspace-subscriptions), says the old Gemini Business and Gemini Enterprise add-ons are no longer the way these features are sold, and that the feature set depends on edition. If a reseller still quotes an add-on, ask them to point at this help article.

## What Gemini does in the apps

Descriptions below are the ones Google publishes on the get-started article. Availability still depends on the edition table.

### Gmail

Help me write drafts or rewrites from a prompt. AI Overview summarizes a thread. Summarize and draft answers a question about the mail you are allowed to see. Suggested replies and proofread are editing aids. AI Inbox and Help me schedule are the features the edition table reserved for Standard and Plus when this draft was written.

A person still sends the email. The pilot rule is that Gemini may draft and may not be the last eyes on a message to a customer.

### Docs

Help me write and “summarize this document” are the everyday uses. Google also describes image generation, audio generation, and “help me create” for Docs. Treat generated images and audio as optional. The office rollout does not depend on them. Anything Gemini inserts becomes a normal document. Your sharing settings apply to that document.

### Sheets

Google describes an AI function that generates, summarizes, or categorizes text in cells, enhanced smart fill that completes a column from examples, and prompts that build tables or pull insights from the sheet. The function is only as good as the cells you point it at. It does not know your chart of accounts unless those labels are in the sheet. A finance lead checks any number before it is pasted into a report.

### Meet

Google describes “Take notes for me,” which writes notes into a document, “Ask Gemini in Meet,” translated captions, speech translation, and studio audio and video options. Notes are the feature that changes the record of a meeting. Turn the pilot on for internal meetings with a label in the invite, not for HR or customer calls, until you have a rule.

### Drive

The side panel can answer questions about a file you can already open, including PDFs where that feature is on for your edition. Google’s privacy hub says Gemini will not retrieve a file the user cannot access. If an IRM rule blocks download, copy, or print, the hub says Gemini will not retrieve that file for the user. Client-side encryption is also described as blocking Gemini, because Google cannot read the contents.

The hub also says that when a file is shared outside the domain, or came from outside the domain, cross-application grounding from Drive and Gmail is off by default and the side panel warns you. Users can change search settings. That is a staff-training point, not a reason to relax sharing.

## Admin setup and data protection

Work through these in order. Skip a step if the screen is not in your edition, and write down that it was not there.

### 1. Confirm the edition and the domain

Admin console, Account, and the billing or subscription page. Write down the edition and whether the domain is verified. Unverified email-only signups are a different, thinner product. Google says so on the business-editions page.

### 2. Do not follow an Enterprise click-path on a Business plan

[Manage access to Gemini in Workspace services](https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/manage-access-to-gemini-features-in-workspace-services) says the per-service feature-access panel (Gmail, Calendar, Drive and Docs, Meet, Chat, and others) is supported on Enterprise Standard and Enterprise Plus, and on certain education editions. Business editions are not in that supported list. The article also says the default is on, that the Gemini Settings administrator privilege is required where the panel exists, and that you can limit a setting to an organizational unit.

It says turning Gemini off for Drive does not stop Gmail’s Gemini from answering about a Drive file the user can open. Plan on access being “whatever this person can already open,” not “whichever app switch I remember.”

For a Business edition, the get-started FAQ says an admin can turn off the Gemini app, turn off Gemini Notebook as an additional service, and stop users from letting Google AI take notes in Meet, and that users need smart features on for Gemini in the Workspace apps. Look for those controls. If a blog tells you to open a menu you do not have, believe the console.

### 3. Read the privacy hub once, with the admin

[Generative AI in Google Workspace Privacy Hub](https://knowledge.workspace.google.com/admin/generative-ai/generative-ai-in-google-workspace-privacy-hub), updated October 6, 2026, is the page to hand the owner. The commitments it states:

- Interactions stay in the organization. Content is not shared outside it without permission.
- Prompts, Workspace content, and responses are not used to train generative models outside the domain without permission.
- Gemini only uses Workspace content the user is allowed to open.
- Inserted text in Gmail or Docs is ordinary Workspace data, covered by your existing retention and DLP once it is inserted.
- Gemini in Workspace prompts and responses are kept from 90 days to indefinitely, as the admin sets, and users can delete conversations unless an admin forbids it. History is per app. Other people in a shared file do not see your side-panel chat.
- The Gemini app (gemini.google.com) is a different retention story. The hub says admins control whether those chats are saved and for how long, with its own defaults. Do not describe the app and the side panel as one switch.

### 4. Sharing, labels, and DLP where you have them

Before the pilot, look at Drive shares set to “anyone with the link.” Gemini will treat those files as visible to that user, and the hub describes an out-of-domain warning. Fix the shares. That is more useful than a new policy paragraph.

[DLP for Gemini](https://knowledge.workspace.google.com/admin/security/about-dlp-for-gemini) can block Gemini from using a source or can audit only. The article says it can cover Drive, and Chat and Gmail in beta, and that services it does not name are not covered by that rule. It does not, in the section this draft relies on, promise the feature on every Business edition. If you do not see the rule builder, you do not have this control. Vault, which Business Plus lists, is retention and export. It is not a substitute for deciding what people may paste into a prompt.

### 5. Write the five-line staff rule

Use the [policy kit](/premium/ai-acceptable-use-policy-kit/) if you want the long form. For this rollout, five lines are enough to start:

- Work account only
- Edition we pay for, and the apps in the pilot
- Never paste passwords, payment cards, or employee medical information
- Customer and finance files only if the person already has access and a reviewer is named
- Meet notes off unless the invite says the meeting is in the pilot

## A 30-day rollout

This is a plan for one office, not a transformation program. Example timing, not a case study.

### Days 1–5. Inventory

Write down the edition, the seat count, who is admin, and which teams keep customer mail in Gmail. Ask staff which AI tools they already use. You want the personal accounts on a list so you can tell people what replaces them. Pick five pilot users who answer email all day. Give them a shared doc called “Gemini pilot notes” and a rule that real customer attachments stay out of experiments.

### Days 6–10. Gmail and Docs, sample content

Each pilot user runs three tasks on non-sensitive mail and a doc they could publish:

1. Summarize a long internal thread.
2. Draft a reply and edit every sentence before imagining they would send it. They do not send it.
3. Ask Docs to outline a procedure they already know, then mark what it invented.

They log misses in the pilot doc. You are scoring the habit, not the model.

### Days 11–15. Sheets and Drive

One finance or ops person tries the AI function on a copy of a sheet with fake rows. One person asks the Drive side panel about a PDF that is already internal and not confidential. If either result is confident and wrong, that goes in the pilot doc in the person’s words.

### Days 16–20. Meet, only if you want notes

Pick two internal meetings. Say out loud that notes are on. Read the document afterward and compare it to what people remember. If the admin control to disable “take notes for me” exists on your edition, decide now whether the rest of the company may turn it on. If the control does not exist, the staff rule is the control.

### Days 21–25. Fix sharing, then decide

An admin looks at link-shared files the pilot users touched. Tighten the ones that should not be public. Decide whether the pilot group keeps using Gemini, and whether a second group may start. Do not flip the whole domain because the pilot liked one summary.

### Days 26–30. Write it down

Add five lines to the handbook. Name the owner of the rule. Put a reminder on the calendar for 90 days, because the edition table will move.

> **Tip:** The pilot doc is the training material. A slide deck that repeats Google’s marketing page is not.

> **Watch out:** Turning on a 100-person domain “to see” is not a pilot. You will not read the output, and you will not know which shares were already too wide.

## Role prompt library

Use these inside the Workspace side panel or the Gemini app on a work account. Replace the brackets. Delete any line you cannot fill without a real customer file. The first run uses sample content.

### Sales

```
Summarize this thread for a salesperson who was not on it.

Include only:
- What the customer asked
- What we already promised, quoted from the thread
- Open questions
- A draft reply under 120 words

If a price or a date is not in the thread, write [CONFIRM]. Do not invent a discount.

Thread:
[PASTE A REDACTED THREAD OR USE THE OPEN EMAIL]
```

```
From the notes below, draft a follow-up email.

Customer: [NAME OR "the buyer"]
What they cared about: [NOTES]
Next step we can actually do: [NEXT STEP]

Under 150 words. No superlatives. No claim that is not in the notes.
```

### Admin and operations

```
Turn these bullets into a one-page internal procedure.

Process: [NAME]
Bullets:
[PASTE BULLETS THAT CONTAIN NO PASSWORDS OR CUSTOMER LISTS]

Include purpose, steps, who does each step, and what to do if a step fails. Mark anything missing as [CONFIRM].
```

```
I am looking at this meeting agenda. List the decisions we still need to make, and the facts we do not have yet.

Agenda:
[PASTE AGENDA]

Do not add decisions that are not implied by the agenda.
```

### Finance

```
These rows are fake sample data for a cleanup test. Do not treat them as the company's books.

Columns: [NAMES]
Rows:
[PASTE FAKE ROWS]

List data problems, suggest a formula or a menu step for each, and say what a reviewer should check before anyone trusts the column. Do not invent transactions.
```

```
Explain this vendor invoice in plain language for a non-accountant.

Paste only the line items and the total, not the bank account:
[PASTE LINE ITEMS]

Say what is unclear. Do not guess at tax treatment.
```

### HR

```
Draft a job post from these facts. Do not add requirements I did not list.

Role: [TITLE]
Must-have: [LIST]
Location: [ONSITE / HYBRID / REMOTE]
Pay, only if I wrote it here: [PAY OR "do not mention pay"]

Plain language. Flag anything you assumed.
```

```
Rewrite this internal announcement so it is shorter and concrete.

Announcement:
[PASTE TEXT WITH NAMES REMOVED IF IT IS A REAL ONE]

Do not add benefits or deadlines that are not in the text.
```

HR prompts do not get performance reviews, medical notes, or investigation files. Those stay out of the pilot entirely.

## Gemini and Microsoft 365 Copilot

Use the suite you already run. Buying both for a 40-person office in the same quarter is how you get two admin consoles and no rule.

| Question | Gemini in Google Workspace | Microsoft 365 Copilot |
| --- | --- | --- |
| Where the work already is | Gmail, Docs, Sheets, Meet, Drive | Outlook, Word, Excel, Teams, SharePoint |
| How it is sold | Included with Workspace editions, with the feature set depending on edition. Google’s help center says the old Gemini add-ons are no longer the purchase path. | Sold as its own Copilot license or a Microsoft 365 plan that includes Copilot. Confirm the current offer. |
| Where to read the price | [Business editions](https://knowledge.workspace.google.com/admin/getting-started/editions/business-editions) | [Microsoft Copilot business pricing](https://www.microsoft.com/en-us/copilot/pricing/business) |
| What the vendor says about training | Google’s privacy hub: not used to train models outside your domain without permission | Microsoft’s [Copilot privacy documentation](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy): prompts, responses, and data accessed through Microsoft Graph are not used to train foundation models. Re-read the page. It is the source, not this table. |
| What goes wrong in a small office | Files shared to “anyone with the link,” and a Business admin looking for an Enterprise switch that is not there | SharePoint sites shared too widely, so Copilot can see whatever the user can already open |

A mixed company (design in Google, finance in Microsoft) should pilot the assistant in the suite where the sensitive daily work is, not in both, until one pilot has a written result.

## Team Safety & Privacy Note

- Work account, verified domain, known edition.
- Personal Google AI plans are a different terms set. Do not use them for customer files.
- Side-panel history and the Gemini app do not follow one retention knob. Read the privacy hub before you promise employees that chats disappear.
- Meet notes and Drive Q&A are in-scope for data that person can already open. Shrink sharing first.
- This playbook is not a security audit. DLP and Vault depend on edition. If the menu is missing, the control is missing.
