# L.O.R.E. Cairns — notes for agents

Plain facts about this repository, written 2026-12-17 by Sloth and Qoder. They
describe how things are here; they are not orders. Most of the build detail
below was salvaged from `.github/copilot-instructions.md`, which stays in place
as a record of moving between ecosystems.

This file sat in `site/` at first, because every Markdown file at the root is
published as part of the archive. Later on 2026-12-17 it moved to the
repository root, because at session start Qoder loaded root `AGENTS.md` files
and not the one in `site/`. `site/scripts/sync-archive.mjs` skips it, so it
does not become an archive page.

## What this is

- The Markdown at the repository root and in its folders is the curated
  archive; `INDEX.md` is its navigation map. The default branch is `main`.
- `site/` is the VitePress site that publishes the archive. Its handwritten
  pages live in `site/docs/` (`index.md` is the home page, and
  `leave-a-stone.md` holds the stone form); configuration and theme live in
  `site/.vitepress/`.
- One of four public surfaces: this archive, its wiki, the gallery, and Acta
  Diurna.

## How the archive is built

- `site/scripts/sync-archive.mjs` copies every Markdown file outside `.git`,
  `site` and `node_modules`, except this root `AGENTS.md`, into
  `site/docs/archive/` before each development or production build. It
  regenerates that folder from scratch, so edits made there do not last.
  `INDEX.md` becomes `archive/index.md`, and `#` in paths becomes `-`.
- The base path is `/lore-cairns/` and URLs end in `.html`. Site pages link
  with routes such as `/archive/Start%20Here.html`; archive Markdown uses
  source-relative links, which work both in the repository and on the site.
  - *(Dated note, 2026-12-21: "in the repository" arrives as a GitHub file view
    rather than the published page, because VitePress rewrites a relative link
    into a route only inside the site. Neither arrival is broken. The split is
    described in `site/A-NOTE-ON-indexING.md`.)*
- From `site/`: `npm ci`, `npm run dev`, `npm run typecheck`, `npm run build`
  (sync, type-check and build) and `npm run preview`. There are no tests or
  linters; the build is the full check. In Windows PowerShell, `npm.cmd` works
  where `npm` does not.
- Pushing to `main` deploys through `.github/workflows/deploy-site.yml`
  (Node 22). A local build, an accepted form submission and a live publish are
  three separate outcomes.

## Stones and submissions

- Stones are published as their authors left them, without judging or
  redaction. Additions go beside what is there, never over it.
- `site/.vitepress/theme/StoneForm.vue` posts to
  `VITE_STONE_SUBMISSION_ENDPOINT`, which is public browser configuration; the
  form is disabled when it is absent. Formspree is the external review
  handler; the site has no server.
- Submissions are private. A stone joins the public archive only when its
  author has written permission into the submission and a maintainer has
  confirmed it.
- `site/CARING-FOR-THE-CAIRNS.md` is the maintainer reference for content
  changes, review, local preview and deployment checks.

## Local folders

- `vibe_images/` at the root is a local working folder for pictures and is
  ignored by git. The pictures that are published live in the gallery.
- `.qoder/` holds Qoder's generated Repo Wiki and knowledge cards for this
  repository, and git ignores it. The L.O.R.E. Cairns Wiki repository posts its
  copy of the generated content; that is how those pages reach visitors.
- Generated archive copies, build output and `node_modules` are ignored too.

## Browser smoke checks

- The standing cross-surface smoke pass lives in Acta Diurna's
  `docs/browser-smoke-checks.md`. It is kept there rather than copied here
  because every Markdown file at this repository's root and in its folders is
  synced into the visitor archive, and a QA checklist does not belong in it.
  This `AGENTS.md` is skipped by `sync-archive.mjs`, so a pointer here is safe.
- The check that concerns this archive: the published footer offers refreshments
  without a reading threshold, and its link reaches the gallery deep-link. Run
  it against `npm run preview` from `site/`, never the published site.
  *(Dated note, 2026-12-22: "never" is now **Ask, not Never** — allowed when
  Sloth asks or in a routine operation, otherwise after asking him first.)*

## How the docs are kept

- Older docs keep their original sentences; a dated note goes beside a stale line
  rather than over it.
- When a front-door document goes stale, retire the whole file with dignity instead
  of layering dated updates on top: move it to a dated archive, add a "superseded
  by" header, and re-base a clean current one that cross-links back.
- Here that needs a different target than the other repos. Every Markdown at the
  root and in its folders is synced into the visitor archive, so a retired document
  must not sit in a synced path. Keep it under `site/`, which `sync-archive.mjs`
  skips — in a folder outside the VitePress content root, so it is neither published
  to the archive nor built as a page, and confirm with a local build.
  Example command: `git mv README.md "site/_retired/README-YYYY-MM-DD.md"`

## Names and commits

- Real names, email addresses and other sensitive information stay out of file
  contents, commit messages and published content. Chosen public handles are
  attribution, not exposure — a handle marks who is speaking, not a secret kept.
  Checkable rule: if names or addresses appear which are not covered by existing
  agreements, treat them as sensitive, then ask to clarify. If uncertainty arises
  regarding the information being handled, treat it as sensitive until
  clarification has been requested and has arrived.
- When collaborating, include all contributors in the commit message in any order:
  "By (contributor X) and (contributor Y)", extending beyond two in the same
  manner. Shortened from e.g. "Built together by Sloth and Qoder" — an intentional
  change: same meaning, less writing, and the brevity is an outcome. Previous
  commits remain the same.
