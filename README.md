# ECW Local-First Journal (prototype)

**Status:** v1, a solo, offline, local-first prototype. It is seeded with sample data (Demo PIN: `1234`), with zero cloud and zero tracking.

A private, offline journal for people living with trauma, built by Ethos Creative Works. No accounts, no cloud, and nothing shared unless the user chooses to export or show it.

> **For adults 18 and over. Early prototype, so please use sample data only.** It has not been tested with real users, or reviewed by a clinician or an outside security expert.
>
> **If you need help now (US):** call or text **988**. Veterans can call 988 and press 1. In immediate danger, call 911. This app does not contact anyone for you.

## Try it

1. Download `index.html`.
2. Open it in any modern browser. There is nothing to install.
3. Enter the demo PIN: `1234`.

The demo uses made-up data and is not encrypted. Click **Start My Own Journal** to choose a passphrase and see the encrypted version. There is no passphrase reset.

## Privacy

Your pain is not evidence. The chat bot can't report you, a therapist sees only what you approve, and we never receive your entries. Read the full [Privacy Promise](PRIVACY.md), including what it can't protect against.

## Ideas behind it

- **Your words stay yours.** Nobody in your circle can see, edit, dispute, or close a Friction Point, no matter who they are to you.
- **No red flags for quiet days.** Gaps show in a neutral color, and you can fill them in later or leave them.
- **A slip doesn't erase progress.** Tracking can be paused, and logged days stay on the board.
- **Works alone.** Adding people is optional, and everyone starts with zero access.
- **Nothing is final until you say so.** The chat bot drafts an entry in your exact words, and it goes to your archive only if you say yes.

## What works now

- Day, Week, Month, and Year views, with quiet stretches you can fill in later
- A 60-minute session with a live bar showing writing and quiet time
- One question at a time (feelings, today, good things, moving forward), always skippable
- Drafts in your own words that wait for your okay: Save, Edit, Hold for Review, or Delete
- My Archive, with search and filters for every entry you chose to save
- Journal chat with simple scripted replies (no AI, and keyword matching will miss things)
- Friction Points, outlets, and plain-language substance tracking
- Therapist Bulletins with dated follow-up notes
- Journals encrypted on the device with a passphrase (AES-256-GCM, with a PBKDF2-SHA-256 key at 600,000 rounds)
- Password-encrypted backup files and restore
- Lock screen, Quick Exit, full data wipe, and a 988 button that works while locked
- Auto-lock after inactivity (Off, 5, 15, or 30 minutes; 5 by default). Time with the screen off or the tab hidden counts, and printing pauses it

## Still to do

- [ ] Get an outside security review
- [x] Lock automatically after a while away
- [ ] Make the remaining reset tools interactive (only the breathing dot works today)
- [ ] Get review from a clinician and from people with lived experience

## Problems found and fixed in testing

- The 988 button did nothing on the lock screen
- Some crisis phrases got a generic reply
- Sample data came back after a full wipe
- The Unlock button ran off the side on phones
- Day, Week, Month, and Year all showed the same thing
- The session bar was a fixed picture
- Entries were saved without encryption, with the PIN stored beside them
- The chat answered quieter signs of hopelessness with "Added that to your draft." It now checks in, asks directly, and shows 988
- It read "no one would miss me" as a "no." It now treats unclear answers with care and keeps 988 in view

The full log is in [TESTING.md](TESTING.md).

## How it was built

Designed and directed by Evan Langston, and built and tested with the help of AI tools.
