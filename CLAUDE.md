# CLAUDE.md — RCV Simulator (Virginia)

Voter-education tool: an interactive ranked-choice voting simulator built for Virginia audiences, forkable for any state. Next.js 15 App Router, fully static (`output: 'export'` in next.config.mjs) — no backend, no API routes, no analytics, no external data at runtime. The civic framing is a feature, not styling: non-partisan content, plain language, accessible palette.

## Run it

```bash
npm run dev    # bash scripts/dev.sh — computes this checkout's port, frees it, starts next dev
```

Port logic (`scripts/worktree-port.cjs`):

- Main checkout: 3000.
- Linked worktrees: a stable hash of the worktree path mapped into 3001–3899, so each worktree keeps its own port across sessions.
- Override: `PORT=3050 npm run dev` wins.

Needs Node 24 (what CI runs). `npm install` prints a deprecated `tar` warning and an audit count, and Next warns about multiple lockfiles when a worktree sits inside another checkout. Both are harmless.

Verify: the dev script prints the chosen port; `curl -s localhost:<port> | head -1` returns HTML. Don't hardcode 3000 in tooling — only the main checkout owns it, and the narraitor project's dev server (a separate repo) also defaults to 3000, so don't run both main checkouts at once.

## Test and lint

```bash
npm test             # node --test tests/*.test.ts (Node's built-in runner; TS runs natively)
npm run type-check   # tsc --noEmit --incremental false
npm run lint         # eslint . (flat config: next/core-web-vitals + next/typescript)
npm run format       # prettier --write . (optional; not a gate)
```

Type-check, lint, and tests all must pass before any commit. Passing: `npm test` reports every test passing with exit 0; type-check and lint exit clean. CI (`.github/workflows/ci.yml`) runs the same checks plus the build on every push and PR.

## Layout

```
src/app/          layout.tsx, page.tsx (mounts the Simulator), globals.css (civic palette)
src/components/   Simulator.tsx (ballot + state), RoundCard.tsx (round tallies),
                  MethodComparison.tsx (plurality vs RCV side by side)
src/lib/          election.ts (ballot types + tabulation via the ranked-voting lib),
                  ballotJourney.ts / ballotTrace.ts (plain-language ballot explanations),
                  colors.ts (stable candidate colors), roundExplanation.ts,
                  savedBallot.ts (in-progress ballot in localStorage),
                  shareUrl.ts (ranking in the `?r=` query string)
tests/            *.test.ts per lib module
scripts/          dev.sh, worktree-port.cjs, kill-port.sh (port management)
.github/workflows/ ci.yml (checks + build on every push and PR),
                  deploy.yml (publishes to GitHub Pages on every push to main)
PRODUCT.md        users, purpose, and the non-partisan and plain-language constraints
DESIGN.md         palette tokens, typography, and the accessibility floor
docs/comparables.md  other RCV learning tools and how this one compares
```

## Hard rules

- Static export: no API routes, no SSR data fetching, no next/image optimization (`unoptimized: true`). Build output is `out/`.
- Don't reimplement IRV. The `ranked-voting` npm package counts the rounds; `src/lib/election.ts` wraps it and owns Virginia's tie-for-last rule. When candidates tie for last, `countWithSingleEliminations` draws one by lot to go out, because the library would drop them all at once. That loop is the tie rule, not a second IRV.
- Civic neutrality: sample candidates keep non-partisan blurbs (housing, schools, parks — no parties, no ideology). Explanations stay plain-language; jargon like "exhausted ballot" gets explained in place.
- The palette is colorblind-aware with AA contrast on the paper background (documented in globals.css). Don't introduce colors outside it.
- Candidate names are user-editable state. Keep the prototype-pollution guard (`__proto__` keys) and collision-proof name keys — both were deliberate fixes.

## Common tasks

1. Change tabulation behavior or sample data: `src/lib/election.ts`, then `npm test` (election.test.ts covers transfers, renames, tie breaks, and the plurality comparison).
2. Adjust round-by-round explanations: `ballotJourney.ts` / `roundExplanation.ts` plus their tests.
3. Visual changes: stay inside the globals.css palette; verify mobile at <640px (that breakpoint had a dedicated fix pass).

## Known failure modes

- Port already in use → kill-port.sh stops this checkout's own old `next dev` (SIGTERM, then SIGKILL). Any other listener makes `npm run dev` exit and print what owns the port; deal with that process or set `PORT`. Clients of the port are never touched.
- Hydration warnings → some were deliberately suppressed; check git history before "fixing" them.

## Pointers

- README.md — MVP scope, stack, and status. Live on GitHub Pages at https://jerseycheese.github.io/rcv-simulator-va/, deployed by `deploy.yml`.
- scripts/worktree-port.cjs — the port derivation, commented.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, worked through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` at the repo root, with ADRs under `docs/adr/` once a decision is recorded. See `docs/agents/domain.md`.
