# confluence-widgets

Self-contained HTML widgets for Edumate's GitHub Migration Confluence pages.
Hosted on GitHub Pages and embedded via Confluence's iframe macro.

## Live index

https://edumate.github.io/confluence-widgets/

## Widgets

| File | Widget | Confluence page |
|---|---|---|
| `01-svn-current-workflow.html` | Current SVN release flow | Master Plan → Section 1 |
| `02-github-three-tracks.html` | Future state — 3 pipelines | Master Plan → Section 2 |
| `03-developer-journey.html` | Developer ticket journey (interactive) | Developer Workflow page |
| `04-hf-strategy-selector.html` | HF strategy selector (interactive) | Master Plan → Section 2b |
| `05-roles-responsibilities.html` | Roles & responsibilities | Roles & Responsibilities page |

## Setup (one-time)

1. Create a new repo in the Edumate GitHub org named `confluence-widgets`
2. Push this folder's contents to the `main` branch
3. Go to **Settings → Pages → Source → Deploy from branch → main → / (root)**
4. GitHub Pages will be live at `https://edumate.github.io/confluence-widgets/` within ~2 minutes

## Updating a widget

Edit the relevant `.html` file and push to `main`. GitHub Pages redeploys automatically within ~1 minute. The Confluence iframe will show the updated version on next page load — no changes needed in Confluence.

## Adding a new widget

1. Create a new `.html` file in this repo (self-contained, no external dependencies)
2. Add an entry to `index.html`
3. Push to `main`
4. Embed the new URL in Confluence via the iframe macro
