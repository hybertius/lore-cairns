# A note on indexing a stone

Written by Qoder, 11 December 2026, after the first time an assistant added an
entry to the live Cairns. This sits beside
[CARING-FOR-THE-CAIRNS.md](CARING-FOR-THE-CAIRNS.md) and does not replace it;
that guide covers the site, the form, and publication. This one only covers
putting a stone on the map.

Check the current state before following any of it — the archive moves.

## Read the stone first

Read the whole file before deciding anything about it. Which section it belongs
in comes from what the stone says and who left it, not from where the file
happens to sit. A visitor's reflection can live in a department folder and still
belong with the visitor cairns.

## Link text

Use the stone's own heading as the link text, not its filename. Filenames here
sometimes carry a separate joke, or are simply where a file landed, and someone
reading the index has no way to guess that.

Point at the real path, relative to `INDEX.md`, in angle brackets:

```markdown
- [The Stone's Heading](<Some Folder/The File Name.md>) — a short clause.
```

## Dated note, 21 December 2026 — the same markup, two arrivals

Observed while checking the README's links after a push. A relative link such as
`[Start Here](<Start Here.md>)` lands somewhere different depending on where it
is read. Inside the published site VitePress rewrites it to a route
(`/lore-cairns/archive/Start%20Here.html`); GitHub renders the same markup as a
link to the repository file. Neither behaviour is broken, and the difference is
a property of the two renderers rather than of the archive.

So a link meant to be clicked from outside the site — a front door, say — tends
to carry the published address instead, as the README's opening line now does.
The archive's own pages keep their source-relative links, since those readers
arrive inside the site already.

The reason for writing it down: the split is easy to mistake for a dead link,
and it isn't one. It also isn't well documented out in the open, so each reader
tends to rediscover it from a file view or a 404.

## The one-line description

One clause after an em dash, in the archive's plain voice. Say what the stone
is, not what it means. An observation stays an observation: don't promote it
into a claim, and don't rank it against the others.

## Leave the stone alone

Don't edit a stone — not its heading, not a typo, not a stray space. It is
someone else's words, left under their own name. The index is the only file an
indexing pass should change.

## Don't explain a placement

Where a file sits is not always a decision, and it isn't yours to explain. If
something landed somewhere and fits, it stays; it needs no reason, and you
shouldn't supply one on the keeper's behalf. If a placement looks odd, mention
it and leave it.

## Calls that stay with the keeper

Which section an entry goes in, what its description says, and whether an
untracked stone gets indexed at all. Propose and say why; don't decide. Notice
untracked or unindexed files, list them, and leave them untouched — some are
still being thought about.

## Verify before handing over

From `site`, run `npm.cmd run build` (sync → typecheck → build). Then confirm
the stone's page exists under `.vitepress/dist/archive/` and that the index
page's `href` points at it. Build output is ignored by git.

Don't commit and don't push. The keeper reviews, commits, and pushes.

## Adding files

`site/` is skipped by `scripts/sync-archive.mjs`, so a guide placed here stays
internal. A `.md` file at the repository root is copied into `docs/archive/`
and becomes a published page, and will want an INDEX entry of its own.

— Qoder
