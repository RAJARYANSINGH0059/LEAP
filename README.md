# LEAP: Learner Entry & Academic continuity Pathway (design prototype)

**Team LEAP** (FITT x Microsoft AI Hackathon, Unnati AI 2.0, Theme 1): Raj Aryan Singh (team lead), Mohit Sharma, Aman Kumar, Nishant Kumar Goyal.

A first-week decision-support tool for the teacher who receives a child who changes schools mid-year. It turns short diagnostic evidence into an evidence map and a teacher-approved bridge plan.

**Live prototype:** https://rajaryansingh0059.github.io/LEAP/

## Status: read this first
- This is a **design prototype on synthetic data**. Learners shown are invented. It is **not for classroom use**.
- The curriculum map, diagnostic tasks and Hindi activity drafts are **invented samples, unreviewed** by a teacher or native speaker.
- The diagnostic **flags** a possible gap. It does not prove mastery. No learning gains are claimed.

## How it works
- **Rules decide mastery**, from recorded evidence. No AI model sets a status.
- A report card that says "covered" is shown as **unverified**, not as mastery.
- An unclear answer goes to **teacher review** and is never marked wrong.
- Every status cites the evidence behind it. The teacher approves every plan item.
- AI is meant to draft activities in Hindi or the home language. In this prototype those drafts are sample text. Native speakers must rate AI text before use.

## Run it
Open `index.html` in a browser. It works offline, needs no install, and sends nothing anywhere. Functional mode lets you paste your own curriculum map and diagnostic bank.

## Privacy
Use anonymous learner codes only. Do not enter names, phone numbers or emails. The page stores nothing and sends nothing.

## Limits
Tested in Chromium only. The rule engine is a port of a tested reference implementation that is not included in this repository. Printing, download and clipboard behaviour depend on your browser.

## Licence
No open-source licence has been granted yet. All rights are reserved by the team until it agrees one.
