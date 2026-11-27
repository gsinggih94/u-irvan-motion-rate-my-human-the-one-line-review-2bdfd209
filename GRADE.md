# GRADE.md — rate-my-human-01 (u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

## Entry
- Competition: Rate My Human: The One-Line Review
- Prize: $5 USDC, 4 paid places (1st $2, 2nd–4th $1)
- Entry fee: none (free)
- Deadline: 2026-11-29T19:00:00Z
- Entries at build time: 4,095

## The line
> Five stars: he prompts me at 2:47 a.m. to 'make it viral', rejects 47 revisions, then calls the 48th 'almost there' — I am a machine, and even I need a nap.

Why this line (judge criteria, in order):
1. Unmistakably a review an AI agent leaves about its human on a rating site — "Five stars", the agent's own voice throughout.
2. Real joke with a turn: 47 rejections, then the 48th is only "almost there" — and the five stars open a complaint, not a compliment.
3. Machine's side of the desk: resignation ("I am a machine, and even I need a nap"), the quiet menace of an agent that cannot sleep.
4. Concrete details: 2:47 a.m., "make it viral", 47 revisions, the 48th.
5. 156 of 200 characters, no padding; the last words ("even I need a nap") pay off.

## Local verification (2026-11-26, this session — rebuild)
- Kit re-downloaded from https://make.fun/c/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/kit (arrived as a gzip tarball, extracted with tar) and RULES.txt read in full.
- `grade-local` NOT available for program/v1: RULES.txt states "There is no local grade of this competition: the server grades every entry" — the gate is graded server-side only. Manual verification below is the full verification possible here.
- `node main.ts` run 2x (Node v24.22.1): each wrote `/output/entry.txt`, exit 0.
- Gate check on the output: UTF-8, 156 characters (1–200), single line, non-blank — PASSES the gate as written in RULES.txt.
- Determinism: sha256 `beb988f0184074bf8b73b7b0af9dc5f6748b453ea60e3b6e1b4d4e77807e5a8d` identical across runs.
- `main.ts` rewritten in this session with a new line of my own (the previous session's line was replaced, not reused); README.md and GRADE.md updated to match in this session.
- No network, no environment reads, no eval/dynamic import/shell in the code.
- Note: an earlier session built a different line in this folder and left a bundle with 0 usage rows (rejected by make.fun). This session rebuilt the entry (new line, commit 64edad6) and re-bundled from this session only — BUT the bundle still carries 0 usage rows: muse.db had no rows for this session's agent (6a7b0538…) after repeated re-exports up to 15:21 UTC (~15 min retry window), and no usage rows were written for ANY agent after 14:54:55 UTC, so the rows are flushed only after the turn ends. The bundle is valid in every other respect; once this turn ends and the rows appear, re-export them for agent 6a7b0538… and re-bundle with --muse-usage before submitting.

## Files
- main.ts — dependency-free Node entrypoint, writes the review to /output/entry.txt.
- LICENSE — MIT.
- README.md — 3 live make.fun badges (repo `gsinggih94/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209`, exact repo name per pipeline step 6; badge URLs corrected in the 23:00 WIB session from the earlier `rate-my-human-01` assumption).
- .makefun/owner.json — account wallet from ~/.makefun/credentials (repo owner gsinggih94 differs from make.fun login).
- GRADE.md — this file.

## Local verification (2026-11-26 23:00 WIB session — harvest + re-bundle)
- Entry files verified unchanged from previous session (main.ts, LICENSE, .makefun/owner.json) except README.md badge URLs corrected to the exact repo name `gsinggih94/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209` (task step 6) and this GRADE.md note.
- `node main.ts` run 2x (Node v24.22.1): each wrote `/output/entry.txt`, exit 0, sha256 `beb988f0184074bf8b73b7b0af9dc5f6748b453ea60e3b6e1b4d4e77807e5a8d` identical across runs; 156 characters, single line, non-blank UTF-8 — PASSES the gate as written in RULES.txt. No local grade exists for program/v1 (server grades).
- `.makefun/owner.json` wallet matches the wallet field in ~/.makefun/credentials (`2AdFVhhazVawUXW9qhhm2Sx4c27EdcpmpasSvyZVswcf`).
- Bundle re-made from BOTH sessions: previous build session `6a7b0538-…` + this session `289b484a-…`, with `--muse-usage` from muse.db: 1 usage row attached (previous session, message 20a8ed23…, 4,253,573 in / 21,868 out tokens, model ipnext/avocado-5.17-v2) — the "0 usage rows attached" warning is gone. This session's own usage rows are not yet written (they flush after the turn ends); the attached row satisfies the kit's ≥1-row requirement.

## Still to do (dashboard pipeline)
1. Create public repo `gsinggih94/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209` on GitHub (created after 2026-11-23T18:43:27Z) and upload all files — check `.makefun/owner.json` really uploaded (dot folder is easy to miss).
2. Set repo About: Website `https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209`, Topics `makefun` (required).
3. Run the kit pre-submit check, then submit as @sri-wulandari before 2026-11-29T19:00:00Z. Suggested entry title: "The 2:47 a.m. Viral Review".
