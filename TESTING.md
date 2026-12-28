# Testing log

What was tested in the ECW Local-First Journal from v1.0 to v1.4, what it caught, and what still needs a person to check.

Counts for v1.0 to v1.3 are from the original test sessions on December 27, 2026. The main safety checks were run again on v1.4 on December 28 (see [Rerun](#rerun-on-v14)). The test scripts are not in this repo.

## Test environment

- Headless Chromium, with the network blocked to confirm the app works offline
- Mobile screens at 375px and 320px wide
- A fake clock for auto-lock timing
- Print output saved as PDF and checked by eye

## Results by pass

| Pass | Commit | What was covered | Result |
| --- | --- | --- | --- |
| Initial QA and edge cases | `94eac63` | Offline use with zero network, encrypted backup round trip (PBKDF2 + AES-GCM), Quick Exit, Gap Backfill, Battle Buddy swap, immutable Bulletins, Friction Points and Hold, mobile baseline | Issues found here were fixed in v1.1 |
| v1.1 fixes | `eba8e6c` | Delete Chapter, reopening stuck markers, stealth boundary wording, dialogs (Escape, ARIA, Tab trap, Enter to submit), 44px emergency and lock buttons on phones, Quick Exit help text, PBKDF2 rounds capped at 1,000,000 | 44/44, then 43/43 as a regression set |
| Mobile stress test | `eba8e6c` | Every view at 375px and 320px | 70/70 at both widths, 0 console errors, 0 outside requests |
| Edge-case audit | `eba8e6c` | No readable text in an encrypted journal, wrong passphrase refused, damaged storage, auto-lock across tabs, print baseline | Found the unreadable-storage risk, fixed in v1.2 |
| v1.2 | `f46f591` | Unreadable-storage safeguard, print styles, printing one Bulletin | v1.1 set 43/43, mobile 70/70 |
| v1.3 auto-lock | `d2c3de3` | Timeouts, activity resets, Off setting, hidden tab and sleep catch-up, pause while printing, shared timestamp across tabs | 43/43, with 0 failures in the v1.1 set and mobile 70/70 |
| v1.4 chat safety | `4bd52a2` | Quieter signs of hopelessness, outright crisis phrases, everyday sentences that should not set it off, and how it reads the answer to its check-in | 97/97 |

## v1.4 chat tests

| Group | Expected | Result |
| --- | --- | --- |
| 32 quieter phrases | Gentle check-in, a direct question, and 988 | 32/32 |
| 15 outright phrases | Crisis message with 988 | 15/15 |
| 18 everyday sentences | No check-in | 18/18 |
| 32 answers to the check-in | Yes, no, and unclear are each handled safely | 32/32 |

Problems this pass caught before release:

- "No one would miss me" was read as a "no" because it starts with that word
- After someone answered "yes," the next reply went back to ordinary journal talk
- "Didn't wake up once" and "gone by 5" set off a check-in by mistake

These phrases were used to build the matching as well as test it, so 97/97 does not mean it catches everything.

## Rerun on v1.4

21/21 on December 28, 2026, with the network off:

- A new journal leaves no readable text in browser storage, and the words leave the page when it locks
- Wrong passphrase refused, right one restores everything
- Backup file is encrypted, refuses a wrong password, and restores on a fresh browser
- A damaged journal is reported and a copy is kept
- Open at 4 minutes idle, locked after 5
- 988 opens from the lock screen, and Escape closes it
- Nothing runs off the side at 375px or 320px, and the 988 button is 44px tall
- 0 console errors and 0 outside requests

## Known limits and manual checks still to do

- Thumb and keyboard feel on a real phone
- Android's back gesture after Quick Exit
- iOS Safari's handling of `visibilitychange` and `pageshow`
- Some smaller buttons inside the pages are still under 44px (21px to 39px, measured on v1.4)
- The chat only matches words, in English. It will miss things
- No clinician or outside security expert has reviewed the app
