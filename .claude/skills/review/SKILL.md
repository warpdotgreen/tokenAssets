---
name: review
description: Review the current branch's diff against the default branch of warpdotgreen/tokenAssets (a fork of SmolDapp/tokenAssets). Use when asked to review a branch, PR or pending change in this repo, or before opening a PR here or upstream, to check token addresses and chain directories, logo files and dimensions, the verify scripts, generated lists, upstream-merge friendliness, and CI/IPFS impact.
---

# Review a tokenAssets change

Read `AGENTS.md` first. It holds the repo rules this checklist enforces.

This review is read-only. Do not fix, commit, push or comment on GitHub unless
the user asks. Report findings in the format at the end.

## 1. Get the diff

Decide which base the branch is meant for. A branch cut from `upstream/main`
for a SmolDapp PR must be diffed against `upstream/main`; anything else against
`origin/main`.

```
git fetch origin
git fetch upstream            # skip if the remote is unreachable, and say so
git merge-base --is-ancestor upstream/main HEAD && echo "based on upstream/main"

BASE=origin/main              # or upstream/main
git diff --stat "$BASE"...HEAD
git diff --name-status "$BASE"...HEAD
git diff "$BASE"...HEAD -- . ':(exclude)*.png'
git status --short            # uncommitted work is part of the review
```

Binary files show no diff. Inspect every added or changed image directly
(`file`, and open SVGs as text). If the diff touches thousands of files, it is
an upstream sync or a mistake: review the shape (`--stat`, `--name-status`),
not every asset, and apply item 5.

## 2. Checklist

Work through every item. For each one, either report findings or record it as
"considered, N/A" with the reason.

### 2.1 Address and chain directory

-   Path is exactly `tokens/<chainID>/<address>/`. `<chainID>` is a decimal EVM
    chain ID, and it is the chain the contract is actually deployed on (`1`
    Ethereum, `8453` Base). Mainnet only.
-   Folder name is `0x` + 40 hex characters, **all lowercase**. Check the name
    as git stores it (`git ls-tree -r --name-only HEAD -- tokens/<chainID>/`),
    not as the filesystem shows it: macOS hides case differences.
-   No second folder for the same address in another case.
-   For warp.green tokens, the address matches the warp.green sources of truth
    in the sibling checkouts, compared case-insensitively:
    `../docs/developers/contract-addresses.md`,
    `../warp-ui/src/app/bridge/config.tsx`, `../watcher/config.mainnet.json`.
    Report which sources you matched. If the sibling repos are not available,
    say the address is unverified; do not assume it is right.
-   The address is the token contract, not the portal, bridge, a pool or a
    testnet deployment.
-   This is the highest-severity class. The verify scripts cannot catch a
    wrong address or wrong chain.

### 2.2 Required files, formats, sizes

For each added or changed token or chain folder:

-   `logo.svg`, `logo-32.png`, `logo-128.png` all present, with exactly those
    names.
-   `file <folder>/*.png` reports `PNG image data, 32 x 32` and `128 x 128`.
    Not 34x32, not a renamed JPEG. No script checks this.
-   `logo.svg` is real vector: no `data:` URIs, no base64, no `<image>`, no
    `<script>`, no `on*=` handlers, no external `href`/`xlink:href`. Under
    150 KB (`wc -c`). Flag `<text>`/`<tspan>` as a warning (font-dependent).
-   The three files show the same logo (view them if you can).
-   No stray files in the folder (`.DS_Store`, source art, `logo.png`).
    Upstream allows only the three logos, `logo-alt.svg`, `logo-alt-32.png`,
    `logo-alt-128.png` and `info.json`.
-   If `info.json` is present: valid JSON; `name` and `symbol` non-empty
    strings; `decimals` a non-negative integer matching the contract; only
    `description`, `website`, `tags` as extras.

### 2.3 Verify scripts

From the repo root:

```
node ./.github/scripts/verify-tokens.mjs
node ./.github/scripts/verify-chains.mjs
```

Both must print `Ok: all files match schema definitions!`. They need
`node_modules` (`npm ci`, slow). If you cannot run them, say so; do not report
them as passing. A pass covers only lowercase names, file presence and base64
in SVGs, so it never substitutes for 2.1 and 2.2.

### 2.4 Generated files

