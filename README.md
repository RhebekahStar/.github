<!-- readme-standard: 2026-11-02 -->
<div align="center">

<img src="assets/banner.svg" width="100%" alt="The .github repository of RhebekahStar: an arch of stones lights from both sides until its keystone is reached, a front door kept ready.">

# RhebekahStar: .github

*The organisation's profile, its welcome decks, and the defaults every repository here shares.*

![Holds](https://img.shields.io/badge/Holds-profile_·_decks_·_defaults-c026d3?style=flat-square)
[![Licence](https://img.shields.io/badge/Licence-MIT_·_CC_BY--SA-701a75?style=flat-square)](./LICENSE)
![Changed](https://img.shields.io/badge/Changed-2026--11--30-a21caf?style=flat-square)
![For](https://img.shields.io/badge/For-Everyone_who_arrives-64748b?style=flat-square)

<img src="assets/icons/map-pin.svg" width="16" height="16" alt=""> **You are here:** RhebekahStar › `.github` · public · `main` is the working branch

</div>

## <img src="assets/icons/compass.svg" width="24" height="24" alt=""> TL;DR

1. <img src="assets/icons/shapes.svg" width="16" height="16" alt=""> **What this is.** The repository behind [the organisation page](https://github.com/RhebekahStar): GitHub shows [`profile/README.md`](profile/README.md) there.
2. <img src="assets/icons/users-round.svg" width="16" height="16" alt=""> **Who it is for.** Anyone who arrives at this home on GitHub, and anyone changing the pages every repository here shares.
3. <img src="assets/icons/footprints.svg" width="16" height="16" alt=""> **Do this first.** Rhebe? [`WELCOME.md`](WELCOME.md) says what is here now, and [`OPENING-YOUR-GIFT.md`](OPENING-YOUR-GIFT.md) says what GitHub is, whenever it suits. Visiting? [The organisation page](https://github.com/RhebekahStar). Joined? [`ONBOARDING.md`](ONBOARDING.md).

## <img src="assets/icons/list-checks.svg" width="24" height="24" alt=""> What is inside

| | Where | What it holds |
|---|---|---|
| <img src="assets/icons/user-round.svg" width="16" height="16" alt=""> | [`profile/`](profile/) | the organisation page GitHub shows, with its banner and icons |
| <img src="assets/icons/gift.svg" width="16" height="16" alt=""> | [`WELCOME.md`](WELCOME.md) | **the welcome for Rhebe:** what exists and where, the preview of the site, and five small invitations. A draft, written on 29 November 2026 |
| <img src="assets/icons/gift.svg" width="16" height="16" alt=""> | [`OPENING-YOUR-GIFT.md`](OPENING-YOUR-GIFT.md) | **read this one first:** what has been given, what to expect, and what it could become, in plain words, with a [PDF](OPENING-YOUR-GIFT.pdf) |
| <img src="assets/icons/presentation.svg" width="16" height="16" alt=""> | [`decks/`](decks/) | two short decks on slides, each a PDF to open: [*Opening your gift*](decks/opening-your-gift.marp.pdf) ([source](decks/opening-your-gift.marp.md)) and the [welcome](decks/welcome.marp.pdf) in seven stops ([source](decks/welcome.marp.md)) |
| <img src="assets/icons/footprints.svg" width="16" height="16" alt=""> | [`ONBOARDING.md`](ONBOARDING.md) | for anyone who has joined: two-factor sign-in, bringing a helper, how the work is done |
| <img src="assets/icons/git-pull-request.svg" width="16" height="16" alt=""> | [`CONTRIBUTING.md`](CONTRIBUTING.md) | the default contributing guide for repositories here that have none of their own |
| <img src="assets/icons/git-pull-request.svg" width="16" height="16" alt=""> | [`COACH.md`](COACH.md) | for a helper or a person arriving: who looks after this home, how a change travels, what a helper never does |
| <img src="assets/icons/git-pull-request.svg" width="16" height="16" alt=""> | [`CONTACTS.md`](CONTACTS.md) | who to reach for what, from this home's public pages |
| <img src="assets/icons/shield-check.svg" width="16" height="16" alt=""> | [`SECURITY.md`](SECURITY.md) | how to report a security problem |
| <img src="assets/icons/tags.svg" width="16" height="16" alt=""> | [`TRADEMARKS.md`](TRADEMARKS.md), [`LICENSE`](LICENSE), [`LICENSE-CONTENT`](LICENSE-CONTENT) | code is MIT; written content is CC BY-SA 4.0; the name on the door belongs to the person it is kept for |

**To render a deck again** after changing its `.marp.md`, use the command in my-template's
[`decks-template/README.md`](https://github.com/drasticstatic/my-template/blob/main/decks-template/README.md#render-it).
From `decks/`, with Marp installed and Chrome named:

```sh
export CHROME_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
marp --no-stdin --html --allow-local-files welcome.marp.md -o welcome.marp.html
marp --no-stdin --html --allow-local-files welcome.marp.md --pdf -o welcome.marp.pdf
```

Look at the PDF pages before committing, and commit the three files of a deck together. This repository has no
render workflow, so a changed deck is rendered by hand.

The first conversation has happened, and the shelves of this home now hold first drafts. Each says it is a draft.
None of it is Rhebe's own until Rhebe says so, and nothing is public in Rhebe's name.

## <img src="assets/icons/git-pull-request.svg" width="24" height="24" alt=""> Suggest a change

Noticed something? Open an [issue](../../issues), or for a small fix a pull request against `main`; [`CONTRIBUTING.md`](CONTRIBUTING.md) says how, and asks that nothing about anyone's life goes in one. Christopher and the drasticstatic lab read them, Rhebe decides what is said in Rhebe's name, and a person with the role merges with a merge commit. Not on GitHub? One message to Christopher is enough.

<sub>This front door follows the living [README standard](https://github.com/drasticstatic/my-template/blob/main/README-STANDARD.md). Copy it, improve it. Icons: Lucide (ISC), see <code>assets/icons/LICENSE</code>.</sub>
