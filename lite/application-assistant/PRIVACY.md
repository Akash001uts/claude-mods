# Privacy: application-assistant (lite)

Last updated 11 December 2026.

application-assistant runs on your own computer inside Claude Code. Nothing of mine runs for it anywhere else, and it doesn't
collect anything or send anything to me. This lite version has no code: it's instructions Claude follows with its
normal tools.

## What it reads

- Your profile, which you build at setup: your name and contact details, work rights, study and grad dates, the places
  and role types you want, target companies, and facts you don't want claimed.
- Your resumes, cover letters and application tracker.
- Job postings, from company job boards, job sites with open APIs and web searches.
- Your inbox, only through the Gmail or Outlook connector you pick, and only to find application emails and the daily
  digest.

## What it stores, and where

- In your applications folder, on your computer: the application packs (resume copies, cover letters,
  `Application_Brief.md`) and your tracker.
- In `~/application-assistant/`: your profile (`profile.md`), its folder, scan times and review day (`state.json`),
  your reminders (`reminders.json`), and the daily digests and the list of roles already seen (`digests/`).
- In your personal instructions file for Claude (the one Claude reads in every session), only if
  you say yes at setup: a short marked block naming your applications folder, so Claude gives the rundown at the start
  of a session there.

## Who it's shared with

- Anthropic, through Claude Code: what Claude reads to check roles and write packs, the same as any other file you
  open with Claude, under the same account terms and privacy rules Anthropic applies to your other Claude sessions.
- Anthropic's cloud, if you say yes to the daily scan: the scheduled routine's prompt holds the parts of your profile
  the scan needs (role types, places, target companies, dates), because the routine can't read your files.
- Job boards and search: the scan sends searches (company names, role types and places), never your name or resume.
- Your email provider, through your own connector: the routine emails you a daily digest, and the check reads
  application emails.
- Employers, only when you ask it to fill a form: Claude types your details into the employer's application page in
  your own Chrome. It asks before entering personal details, never enters ID numbers, and never submits.
  Nothing reaches the employer until you submit.
- Nobody else.

## How long it's kept

Until you delete it. Delete your applications folder and `~/application-assistant/`, delete the scheduled
routine if you made one, and remove the `application-assistant` block from your personal instructions file for Claude
if you added it (or ask Claude to).

## Contact

Contact me, Akash Bhatnagar (the author named on this plugin's directory listing), through that listing.
