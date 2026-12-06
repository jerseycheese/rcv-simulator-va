# RCV Simulator (Virginia)

A voter-education simulator for ranked-choice voting. Rank a sample election, see what happens to your ballot round-by-round, get a plain-language explanation of why.

Built for Virginia, but forks cleanly for any state.

**Live:** https://jerseycheese.github.io/rcv-simulator-va/

**Status:** Live on GitHub Pages. Core simulator built — a ballot ranked with per-candidate number menus, round-by-round tally, plain-language explanations, candidate renaming, a plurality-vs-RCV comparison, and shareable links (`?r=Aisha Patel,Carmen Ortiz` pre-ranks the ballot). Next up: custom candidate lists.

## Why this exists

Practice ballots already exist, including the [RCV123](https://www.rcv123.org/) one that [Virginia's Department of Elections](https://www.elections.virginia.gov/casting-a-ballot/ranked-choice-voting/) embeds. This simulator concentrates on what happens after you rank: it walks through a sample election round by round in plain language, shows where your ballot goes, and compares the result with a plurality count. It's open source and static, so another group can fork it.

## MVP scope

- Sample election (4 fictional candidates) with a ranked ballot interface.
- User ranks candidates 1–N.
- Submit runs round-by-round elimination, shows tallies and who got eliminated each round.
- Plain-language explanation per round ("Candidate X was out after this round. If a voter ranked someone still in the race, the ballot moves to that person. If not, the ballot stops.").
- Mobile-responsive, static-deployed.

Stretch: custom candidate lists, embed-friendly version any org can drop into their site.

## Stack

- Next.js 15 (App Router) with `output: 'export'` for static deployment.
- TypeScript + Tailwind.
- [`ranked-voting`](https://www.npmjs.com/package/ranked-voting) ([repo](https://github.com/mikey-t/ranked-voting-ts), MIT) counts the IRV rounds. `src/lib/election.ts` adds Virginia's rule for a tie for last: one candidate drawn by lot goes out per round, instead of all of them.
- Local component state, no backend, no auth.
- Deploys to GitHub Pages via Actions (`.github/workflows/deploy.yml`) on push to `main`.

## Getting started

You need Node 24 and npm. CI runs Node 24, and `npm test` runs the TypeScript test files directly, which older Node versions can't do.

```bash
npm install
npm run dev
```

The dev script prints the URL when it starts. In the main checkout that is http://localhost:3000. A linked git worktree gets its own port between 3001 and 3899, so use the printed URL. `PORT=3050 npm run dev` picks the port yourself. CLAUDE.md has the details.

Two things look scary but are fine. `npm install` prints a deprecated `tar` warning and an audit count. Next.js also warns about "multiple lockfiles" if your checkout sits inside another one, such as a worktree under `.claude/worktrees/`.

To run the checks:

```bash
npm test
npm run type-check
npm run lint
```

To produce the static site:

```bash
npm run build
# output in ./out/
```

## License

MIT. Fork it for your state.
