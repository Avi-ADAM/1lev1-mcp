# Ivory Tower (מגדל השן) tools

Ivory Tower (https://ivory-tower.1lev1.com) is 1lev1's site for **mapping an
inquiry**: questions, the positions that answer them, the arguments and evidence
for and against, syntheses, and documents others can answer passage by passage.
It runs on the same 1lev1 account.

## Its rule is the opposite of a rikma's

A rikma decides: silence is consent, and a proposal matures on its clock. Ivory
Tower **decides nothing**. There is no vote, no clock, no "approved". A claim's
status comes only from the shape of the map - *unchallenged*, *contested* (an
objection still stands) or *answered* (every objection was countered). Stances
are never counted. So:

- Never describe anything on the map as accepted, rejected or agreed.
- Write only in the person's own name, and only what they said. Use
  `attributedTo` for a view held by someone else ("Kant", "the city council"),
  so a debate can be mapped without putting words in the person's mouth.
- Never set a stance the person did not state. Stances are private unless they
  ask to publish.
- Nothing is overwritten: an edit is a new revision, a link that gained a step is
  kept and marked superseded, a dead end stays on the map.

The bridge to 1lev1 is one tool, `carryToRikma`: when a branch reaches something
that needs doing, it becomes an open mission or a process in one of the
person's rikmas, linked back to the discussion. From there the rikma's own
consent rules apply.

## Connecting

The tools live behind their own MCP address, for someone who works only there:

```
https://api.1lev1.com/api/mcp/tower
```

Sign in with the 1lev1 account (OAuth, the same flow as the main server; in
Hermes, a second `mcp_servers` entry with `auth: oauth` and
`hermes mcp login <name>`). An API key narrowed to some rikmas or operations does
not reach it. Confirm against `tools/list`: the set below is what the server
lists today.

## Tools

| Tool | Tier | What it does |
|---|---|---|
| `listSpaces` | read | The spaces the person can read: every public space and the members-only spaces of their rikmas. **Start here** - it gives the `slug` the other tools take. |
| `getSpace` | read | A space's entry points: root questions (with response counts), documents, what was added lately. |
| `getNode` | read | One node in full: text, what it responds to, its responses by relation, structural status, the person's stance, `canAdd` (what fits under it), `insertStep` options, and any rikma work it led to. |
| `getTree` | read | Everything under a node as an indented outline. A node reached twice is marked `shownAbove`. |
| `getDocument` | read | A document in reading order: each block, the responses to it (and which passage each answers), and its alternatives. |
| `listRevisions` | read | Every revision of a node, newest first. |
| `listMyRikmas` | read | The person's 1lev1 rikmas - the ones that can hold a space or receive work. |
| `createSpace` | write | Open a space for a field of inquiry, optionally held by a rikma (only then can it be members-only, or open to read but written by members). **Confirm the address and who can read it first.** |
| `addNode` | write | Add a question, position, argument, evidence, synthesis or document. Anything but a question or a document responds to a node with a relation: `answers`, `refines`, `supports`, `opposes`, `premise`, `alternativeTo`, `arisesFrom`. `respondsTo.passage` answers one exact passage. |
| `addBlock` | write | Append a block to a document (its author only). |
| `moveBlock` | write | Swap a block with its neighbour (`edgeId` from `getDocument`; author only). |
| `linkNodes` | write | Connect an existing node to another claim it also bears on (from responder to what it responds to). |
| `reviseNode` | write | A new revision of the person's own node. Anyone else answers with `addNode` instead. |
| `insertStep` | write | Turn A → C into A → B → C. `edgeId` and allowed relations come from `getNode`. |
| `synthesize` | write | Unite two or more positions; they all stay on the map. |
| `setInquiryStatus` | write | The author marks a branch `exploring`, `concluded`, `deadEnd` or `parked`, with a reason (`none` clears it). |
| `setStance` | write | The person's own stance: `agree`, `disagree`, `unsure` (`none` removes it). Private unless `publish`. **Only when they state it.** |
| `carryToRikma` | prepare | Open a branch as an open mission or a process in one of the person's rikmas, linked back. In a rikma with several members a mission is a proposal the rikma decides. **Read the rikma, name and note back and call only on their yes.** |

## Recipes

**"What is being discussed about X?"** `listSpaces` -> `getSpace` -> `getTree`
on the root question. Summarise by structural status: what still stands
contested, what was answered, which branches are dead ends and why.

**"Add my argument."** `getNode` on the claim, check `canAdd`, then `addNode`
with the relation the person meant (`supports` / `opposes` / `premise`). Read the
text back before writing; it goes out under their name.

**"This needs doing."** `listMyRikmas`, then `carryToRikma` on their yes. Tell
them the rikma will decide it by its own rules - nothing is settled on the map.
