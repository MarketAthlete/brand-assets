# AGENTS.md: `brand-assets`

The rulebook for every AI helper working here: Claude Code, Codex, Cursor, Copilot, ChatGPT and any other. People are welcome too. Read it before you change anything. This page is public, and it is written for anyone to read.

**House:** `MarketAthlete`, the home on GitHub of Erkan, who publishes as Market Athlete · **Kept for:** Erkan, with an owner's seat kept ready · **Technical steward:** the second owner (`@drasticstatic`), who looks after this home for Erkan · **Working branch:** `main`, by a branch and a pull request

This is the shelf for Erkan's look. Today it holds Erkan's mark in `logo/`, restored sharp from Erkan's own channel picture, and describes Erkan's colours, as Erkan's own pages show them, and the vermilion these pages wear. `photos/` and `art/` hold nothing yet. It is for Erkan, and for anyone who needs to know what may be used and how. What goes on a shelf as Erkan's is Erkan's to bring and to approve.

## Read first

This repository's `README.md`. Then, in this home's `ops-standard-operating-procedures`: `START-HERE.md`, SOP-OPS-002 (*Pull requests and Promotes*), SOP-IT-004 (*Tripwires, firewalls and shields*) and SOP-COM-003 (*What a site on GitHub Pages may and may not do*). Those are private to the home's owners. The universal copies are public in [`drasticstatic/my-template`](https://github.com/drasticstatic/my-template/tree/main/sop-template/repo). Why a rulebook like this exists: [AGENT-ONBOARDING.md](https://github.com/drasticstatic/my-template/blob/main/AGENT-ONBOARDING.md).

## The house rules

1. **Sync first.** Run `git pull --rebase --autostash` before you read deeply or edit. Never `git push --force`.
2. **Work on a branch, merge by pull request.** Every change reaches `main` through a pull request that a person with the role merges, with a merge commit and never a squash. You stop at the merge. You never push to a public repository, never create a repository, never change who can see one, never switch Pages on, and never send an invitation.
3. **Erkan decides what stays.** This home is looked after for Erkan, as a gift, until Erkan wants the keys. Nothing here may read as an ask, a reminder or a deadline. "Not now" is a complete answer, and so is silence.
4. **Erkan by name, every time, and no pronoun.** Write in the third person, in short plain sentences. No pronoun has been stated, so none is used. In a letter written to Erkan, "you" is right.
5. **"Market Athlete" is the name Erkan publishes under,** in two words. `MarketAthlete` is only the organisation's address, and belongs in paths, links and code. Erkan's own banner shows a ™: use it at most once on a page, where the mark is described.
6. **Only Erkan's own published words and figures,** each with the page it was read on and the date. Nothing rounded up, nothing inferred, no promise of a result. A plain trading-risk note stays beside anything about trading. What Erkan trades by is named and pointed to where Erkan teaches it, never written up.
7. **A read counts only when it came from the page itself.** A stored copy of unknown age is marked as one, and is held out until the page is read live.
8. **Never a source, and never on a page:** a direct message, a moment from a stream, anything from inside a Discord server, or anything about Erkan's life away from Erkan's own public pages. Where a page wants a fact that is not on those pages, keep the place and say so plainly: "Kept for Erkan."
9. **Link only the addresses Erkan publishes:** the YouTube channel, X and Instagram. Erkan's partners are linked to pages they publish themselves, and none of their figures is repeated. TraderMade means TMade Alex's community, never the market-data company of the same name.
10. **No address, ever.** An email address is never written into a file, a commit, an issue, a pull request or a note. Nor is anyone's private contact detail, a payment handle or a wallet address. Nothing here takes payment.
11. **No secrets, ever.** Never read, print or commit a `.env` file, a key, a token, a wallet file or a recovery phrase. Never ask anyone for a password or a sign-in code. If the secret scan stops a commit, name the file and the line, never the value, and tell your person. Do not go around it.
12. **Never delete a file.** Move it with `git mv`, or mark it retired at the top. The record stays.
13. **Leave the machinery to the technical steward.** Ask before you change `.github/`, `.githooks/`, `scripts/` or any setting of the repository.
14. **Every change that goes live gets an entry in the changelog** (`changelog-astro`, this home's private changelog repository), written by the helper who made the change.
15. **Stop and ask** when you are unsure what Erkan wants, or when a guard refuses you and you cannot see why. Do not guess, and do not fill the gap.
16. **Nothing private.** This repository is public once it is on GitHub. No path on anyone's computer, no private repository's contents, and no helper's notes go in it.
17. **No picture without its row.** A picture of Erkan's comes only from Erkan's own pages, at web size, and arrives with a row in `PROVENANCE.md`: the page it came from and the date. All rights stay Erkan's, outside every licence here.
18. **Use the mark as it is, never redraw it.** No helper draws, recolours, crops, animates or re-letters Erkan's mark, and no banner here is one. The copy in `logo/` is a restoration measured from Erkan's channel picture, made on 2026-12-03 at the request of the friend who looks after this home; Erkan's own file replaces it the day there is one.
19. **The tone is vermilion** (`d63c1a`, `4f170b`, `a32e14`, `feece7`). Erkan's own cyan stays small, as the pilot light: never a ground, a panel or a headline.

## Where the words live

| What | Where |
|---|---|
| the mark, the colours and the tone, as described | `BRAND-GUIDELINES.md` |
| whose the names are | `TRADEMARKS.md` |
| where every file came from | `PROVENANCE.md`: one row for every picture, added in the same commit as the file |
| which folders' pictures may be shown in public | `PUBLIC-LANE-MEDIA.txt`: a person's decision, never a helper's |

## Checks before a pull request

- `make-banner.py --check-readme README.md` from `drasticstatic/my-template` prints no `FAIL`.
- Every picture in the repository has a row in `PROVENANCE.md`.
- An SVG holds no script, no link, no font file and no picture from another place. Nothing over 2 MB goes in without being made smaller first.
- `git status` is clean, and no file you made is being ignored without your knowing: `git ls-files -o -i --exclude-standard` lists nothing of yours.

Say what you ran and what it printed. If something fails, say so. Do not switch a check off to make it pass.

## How changes go live

A branch, a pull request into `main`, and a person with the role who merges it. Once this repository is on GitHub, `main` is what the public sees.

## Commit messages

```
:memo: docs(scope): what changed, in plain words

Co-Authored-By: <Agent> · <Engine> · <Provider> [<Model>]
<Platform>-Session: <the session>
```

- The subject starts with one gitmoji and a type ([GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)).
- The two last lines say which helper wrote the change ([the full spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)). No AI helped? Leave them off.
- Run `sh scripts/install-hooks.sh` once in each clone, so the hooks in `.githooks/` are switched on.

## What this file is

Advice, and we know it. What protects this home is what happens when a change arrives: the checks, the permissions, and a person who merges. This page was filled in on 2 December 2026 from the lab's template for a new repository (`org-onboarding/AGENTS.template.md` in `drasticstatic/my-template`), with this home's own rules in place of the template's slots.
