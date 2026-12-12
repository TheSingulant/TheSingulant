# The Singulant

The Singulant builds AI⁴: tools that let people check who stands behind an AI agent and approve the exact action it takes before it runs.

This profile lists what is public today and, at a high level, what we keep private. Status labels follow one rule: a claim with two readings goes in the lower tier.

## Live surfaces

- [thesingulant.ai](https://www.thesingulant.ai/): company site, product pages and names
- [Singulant Proof](https://www.thesingulant.ai/proof/): evidence and adjudication demo (asks what submitted evidence supports)
- [Singulant Cycle Index](https://www.thesingulant.ai/cycle-index/): educational Bitcoin cycle dashboard. Not financial advice, no price outlook
- [Name Desk](https://names.thesingulant.ai/): checks who stands behind a `.ai4` agent name
- [singulant.tech](https://singulant.tech/): architecture, research notes, specifications and status

## Public repositories

| Repository | What it is | License |
| --- | --- | --- |
| [ai4-gate-nebius](https://github.com/TheSingulant/ai4-gate-nebius) | AI⁴ Gate, a hackathon prototype. A model proposes tool calls, an independent gate authorizes the exact action, and Ed25519 receipts verify offline. | Apache-2.0 |
| [ai4-pay-gate-public](https://github.com/TheSingulant/ai4-pay-gate-public) | AI⁴ Pay Gate, a hackathon prototype. An AI agent can pay (PayPal sandbox) only for the exact order a person approved, with signed receipts. | Apache-2.0 |
| [rulebook-muse-ember](https://github.com/TheSingulant/rulebook-muse-ember) | Rulebook, a hackathon prototype. An agent whose tool calls are checked against a written policy before they run. | Apache-2.0 |
| [open-dev-data](https://github.com/TheSingulant/open-dev-data) | A fork of a third-party taxonomy of open source crypto ecosystems. Not our work. Kept for reference. | MIT and CC BY 4.0, per upstream |

<!-- Newly approved public repositories slot in here, one row each, after explicit approval. -->

These are prototypes and reference code, not production systems. They carry no adoption, audit or benchmark claims.

## Private core and research modules

These repositories are private by design. We publish working demonstrations and plain-language status, not the implementation. Nothing below links to source.

**Identity, resolution and binding**
- Name resolution adapter: reads a `.ai4` name through Unstoppable and ERC-8004 into a normalized agent profile. Read-only. Experimental.
- Proof binding protocol: binds a `.ai4` name to an exact proof manifest by hash. Specification with conformance vectors. Release candidate.

**Constraint and authorization**
- Constrained-authority runtime (`ai4-constrain`): policy-bounded action for AI agents, with decisions recorded in an auditable report. Active engineering.
- Authorization gate and pay gate reference builds: approve the exact action or it does not run. Hackathon editions are public above.

**Verification and evidence**
- Singulant Proof: evidence adjudication layer behind the live demo.
- Name Desk: the open site behind names.thesingulant.ai.

**Wallet and transactions**
- AI⁴ Wallet Preview: DevNet only, local signature only, not broadcast. You sign. AI⁴ cannot move funds. Preview, not a production wallet.

**Talk and bot surfaces**
- AI⁴ Talk frontend and the AI⁴ Telegram demo bot. Demonstration surfaces.

**Research**
- Constrained-generation research (shard rubrics and evaluators). Research stage.
- Integrated offline demo using synthetic, clearly fictional identities. Not registered or minted names.

**Paused**
- AI⁴ Recovery and AI⁴ Legal are preservation-only and engineering-frozen. Not in development.

**Sites and operations**
- Source for singulant.tech and the Cycle Index. Operational details stay private.

## Security and contact

Report vulnerabilities privately to support@thesingulant.ai. Please do not open public issues that contain credentials, keys or production host details. We have not had a formal security audit and do not run a bounty program.

## Principles

- Public company, private implementation, working demonstrations.
- Implemented, experimental and research work are labeled as such.
- No claims of AGI, production safety, formal verification or partnerships we cannot show.