-   `tokens/list.json`, `tokens/<chainID>/list.json`, `tokens/_info.json` and
    `chains/_info.json` should **not** be in the diff. Upstream's bot
    regenerates them on `main` after merge. Flag hand edits and accidental
    output of `generate-lists.mjs` or `push-to-ipfs.mjs`.
-   `git status` shows no leftover changes to those files from running the
    scripts during the review.

### 2.5 Upstream-merge friendliness

-   Fork-only changes stay outside upstream-owned paths: `tokens/`, `chains/`,
    `_config/`, `.github/`, `README.md`, `package.json`, lockfiles,
    `.editorconfig`, `.prettierrc`. A change there will conflict on the next
    `git merge upstream/main`; it should go upstream instead.
-   A branch intended as a SmolDapp PR is based on `upstream/main` and changes
    only `tokens/` and `chains/` (upstream's fork-PR check rejects anything
    else, so it must not carry `AGENTS.md`, `CLAUDE.md` or `.claude/`).
-   No mass reformatting, renames or deletions of other projects' assets.
-   No changes to other projects' tokens at all, unless that is the stated
    purpose.
-   For an upstream sync: it is a merge of `upstream/main` (or a fast-forward),
    not a rebase or a hand copy; fork-only files survive; and `AGENTS.md` has
    been re-checked against the new scripts and workflows.

### 2.6 CI and IPFS impact

-   Any change to `.github/workflows/` or `.github/scripts/` is high scrutiny.
    `build.yml` runs on every push to `main`, commits to `main`, and publishes
    to IPFS/IPNS under names hardcoded to SmolDapp.
-   No new secrets, no changed IPNS record names, no repointed
    `owner`/`repo` in the branch-protection steps, unless the PR says the
    maintainers decided to publish from the fork.
-   No workflow that runs PR-supplied code with secrets
    (`pull_request_target` plus checkout of the PR head plus `npm install` or
    script execution).
-   Does merging this to `main` trigger anything? State what, given whether
    Actions is enabled on the fork (`gh api
    'repos/warpdotgreen/tokenAssets/actions/runs?per_page=1' --jq .total_count`).

### 2.7 Consumers

-   Sibling warp.green repos do not read from this repo or from
    `assets.smold.app` (see `AGENTS.md`). Re-check if the change claims
    otherwise: `grep -rIn -iE "tokenAssets|smold\.app" ../warp-ui/src ../docs`.
-   External consumers key on `<chainID>/<lowercase address>/<file name>`.
    Renaming or deleting an existing folder or file breaks their URLs once the
    change reaches upstream. Flag any rename or delete of an existing asset.
-   If the token's address or symbol changed in `warp-ui` or the docs, the
    asset path here (and upstream) must follow, and the upstream PR requirement
    that the docs display the address must still hold.

### 2.8 Docs and hygiene

-   If the change alters behaviour that `AGENTS.md` or this skill describes
    (commands, rules, CI, sync procedure), those files are updated too.
-   No `node_modules/`, build output, editor files or secrets committed.
-   Commit messages and PR target: the PR goes to `warpdotgreen/tokenAssets`
    unless an upstream PR was explicitly intended.

## 3. Output format

Report in this order, and nothing else.

**Summary**: two or three sentences: what the change does, the base you diffed
against, and the verdict (`approve`, `approve with nits`, `changes needed`).

**Findings**, most severe first. One per line:

```
[severity] path/to/file:line - what is wrong. Why it matters. What to do.
```

-   Severities: `blocker` (wrong address or chain, missing or invalid required
    file, verify fails, publishes or leaks something, breaks upstream sync),
    `major` (will be rejected upstream, wrong dimensions, generated files
    committed, edits to upstream-owned paths), `minor` (hygiene, stray files,
    doc drift), `nit`.
-   Use `file:line` for text files. For binary files or whole folders use the
    path alone and put the measured fact in the text (for example
    `tokens/8453/0x.../logo-32.png - 34 x 32, must be 32 x 32`).
-   State only what you checked. Mark anything unconfirmed as unverified and
    say what would confirm it.
-   If there are no findings, write `No findings.`

**Checklist**: one line per item 2.1 to 2.8, each exactly one of:

```
2.x <name>: checked - <what you ran or compared, and the result>
2.x <name>: considered, N/A - <why it does not apply to this diff>
2.x <name>: not checked - <what blocked it>
```

Every item must appear. Never omit an item because it did not apply.

**Commands run**: the verify and inspection commands you ran, with pass/fail.
