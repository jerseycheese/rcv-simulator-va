# Comparables

Other tools that help people learn ranked choice voting (RCV), and how this simulator compares. They're
fellow education projects, and each does something this one doesn't. Checked monthly.

Evidence tiers: **verified** = read from the tool or its own pages; **secondary** = someone else's
description.

## Where we stand

This simulator does one thing: you rank a sample ballot, it joins 19 fixed sample ballots, and you follow your own vote through every round in plain language. Several other tools also let you rank a ballot and see a count. None of the pages checked says it traces your own ballot round by round. No votes were cast on the shared sample ballots, so one of them may do it after you vote.

## Feature matrix

Yes, Partial and No are confirmed. Unknown means the tool's pages don't say. Planned names
the open issue.

| Feature | This simulator | RCV123 | RankedVote | CNN interactive | Alameda County practice ballot | How Votes Flow |
|---|---|---|---|---|---|---|
| **The ballot** | | | | | | |
| Rank a sample ballot yourself | Yes | Yes | Yes | Yes | Yes | No |
| Grid ballot like the paper one | No | Yes | Yes | No | Yes | No |
| Drag-and-drop ranking | No | Yes | Yes | Unknown | No | Unknown |
| Teaches marking mistakes | No | Yes | Unknown | Unknown | Yes | Unknown |
| **The count** | | | | | | |
| Your ballot is counted with other ballots | Yes | Yes | Yes | Yes | No | No |
| Round-by-round tallies | Yes | Yes | Yes | Yes | No | Yes |
| Explains the count in plain language | Yes | Unknown | Yes | Unknown | Partial | Yes |
| Traces your own ballot through each round | Yes | Unknown | Unknown | Unknown | Partial | No |
| Compares the result with a plurality count | Yes | Unknown | Yes | Partial | No | Yes |
| Animates votes moving between candidates | No | Yes | Unknown | Unknown | No | Yes |
| Edit the other voters' ballots | No | Unknown | Unknown | No | No | Yes |
| **Using it** | | | | | | |
| Make your own contest | Partial | Yes | Yes | No | No | Partial |
| Embed it on another site | Planned: #63 (Add an embed view other organizations can drop into their site) | Yes | Yes | Unknown | Unknown | Unknown |
| Languages besides English | No | Yes | Yes | Unknown | Yes | Unknown |
| Share your ranking with a link | Yes | Unknown | Unknown | Unknown | Unknown | No |

How our column was checked:

- Ballot, candidate names and sample electorate: `src/components/Simulator.tsx`, `src/lib/election.ts`.
- Your ballot's path: `src/lib/ballotJourney.ts`, `src/lib/ballotTrace.ts`. Round text: `src/lib/roundExplanation.ts`.
- Plurality comparison: `src/components/MethodComparison.tsx`. Links: `src/lib/shareUrl.ts`.
- "Make your own contest" is Partial because you can rename the four candidates but not add any.

## Gaps

Things other tools offer that this one doesn't:

- A ballot that looks like the paper one, with practice spotting overvotes and duplicate rankings (RCV123, Alameda County).
- More languages (RCV123 offers 24, RankedVote 26, Alameda County 5).
- An embed another organization can paste in (RCV123, RankedVote). Planned in #63 (Add an embed view other organizations can drop into their site).
- Votes that visibly move between candidates (RCV123, How Votes Flow).
- Ready-made scenarios where the outcome changes, and voters you can edit (How Votes Flow).

## Profiles

### RCV123

[Site](https://www.rcv123.org/). Last checked: 2026-12-14

- **What it is:** a free tool for making RCV ballots and practicing on sample ones. (verified)
- **How it works:** three ballot styles, a training mode that points out marking mistakes, keyboard voting, animated vote transfers, and an embedding helper. ([feature list](https://www.rcv123.org/new-features), verified)
- **Worth knowing:** the Virginia Department of Elections embeds an RCV123 practice ballot on its [ranked choice voting page](https://www.elections.virginia.gov/casting-a-ballot/ranked-choice-voting/). (verified)

### RankedVote

[Site](https://www.rankedvote.co/). Last checked: 2026-12-14

- **What it is:** a tool for running ranked choice contests, with a free plan and paid ones. (verified)
- **How it works:** drag-and-drop or grid ballots, sample contests to try, and a results page. For elections, that page explains eliminations and inactive ballots in plain language, using that election's own numbers. ([feature guide](https://www.rankedvote.co/guides/using-rankedvote/key-features), verified)

### CNN: Get the scoop on ranked-choice voting

[Interactive](https://www.cnn.com/interactive/politics/ranked-choice-voting-explained-dg/). Last checked: 2026-12-14

- **What it is:** a news interactive published in June 2025. (verified)
- **How it works:** rank up to five ice cream flavors and follow the count. The other ballots come from a survey of 974 Americans plus earlier visitors. (verified)

### Alameda County practice ballot

[Practice ballot](https://www.alamedacountyca.gov/rov_app/rcv). Last checked: 2026-12-14

- **What it is:** the county registrar's official practice ballot, in five languages. (verified)
- **How it works:** mark a grid ballot with up to five ranks. It shows pictures of a correct ballot, a duplicate ranking and an overvote, then describes how a ballot marked like yours would be counted. It doesn't run a count. (verified)

### How Votes Flow

[Simulator](https://vote.graydonwasil.com/). Last checked: 2026-12-14

- **What it is:** a one-page explanation of single-winner RCV with public [source code](https://github.com/Arrangedgodly/how-votes-flow). (verified)
- **How it works:** arrange 100 fictional ballots in groups, or pick a ready-made scenario, then watch votes move as candidates are eliminated. It compares the first-round leader with the winner. (verified)

## Also in the market

| Tool | What it offers |
|---|---|
| [NYC Votes practice ballot](https://www.nycvotes.org/practice-ballot/) | Rank up to five animals and check that your ballot is valid |
| [RCVis](https://rcvis.com) | Charts of uploaded RCV results |
| [GovFacts explorer](https://govfacts.org/tools/ranked-choice-voting-explorer/) | Steps through three preset scenarios |
| [FairVote](https://fairvote.org/our-reforms/ranked-choice-voting/try-ranked-choice-voting/) | Points people to RankedVote and RCV123 |
| [Ranked Choice Voting Resource Center](https://www.rcvresources.org/voters) | Videos and lessons (secondary) |

## Sources

Each tool's own pages, linked above, read 2026-12-14.
