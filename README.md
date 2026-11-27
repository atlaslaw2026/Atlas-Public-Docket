# Atlas — public governance docket

## About Atlas

AI shouldn't merely be able to do work; it should have rules governing when it may act, evidence supporting what it believes, durable memory of what happened, and a record showing how a decision became an implementation.

Atlas is a **governed AI/agent operating system**: a work framework that requires evidence, explicit authority, persistent state, an audit trail, and fail-closed execution. It is not a chat log and not a pile of scripts.

Atlas is a portable, model-independent operating and epistemic control layer that lets different AI workers operate from the same governed record of what is known, what is uncertain, what they're authorized to do, and why. A new model or session binds via [AGENTS.md](AGENTS.md) instead of starting epistemically from scratch. Truth has state; reasoning has probability — the AI can still think probabilistically while Atlas keeps the underlying record of what has actually been established.

Sanitized public Atlas governance docket and portfolio. Not the private operational record or a second live Atlas host. Private Room capabilities, enforcement machinery, and operational tooling are not included.

## Start here (about 10 minutes)

**AI agents:** start at [AGENTS.md](AGENTS.md). It explains how to apply the public Atlas standards without the private Atlas runtime.

1. This README — what Atlas is, what Clinton directed, how it responds to real failure modes
2. [GLOSSARY.md](GLOSSARY.md) — plain English for Atlas terms
3. [docket/MATTERS.md](docket/MATTERS.md) — representative traces you can follow end to end
4. [PORTFOLIO.md](PORTFOLIO.md) — what this record is meant to prove
5. [CURRENT_LAW.md](CURRENT_LAW.md) and [architecture/README.md](architecture/README.md) if you want the rules and the loop

**Representative matters**

