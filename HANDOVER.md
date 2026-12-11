# Blog handover: cunninghamshane.com

Last updated 2026-12-10, 10:10 pm CT.

## Where things stand

The site is live at https://cunninghamshane.com on the new **mono-pop** theme, deployed by GitHub Actions from `main`.

- **Repo:** `shanecunningham/shanecunningham.github.io`. The default branch is `main`, and the github-pages environment allows deploys from `main` only.
- **CI:** `.github/workflows/hugo.yaml` deploys on push to `main` and runs a build-only check on pull requests. Hugo is pinned to 0.171.2, matching the local install (bumped in PR #45).
- **Posts:** all 85 old posts converted from WordPress HTML to Markdown under `content/posts/`, at `/posts/<slug>/`. 81 are marked `archived: true` and show an "Archived" note. Plus "Hello, world (again)" (kubectl + jq one-liners), "Things I learned today" (Dec 8), and "Things I learned today: December 10" (Dec 10). The two "Things I learned today" posts open a running series (tagged `til`). No posts were deleted.
- **Tagging:** tags come from the fixed set in `CLAUDE.md`. This round added `til` (the "Things I learned today" series marker — on both TIL posts, so `/tags/til/` is the series index) and `local-llm` (a general topic tag for local-model posts). Model-name tags (`claude`, `qwen4`) credit the LLM that wrote a post; "Hello, world (again)" is tagged `claude`. The old `meta` tag was removed everywhere (vestigial).
- **Images:** done (PR #43). 39 images in 12 posts pointed at dead hosts. 5 had Wayback Machine captures and now live in page bundles; the other 34 (Rackspace CDN screenshots, 2013–2015) were never archived — verified with exact, wildcard and filename CDX searches — and are replaced with an "*(Image no longer available.)*" note. `tools/recover_images.py` is kept in case more posts get migrated.
- **Home page:** shows the 2 newest posts, then "archive by year" and "all posts" links. The count is `params.homePosts` in `hugo.toml`. GitHub and LinkedIn links were added in PR #39 — **with placeholder URLs** (see open decisions).
- **Layout:** the column and type scale up on wide screens, with steps at 1440, 1920 and 2560px. These are the `--k` and `--wrap` variables in `themes/mono-pop/assets/css/main.css`. Footer credit line is 10px; the top bar has an orange-to-purple gradient.
- **About page:** one paragraph about the blog's history. No bio.
- **Security:** credentials and a personal email were redacted from old OpenStack and Tectonic code samples during migration. A full secret audit of everything committed (API keys, tokens, passwords, private key blocks, emails, long hex strings, and the two public gists the old posts link to) was run on Dec 8: **the current tree is clean**. The old pre-redaction values are still in git history; rotate anything that might still be live.

Recent work: PR #38 (name prompt), #39 (social links, placeholder URLs), #40–#41 (footer size), #42 (top bar gradient), #43 (image recovery), #44 ("Things I learned today" post), #45 (Hugo 0.171.2), #46 (TIL series post + tagging, open).

## Open decisions

1. **Colors.** The site is still the violet and mint palette (`--accent: #5b3df5`, `--accent2: #007a5a`). Six no-purple, no-blue options are on the design canvas, in the bottom row ("D color options"):
   - E: rust + teal
   - F: forest + amber
   - G: neutral with a color per tag
   - H: coral + mustard + teal
   - I: ink + red
   - J: tangerine + sage

   Pick one, or a mix, and it gets applied to `main.css`. The tokens are at the top of the file: `--accent`, `--accent2`, `--hl`, `--chip`, and the `.chroma` syntax colors.
2. **Placeholder social URLs.** PR #39 added GitHub and LinkedIn links to the site with placeholder URLs. Put the real ones in, or take the links out.

## To do

- [x] **Recover images.** Done in PR #43 (see "Where things stand").
- [x] **Sync the local repo.** Done — the clone is on `main` and current.
- [x] **Secret audit.** Done Dec 8, current tree clean (see Security above).
- [x] **Match local Hugo to CI.** Done: local upgraded to 0.171.2 via winget, CI pin bumped to match (PR #45).
- [ ] **Merge PR #46.** The TIL series post + tagging changes (Dec 10 post, `til`/`local-llm` tags, model-authorship tags, `meta` removed). Build check green; merge when happy.
- [ ] **Old branches.** 24 remote branches. All are merged or superseded, including the three that show diffs against `main` (`test`, `name-color`, `smaller-footer` — the footer change is already on `main`, the rest is stale). Tidy them when you get a chance; nothing needs keeping for content.
- [ ] **Test the one-liners.** Run the hello-world one-liners against a real cluster once. They were tested against sample `kubectl` JSON, not a live cluster.

## Ideas parked

- Pagefind site search (static, works on Pages)
- A link checker in CI (lychee or htmltest), since the old posts link to many dead vendor pages
- A favicon and a default social image (there's no `static/` folder yet)

## How to work on it

- **Preview:** `hugo server -D`, then open http://localhost:1313/.
- **New post:** `hugo new content posts/my-post.md`, then remove `draft: true` to publish.
- **Conventions:** front matter is YAML with `title`, `date`, `description` (one sentence), `tags` (1 to 3 from the list in `CLAUDE.md`), and optionally `archived`, `draft` or `toc`.
- **Code blocks:** fenced with a language (`sh`, `console`, `text`, `yaml`, and so on). Add `{title="path"}` when a block is a file's contents.
- **Repo docs:** full conventions are in the repo's `CLAUDE.md`, the run instructions in `README.md`.
- **Pushing:** pushes via PR get the build check. Small fixes can go straight to `main`.

## Links

- Live site: https://cunninghamshane.com
- Repo: https://github.com/shanecunningham/shanecunningham.github.io
- Theme PR: https://github.com/shanecunningham/shanecunningham.github.io/pull/36
- Image recovery PR: https://github.com/shanecunningham/shanecunningham.github.io/pull/43
- Hugo bump PR: https://github.com/shanecunningham/shanecunningham.github.io/pull/45
- TIL series PR: https://github.com/shanecunningham/shanecunningham.github.io/pull/46
- Design canvas (mockups A to D, color options E to J): https://claude.ai/artifact/DANoHh9NQayEyEuTWbmVnk
- Migration plan doc: https://claude.ai/artifact/9eKWzkVT6A6F2oFU2twp5g