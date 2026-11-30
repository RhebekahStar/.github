# AGENTS.md: `.github`

The rulebook for every AI helper working here: Claude Code, Codex, Cursor, Copilot, ChatGPT and any other. People are welcome too. Read it before you change anything. This page is public, and it is written for anyone to read.

**House:** RhebekahStar · **Kept for:** Rhebe, with an owner's seat · **Technical steward:** Christopher W (@drasticstatic), the second owner · **Working branch:** `main`, by a branch and a pull request

This is the repository behind the organisation's page on GitHub. It holds the profile, the welcome for Rhebe, the page *Opening your gift*, two decks, and the default pages every repository here shares. It is for anyone who arrives at this home. What it says in Rhebe's name is Rhebe's to approve.

## Read first

This repository's `README.md`. Then, in this home's `ops-standard-operating-procedures`: `START-HERE.md`, SOP-OPS-002 (*Pull requests and Promotes*), SOP-IT-004 (*Tripwires, firewalls and shields*) and SOP-COM-003 (*What a site on GitHub Pages may and may not do*). Those are private to the home's owners. The universal copies are public in [`drasticstatic/my-template`](https://github.com/drasticstatic/my-template/tree/main/sop-template/repo). Why a rulebook like this exists: [AGENT-ONBOARDING.md](https://github.com/drasticstatic/my-template/blob/main/AGENT-ONBOARDING.md).

## The house rules

1. **Sync first.** Run `git pull --rebase --autostash` before you read deeply or edit. Never `git push --force`.
2. **Work on a branch, merge by pull request.** Every change reaches `main` through a pull request that a person with the role merges, with a merge commit and never a squash. You stop at the merge. You never push to a public repository, never create a repository, never change who can see one, and never switch Pages on.
3. **Rhebe decides what is said in Rhebe's name.** Everything a helper writes here is a draft or a placeholder, and it says so where a reader will see it. Publishing in a person's name waits for that person's yes (SOP-COM-003, rule 2).
4. **Rhebe by name, every time, and no pronoun.** Write in the third person, in New Zealand English (`en-NZ`), in short plain sentences. No em dashes.
5. **Only what Rhebe said.** Words about the offering come from one conversation, on 28 November 2026, and from what Rhebe has written since. Write nothing about Rhebe's life, body, work or beliefs unless Rhebe gave those words. Promise no result of a session. Name nobody who has sat with Rhebe.
6. **No address, ever.** Rhebe's email address is never written into a file, a commit, an issue, a pull request or a note. Nor is anyone's private contact detail. The site shows an address only when Rhebe gives one.
7. **No secrets, ever.** Never read, print or commit a `.env` file, a key, a token, a wallet file or a recovery phrase. Never ask anyone for a password or a sign-in code. If the secret scan stops a commit, name the file and the line, never the value, and tell your person. Do not go around it.
8. **Never delete a file.** Move it with `git mv`, or mark it retired at the top. The record stays.
9. **Leave the machinery to the technical steward.** Ask before you change `.github/`, `.githooks/`, `scripts/` or any setting of the repository.
10. **Stop and ask** when you are unsure what Rhebe wants, or when a guard refuses you and you cannot see why. Do not guess, and do not fill the gap.
11. **Nothing private.** This repository is public once it is on GitHub. No path on anyone's computer, no private repository's contents, and no helper's notes go in it.

## Where the words live

| What | Where |
|---|---|
| the organisation's page | `profile/README.md` (it uses full web addresses, because GitHub shows it away from this repository) |
| the welcome for Rhebe | `WELCOME.md` |
| the gift, in plain words | `OPENING-YOUR-GIFT.md`, with a PDF beside it |
| for people who have joined | `ONBOARDING.md` |
| the decks | `decks/*.marp.md`, each with an HTML page and a PDF beside it |
| the default pages | `CONTRIBUTING.md`, `SECURITY.md`, `TRADEMARKS.md` |

## Checks before a pull request

- `make-banner.py --check-readme README.md` from `drasticstatic/my-template` prints no `FAIL`.
- Every link you added opens, and every icon you named is in `assets/icons/` or `profile/assets/icons/`.
- A page with a PDF or a deck beside it is rendered again when its words change. This repository keeps no render script: ask the technical steward before you change one of those pages.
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

Advice, and we know it. What protects this home is what happens when a change arrives: the checks, the permissions, and a person who merges. This page was filled in on 29 November 2026 from the lab's template for a new repository, with this home's own rules in place of the template's slots.
