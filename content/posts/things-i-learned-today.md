---
title: "TIL - you can recover dead blog images with the Wayback Machine"
date: 2026-12-08T00:00:00-06:00
description: "Evaluating a Claude Code plugin for porting to pi, reusing one local model across two harnesses, how far the Wayback Machine could rescue the blog's dead images, and a git mistake from November worth keeping."
tags: ["til", "pi", "qwen4", "local-llm"]
---

A day of small investigations: looking at my own tools from the outside, pointing a second app at the same local model, digging through conversation history, and finding out which of the blog's dead images the internet actually kept. Plus one lesson from back on November 22 that deserves to stay.

## My own plugin, seen from the outside

I cloned my `backlog` repo — the Claude Code plugin for capturing mid-task ideas — and had pi explain it back to me. It's a neat design: everything lives in one markdown file (`~/.backlog.md`), and the whole plugin is three skills and one subagent, all markdown. No scripts, no hooks. When a thought arrives mid-task you capture it in one line, and a scheduled task works through the backlog before your weekly usage resets, delivering draft PRs.

Then the interesting question: could it run in pi? Not as-is. Pi doesn't implement Claude Code's plugin system (no `plugin.json`, no marketplace), the schedule depends on Claude desktop's scheduled tasks which have no pi equivalent, and the subagent format differs. But pi implements the Agent Skills spec, and a skill is just a directory with a `SKILL.md` — which is exactly the shape the three skills are already in. The port is smaller than the gap looks.

The meta-lesson: reading your own project with fresh eyes (here, a model's) is a cheap way to find out whether the design actually communicates itself.

## One model, two harnesses

The same local model I run in pi is served over an OpenAI-compatible endpoint. Wiring it into opencode was a small block in `opencode.jsonc`:

```json
"strata": {
  "options": { "baseURL": "http://127.0.0.1:47831/v1" }
}
```

The context and output limits came straight from pi's config. Reminder worth keeping: a local OpenAI-compatible server is harness-agnostic. Whatever pi can do with it, opencode (or anything else speaking the same API) can do too — the per-app config is the only real work.

## Sessions are memory you can grep

Half of today went into `~/.pi/agent/sessions/`, where pi stores every conversation as JSONL, grouped by working directory. I was writing a "things I learned today" post about work I believed happened today — and the sessions said otherwise. The work I had in mind was from **November 22**; today was December 8. The transcripts set the record straight, down to the exact commit hashes.

So: past conversations are recoverable (`pi --resume`), searchable on disk, and honest about dates. When in doubt, check the log instead of the feeling.

## The Wayback Machine kept 5 of 39 images

The migration left 39 images in 12 posts pointing at hosts that no longer exist: the old WordPress uploads and a Rackspace Cloud Files CDN. The plan was a script (`tools/recover_images.py`) that looks each URL up in the archive's CDX index, downloads the newest good capture, turns the post into a page bundle, and rewrites the link:

```sh
python tools/recover_images.py --dry-run   # report only, change nothing
python tools/recover_images.py             # download, bundle, rewrite
```

The lookup itself is one call to the CDX API, filtered to real image captures:

```sh
curl -s "https://web.archive.org/cdx/search/cdx?url=<image-url>&output=json&filter=statuscode:200&fl=timestamp,original,mimetype&limit=-5"
```

The dry run was the honest part. Five images came back — three from the old WordPress uploads (captured in 2013) and two dashboard screenshots from the 2020 Kubernetes post. The other 34, all Rackspace CDN screenshots from 2013–2015, had no captures at all. I checked for alternate URLs too: different hash prefixes, http vs https, filename-only searches. Nothing. Those screenshots only ever lived on the CDN, and the archive never grabbed them, so they're gone.

The script replaced each unrecoverable image with an italic *(Image no longer available.)* note, so no post shows a broken image. Local build clean, PR #43, deployed. Lesson: dry-run first and let the numbers decide how much of a post you're about to lose — and when the archive says no, double-check before believing it, but don't keep believing after it doesn't.

## Still worth keeping: never amend a merged commit

From November 22, when this blog's footer went through two size tweaks. The 11.5px change merged as PR #40; the follow-up "make it 10px" was then `git commit --amend`ed and force-pushed onto the *already-merged* branch. The change landed on an orphaned branch while `main` quietly kept 11.5px. The fix was the boring way: fresh branch off current `main`, one-line change, PR #41.

**Amend is for unpushed or unmerged work.** Once a PR merges, its commits are part of `main`'s history — rewriting them later just detaches your change from reality.

And the quiet enabler: the theme's colours and font sizes are all CSS variables (`calc(Npx * var(--k))` for type), so tweaking pixels never broke the dark mode or the wide-screen scaling. Small, named, reversible changes are cheap to iterate on.

---

*Three sessions today, two harnesses, one local model, five rescued screenshots, and a git history that told on me. The blog theme lives in `themes/mono-pop/`; the backlog plugin lives in `shanecunningham/backlog`; the sessions live in `~/.pi/agent/sessions/`.*