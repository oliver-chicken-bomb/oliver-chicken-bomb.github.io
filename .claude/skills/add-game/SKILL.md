---
name: add-game
description: Add a new game card to Oliver's landing page (index.html). Use when a new game repo has been created under the oliver-chicken-bomb GitHub account, or when asked to add/update a game on the landing page. Optionally takes a repo name; with none, finds repos missing from the page.
---

# Add a game to the landing page

The landing page is `index.html` in this repo. Each game is one `<article class="card">` inside `<section class="cards">`, **newest first**.

## 1. Find the game(s)

If a repo name was given, use it. Otherwise list the account's repos and find any not yet linked from `index.html`:

```bash
gh repo list oliver-chicken-bomb --limit 100 --json name,createdAt,description,homepageUrl
grep -o 'oliver-chicken-bomb.github.io/[a-z0-9-]*' index.html | sort -u
```

Skip `oliver-chicken-bomb.github.io` itself and any repo that isn't a game (no `index.html` at its root). If unsure whether something is a game or ready to show, ask.

## 2. Gather facts for each game

```bash
gh api repos/oliver-chicken-bomb/<repo>/pages --jq '.html_url + " " + .status'   # must be "built"
gh api repos/oliver-chicken-bomb/<repo>/contents --jq '.[].name'                # find doc files (*.md)
gh api repos/oliver-chicken-bomb/<repo>/readme --jq .content | base64 -d        # read the README
```

- **Play URL**: the Pages `html_url`. If Pages isn't enabled or isn't `built`, stop and tell the user — don't add a broken link.
- **Date added**: the repo's `createdAt`, converted to local time (`America/Chicago`) — UTC timestamps in the evening fall on the previous local day. Display as `Mon D, YYYY`, `datetime` attribute as `YYYY-MM-DD`.
- **Title**: the game's name as written in the README (e.g. "Strike FC"), not the repo slug.
- **Description**: one short sentence (~15–20 words) in the same punchy tone as the other cards, based on the repo description and README. Don't invent features that aren't there.
- **Docs**: link every top-level `.md` file except LICENSE. Label `README.md` by what it is — Oliver's READMEs are usually his design-decisions doc, so "Design Decisions" (or "About" if it's a plain intro). Label other docs from their filename/heading (e.g. `companion_doc.md` → "Companion Doc").

## 3. Insert the card

Insert in date order (newest at the top of `<section class="cards">`; ties broken by exact `createdAt`, newer first). Match this markup exactly (4-space indents, as in the file):

```html
                <article class="card" data-tilt>
                    <div class="card__body">
                        <h2 class="card__name">Game Name</h2>
                        <time class="card__date" datetime="2026-12-21">Added Dec 21, 2026</time>
                        <p class="card__desc">One punchy sentence.</p>
                        <a class="card__play" href="https://oliver-chicken-bomb.github.io/<repo>/" target="_blank" rel="noopener">Play</a>
                        <nav class="card__docs">
                            <span class="card__docs-label">Docs</span>
                            <a href="https://github.com/oliver-chicken-bomb/<repo>/blob/main/README.md" target="_blank" rel="noopener">Design Decisions</a>
                        </nav>
                    </div>
                </article>
```

Use the repo's actual default branch in doc URLs if it isn't `main`.

## 4. Check and hand off

- Open `index.html` in a browser (`open index.html`) or describe the diff so the user can eyeball it.
- Show the user the title, date and description you chose — Oliver may want to tweak the wording.
- Don't commit or push unless asked. When asked, commit with a message like `add <Game Name>` on `main` (this repo deploys straight from `main`).
