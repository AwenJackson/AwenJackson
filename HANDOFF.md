# Handoff — profile card for github.com/AwenJackson

## What this is

`scripts/profile/generate.mjs` renders a **1200×620 SVG** card, twice (dark + light).
Every glyph is converted to a vector path with `opentype.js`, so GitHub's SVG renderer
needs no font files; the hero art is inlined as base64. Output: `dist/profile.svg`,
`dist/profile-light.svg` (~480 KB each — well under GitHub's limits).

Numbers are fetched at build time, never typed by hand:

| on the card | source |
| --- | --- |
| Plugins built | own, non-fork public repos (`isFork:false`) |
| Contributions 2026 | `contributionsCollection` (year) / scraped calendar |
| Merged PRs | `pullRequests(states: MERGED)` |
| Last 30 days chart | contribution calendar, last 30 real days |
| `1w ago` on a project tile | that repo's `pushed_at` |
| `newest push …` in the code block | max `pushed_at` over all repos |

`GITHUB_TOKEN` present → GraphQL. No token → public REST + the public contribution
calendar, so a plain `npm run build` on your laptop still shows real numbers.

## Why the tiles are not the same as the card you sent me

That card leads with **Stars earned 2.3k**. Yours is 4. Copying the layout is fine;
copying its *hero metric* would put your weakest number in the most prominent slot.

So the three tiles lead with what is true and strong right now:

- **Plugins built 6** — zcode-context, dsh-volc-balance-card, balance-dashboard,
  dsh-ssh-remote, dsh-image-gen, queryengine
- **Contributions 2026 41** — all 41 fall inside the last 30 days (you started ~a month ago)
- **Merged PRs 10** — out of 13 opened

And the project tiles show **push recency** (`1w ago`) instead of a `⭐ 0` badge,
which reads as "active" instead of "unloved".

## Ship it

1. Create a **public** repo named exactly `AwenJackson` (same as the login), empty —
   no README, no .gitignore. That repo's README is your profile page.
2. From this folder:
   ```bash
   git init -b main
   git add . && git commit -m "profile card"
   git remote add origin https://github.com/AwenJackson/AwenJackson.git
   git push -u origin main
   ```
3. Actions → **Profile card** → *Run workflow*. It renders and force-pushes a
   `output` branch containing `profile.svg` + `profile-light.svg`.
4. Open `https://github.com/AwenJackson` — the README's `<picture>` already points at
   `raw.githubusercontent.com/AwenJackson/AwenJackson/output/profile.svg`.
   It stays blank for a minute or two while the first run finishes.
5. The cron (`0 0 * * *`) refreshes the numbers daily. `workflow_dispatch` re-runs any time.

## Editing the card

All copy lives in the `CFG` block at the top of `scripts/profile/generate.mjs`:
`name`, `subtitle`, `tagline`, `stack` (simple-icons keys), `projects` (repo + one-line
desc + fallback language). Then:

```bash
npm run build            # writes dist/profile.svg + dist/profile-light.svg
```

- **Hero art**: replace `assets/hero.jpg` — square, ≥ 488 px, JPEG ≤ 100 KB keeps the
  SVG light. PNG works too (the generator picks the mime type from the extension).
- **Add a project tile**: add `{ repo, desc, lang }` to `CFG.projects`; the first two are
  rendered. Descriptions longer than ~34 characters get truncated with `…`, so keep them short.
- **Pin a number**: `CFG.fallback` is only used when both API paths fail — that is the
  offline preview mode.

## Gotchas worth knowing

- Windows: font loading goes through `fileURLToPath` and slices the `Buffer` by
  `byteOffset/byteLength`; a plain `new URL(...).pathname` yields `C:\C:\...`.
- `simple-icons` has entries without a brand colour (e.g. OpenJDK). The generator falls
  back to a neutral tone there instead of emitting `fill="#undefined"` (black blob).
- `npm ci` at the repo root; do not add a second `package.json` under `scripts/`.
- The card is text-as-paths, so `grep` finds nothing in the SVG — check it visually:
  `preview/card-dark.png` and `preview/card-light.png` are current renders.
