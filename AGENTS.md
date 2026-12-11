# AGENTS.md

Guidance for coding agents working in `warpdotgreen/tokenAssets`.

## What this repo is

A fork of [`SmolDapp/tokenAssets`](https://github.com/SmolDapp/tokenAssets): a
community registry of ERC-20 token logos and chain logos, served by SmolDapp at
`https://assets.smold.app`. Third parties (DEX front ends, wallets) read logos
from SmolDapp's CDN, not from this fork.

warp.green ([Chia <-> EVM bridge](https://docs.warp.green)) keeps this fork for
one purpose: **staging logo submissions for warp.green wrapped tokens and
sending them upstream as PRs.** It was created to get the wXCH logo shown on
Aerodrome (upstream PR SmolDapp/tokenAssets#363, merged 2024-06-13).

Facts verified on 2026-12-10 (re-check before relying on them):

-   `origin` = `warpdotgreen/tokenAssets`, `upstream` = `SmolDapp/tokenAssets`,
    default branch `main` on both.
-   `origin/main` had **no fork-only commits**: it was a strict ancestor of
    `upstream/main`, about 4,500 commits behind. The only warp.green-authored
    commits (`b50e714c` add wXCH logos, `c24a6cb1` lowercase the folder) are
    already upstream.
-   Nothing in the sibling warp.green repos (`warp-ui`, `docs`, `cli`,
    `watcher`, `monitoring`, `attestations-api`) fetches assets from this repo
    or from `assets.smold.app`. `warp-ui` ships its own icons in
    `warp-ui/public/icons` and inline React components.
-   GitHub Actions has never run on the fork (zero workflow runs), so nothing
    here is published by warp.green. See "CI and publishing".

The only warp.green asset in the tree:

| Token | Chain | Path |
| ----- | ----- | ---- |
| wXCH (Chia Warped XCH) | Base, `8453` | `tokens/8453/0x36be1d329444aef5d28df3662ec5b4f965cd93e9/` |

## Layout

```
tokens/<chainID>/<address>/   logo.svg, logo-32.png, logo-128.png
tokens/<chainID>/list.json    generated: checksummed addresses + version
tokens/list.json              generated: all chains aggregated + version
tokens/_info.json             written by the IPFS push (timestamp + IPNS name)
chains/<chainID>/             logo.svg, logo-32.png, logo-128.png
chains/_info.json             written by the IPFS push
.github/scripts/              verify-tokens, verify-chains, generate-lists, push-to-ipfs
.github/workflows/            verify.yml (PR + main), build.yml (main only)
_config/nodeAPI/              upstream's Next.js CDN server (Vercel)
_config/goAPI/                upstream's Go CDN server
```

`<chainID>` is the decimal EVM chain ID (`1` Ethereum, `8453` Base). There is
no Chia directory; Chia assets do not belong here.

## Asset rules

Every token folder needs exactly these three files:

| File | Requirement |
| ---- | ----------- |
| `logo.svg` | Real vector. No embedded raster (`data:image/png;base64`, `data:image/jpeg;base64`, and the `data:img/...` spellings are rejected by the verify script). |
| `logo-32.png` | 32x32 PNG |
| `logo-128.png` | 128x128 PNG |

The token folder name is the contract address, `0x`-prefixed, **all
lowercase**. The EIP-55 checksummed form only appears in the generated
`list.json` files.

Upstream is stricter than the scripts in this fork, and upstream is where
submissions are judged. As of the date above, upstream also requires: SVG under
150 KB, no `<script>`, no external `href`, no event handlers; warns on `<text>`
(outline text to paths); allows only `logo.svg`, `logo-32.png`,
`logo-128.png`, `logo-alt*.{svg,png}` and `info.json` in a token folder; and
validates `info.json` (`name`, `symbol`, integer `decimals` required;
`description`, `website`, `tags` optional; nothing else).

## Commands

Run from the repo root (the scripts exit 1 if `./.git` is missing from the cwd).

| Command | Status | Notes |
| ------- | ------ | ----- |
| `npm ci` | not completed | Populated `node_modules` enough for all three scripts below, but had not exited after about 5 minutes and was killed. CI uses `npm install`. |
| `node ./.github/scripts/verify-tokens.mjs` | verified, passes | Needs only `fs-extra`. Read-only. |
| `node ./.github/scripts/verify-chains.mjs` | verified, passes | Read-only. |
| `node ./.github/scripts/generate-lists.mjs` | verified, exits 0 | **Rewrites** `tokens/list.json` and `tokens/<chainID>/list.json`, and creates `list.json` for chains that lack one (here: untracked `tokens/34443/list.json`, `tokens/60808/list.json`). Undo with `git checkout -- tokens/` plus `git clean -n tokens/` to find the new files. |
| `node ./.github/scripts/push-to-ipfs.mjs` | **never run locally** | Needs Fleek secrets, publishes to SmolDapp's IPNS names, and dirties `chains/_info.json` and `tokens/_info.json`. |
| `file tokens/<chainID>/<address>/*.png` | verified | Prints PNG dimensions. Use it: nothing else checks them. |

Generating PNGs from the SVG (from the README, not run here):

```
rsvg-convert -w 32 -h 32 logo.svg > logo-32.png
rsvg-convert -w 128 -h 128 logo.svg > logo-128.png
```

Pass both `-w` and `-h`. The README's `rsvg-convert -h 32` form keeps the
SVG's aspect ratio and produces a non-square PNG when the viewBox is not
square.

### What the verify scripts do not check

They only check: `0x*` folder names are lowercase, the three files exist, and
the SVG has no base64 PNG/JPEG. They do **not** check:

-   PNG dimensions or that a `.png` is really a PNG.
-   That the address is 40 hex characters, is a real contract, or is the right
    token.
-   That the chain directory is the right chain.
-   SVG size or scripts (the size check is commented out).

So a green verify run says little. Check addresses and dimensions by hand.

## Adding or updating a warp.green token

1.  Get the address from a warp.green source of truth and cross-check at least
    two: `docs/developers/contract-addresses.md`,
    `warp-ui/src/app/bridge/config.tsx`, `watcher/config.mainnet.json`.
    Confirm on the chain's block explorer that the contract is the token
    (`symbol()`, `decimals()`), and that the chain ID matches the directory.
    The same wrapped token has different addresses on Base and Ethereum;
    testnet addresses do not belong here.
2.  Branch from **`upstream/main`**, not from this fork's `main`:
    `git fetch upstream && git switch -c add-<symbol>-<chainID> upstream/main`.
3.  Create `tokens/<chainID>/<lowercase address>/` with the three files (and
    `info.json` if following upstream's current rules). Create the folder
    lowercase from the start: macOS is case-insensitive, so fixing case later
    needs `git mv` through a temporary name. The original wXCH submission
    needed a second commit for exactly this.
4.  Check dimensions with `file`, then run both verify scripts. Use the scripts
    from the branch you are on; upstream's are stricter than this fork's.
5.  Do not commit `list.json` or `_info.json` changes. Upstream's bot
    regenerates them on `main` after merge (`[bot] - Update lists`), and
    hand-edits cause conflicts.
6.  Open the PR against `SmolDapp/tokenAssets` only when the user asks for
    that, filling in `.github/pull_request_template.md`. Upstream requires that
    the project site or docs display the token address; for warp.green that is
    `docs.warp.green/developers/contract-addresses`.

Upstream also has a submission form at `tokens.smold.app/submit` that validates
the SVG and generates the PNGs.

## Syncing with upstream

The fork carries no asset or script changes of its own, and should stay that
way. Never hand-merge asset trees.

-   Before fork-only files existed, sync was a fast-forward:
    `git fetch upstream && git merge --ff-only upstream/main`.
-   Once fork-only files (this file, `CLAUDE.md`, `.claude/`) are on `main`,
    fast-forward is no longer possible. Use `git merge upstream/main` (not
    rebase: thousands of upstream commits). Those files do not exist upstream,
    so the merge should be conflict-free. If it is not, someone changed
    upstream-owned paths in the fork; resolve in favour of upstream.
-   Keep fork-only changes outside `tokens/`, `chains/`, `_config/`,
    `.github/`, `README.md` and `package*.json`.
-   Syncing replaces the scripts, workflows and PR template with upstream's
    newer versions. Re-verify the "Commands" and "Asset rules" sections of this
    file afterwards and update them.
-   Pushing a sync to `main` is a large change to a shared branch. Do it only
    when asked.

## CI and publishing

-   `verify.yml` ("Validation"): on PRs and pushes to `main`, runs
    `npm install` then the two verify scripts on Node 14.
-   `build.yml` ("Updating lists"): on pushes to `main`, runs
    `generate-lists.mjs`, then `push-to-ipfs.mjs`, commits as
    `[bot] - Update lists`, and pushes to `main` after toggling branch
    protection.

`build.yml` is written for SmolDapp and is not usable by this fork as is:

-   It needs secrets `FLEEK_PERSONAL_ACCESS_TOKEN`, `FLEEK_PROJECT_ID` and
    `ACCESS_TOKEN`.
-   The IPNS record names in `push-to-ipfs.mjs` and the `owner: smoldapp`
    branch-protection step are hardcoded to SmolDapp.
-   `push-to-ipfs.mjs` exits 1 without the Fleek variables, so the job would
    fail before committing anything.

If Actions is ever enabled on the fork, a push to `main` triggers that job. Do
not add Fleek secrets or repoint the IPNS names without an explicit decision by
the maintainers: that would turn the fork into a second publisher.

## Hazards

-   **`gh` targets the parent repo by default in a fork.** Always pass
    `--repo warpdotgreen/tokenAssets` (or `--repo SmolDapp/tokenAssets` when an
    upstream PR is really intended) to `gh pr create` and friends. An
    accidental PR on SmolDapp is public and notifies their maintainers.
-   **Never open an upstream PR from this fork's `main`** once it has
    fork-only files. Upstream's fork-PR check rejects any changed path outside
    `tokens/` and `chains/`. Branch from `upstream/main`.
-   **The fork's copy of wXCH is stale.** Here `logo-32.png` is 34x32; upstream
    has since replaced the wXCH files (32x32) and added `info.json`. Take
    upstream's version; do not "fix" it locally.
-   **The fork's `list.json` files are stale** (1,488 token folders, 1,485
    listed; wXCH is missing). That is expected for a fork where the bot never
    ran. Do not regenerate and commit them here.
-   `push-to-ipfs.mjs` has a retry bug: `setIPNSRecord(cid, retry)` drops the
    `name` argument. It is upstream's code; report or fix it upstream, not
    here.
-   Wrong address or wrong chain directory is the costly mistake: a logo
    attached to the wrong contract lends warp.green branding to a token that is
    not ours, on a public CDN. No script catches it.
-   Formatting is tabs (`.editorconfig`, `.prettierrc`). Do not run
    `npm run format` across the repo; it would touch upstream-owned files and
    create merge conflicts.

## Do not

-   Edit `_config/`, `.github/scripts/`, `.github/workflows/`, `README.md`,
    `package.json` or lockfiles in the fork. Send those changes upstream.
-   Hand-edit `list.json` or `_info.json`.
-   Add, remove or "clean up" other projects' tokens here.
-   Add testnet tokens, or anything for Chia-side assets.
-   Run `push-to-ipfs.mjs`, or add publishing secrets.
-   Commit `node_modules/` or the `_config/nodeAPI/public/<chainID>` build
    copies (both ignored).