| Matter | What it shows |
|---|---|
| [PUB-M-001](docket/MATTERS.md#pub-m-001) | Unattended process looked alive but was stalled — heartbeat is not progress |
| [PUB-M-002](docket/MATTERS.md#pub-m-002) | Duplicate construction blocked; discover and reuse before building |
| [PUB-M-003](docket/MATTERS.md#pub-m-003) | CRM lifecycle quality: a finished-looking page is not done |
| [PUB-M-004](docket/MATTERS.md#pub-m-004) | Paper trading: freeze and connectivity are not acceptance |
| [PUB-M-005](docket/MATTERS.md#pub-m-005) | Publication hygiene: private paths do not belong on a public docket |
| [PUB-M-006](docket/MATTERS.md#pub-m-006) | "Proven working" without an acceptance audit — freeze and connectivity are not acceptance (J-0019) |
| [PUB-M-007](docket/MATTERS.md#pub-m-007) | Public governance is not the private runtime — clean-agent entry repair |
| [PUB-M-008](docket/MATTERS.md#pub-m-008) | Trust test: probability gives answers, verification gives truth (O-VERIFICATION-STANDARD) |
| [PUB-M-009](docket/MATTERS.md#pub-m-009) | Action success is not objective completion — verify the resulting state |
| [PUB-M-010](docket/MATTERS.md#pub-m-010) | Delivery readiness: check it the way the other person will open it — first Vested Magistrate adjudication |
| [PUB-M-011](docket/MATTERS.md#pub-m-011) | Pre-publication privacy: private names stay off the public docket — no history rewrites (Art. VIII §5) |
| [PUB-M-012](docket/MATTERS.md#pub-m-012) | Live gate activation: not authorized on this record — magistrate ruled against the Human's informal order |
| [PUB-M-013](docket/MATTERS.md#pub-m-013) | Live gate activation, reconsidered: AUTHORIZED with entered waivers — T7 waived, hardening declined, a known weakness still open |
| [PUB-M-014](docket/MATTERS.md#pub-m-014) | Public docket history rewrite: non-conforming — corrected prospectively, remediation open (D-26) |
| [PUB-M-016](docket/MATTERS.md#pub-m-016) | Human Summons procedure adopted: the Human may summon the one Magistrate Office; no appeal created |
| [PUB-M-018](docket/MATTERS.md#pub-m-018) | Constitutional amendment: no one, including the Human, is above Atlas law (Article I §5–§6) |
| [PUB-M-019](docket/MATTERS.md#pub-m-019) | One clean public text of that amendment: adopted, in force; originals archived unchanged |
| [PUB-M-036](docket/MATTERS.md#pub-m-036) | The Controller asked the Human twice: charter section 6 commands a hold on an unclear address, not a question carried to the Human |
| [PUB-M-037](docket/MATTERS.md#pub-m-037) | An agent's own hold is not the law: J-0018 flags a gap, it does not authorize declining a governed act |

Standing order: [O-PROVE-DONE](law/orders/O-PROVE-DONE.md) — nobody gets to say "done" until someone's tried to prove them wrong.

## What Clinton did

Clinton Brown is the Human whose system this is. He **designed, directed, tested, audited, and governed** Atlas and its AI-assisted implementation: Goal and Orders, what must remain private, what counts as done, and when execution must stop.

This portfolio does **not** claim he personally hand-coded every module. The record shows directed construction, review, and fail-closed rules, with implementation performed by authorized agents under that governance.

## What problem Atlas addresses

Ordinary agent setups fail in predictable ways:

- **Lost state** — the next session cannot reconstruct what was already decided
- **False completion** — a heartbeat, a UI, or a passing vibe is treated as the Goal
- **Unauthorized execution** — send, trade, or build without a recorded grant
- **Weak evidence** — claims without sources, hashes, or labels
- **Duplicate / parallel work** — a second engine because the first was unfamiliar
- **Tool-routing failures** — catalog mention treated as a working capability
- **Unreliable unattended operation** — a process is “running” but making no progress
- **No reconstructable why** — nobody can show filing → ruling → commit → verification

## How Atlas responds

| Failure mode | Atlas response |
|---|---|
| Lost state | Durable docket, jobs, and derived current-state packets (operational memory, not law) |
| False completion | Explicit closure rules; Magistrate review; mechanical PASS is not Human Goal completion; [O-PROVE-DONE](law/orders/O-PROVE-DONE.md): nobody gets to say "done" until someone's tried to prove them wrong |
| Unauthorized execution | Fail-closed gates; paper vs live; send remains ungranted until an Order says otherwise |
| Weak evidence | J-0001 labels (known / inferred / unknown); evidence pointers; private exhibits stay private |
| Duplicate construction | O-GC-002: discover and reuse; replacement needs a recorded mismatch or Human override |
| Tool-routing theater | Catalog presence is not availability; discovery does not grant execution |
| Unattended stall | Liveness ≠ progress; watchdog; bounded workers |
| Unreconstructable action | Trace: filing → review → judgment/order → implementation → commit → verification → closure |

Governing law for agents now: [CURRENT_LAW.md](CURRENT_LAW.md). How to read an Order or Judgment: [law/README.md](law/README.md).

## Public vs private

| Public (this repo) | Private (not here) |
|---|---|
| Governance V2 law, Constitution, Judgments | Secrets, API keys, tokens, vaults |
| Public-safe Orders (some bodies stubbed) | Mailbox, broker account IDs, credential metadata |
| Sanitized docket / traces | Customer/lead records, CRM payloads |
| Architecture and capability documentation | PERSONAL_CONTEXT corpus |
| This git history | Entra-protected Human docket viewer |

Atlas Rules: [AR/README.md](AR/README.md).

Related public work: [atlas-portable-index](https://github.com/atlaslaw2026/atlas-portable-index) (the bind entry point — where a new model or session binds to Atlas and operates from its verified state), [Atlas-Law-Viewer](https://github.com/atlaslaw2026/Atlas-Law-Viewer) (product demo).

See [SECURITY.md](SECURITY.md). If you find a secret or lead-level record here, treat it as an incident.
