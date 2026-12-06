# X Algorithm Intelligence Lab

An evidence-led research workspace for understanding X's recommendation system and translating verified findings into practical creator strategy.

## Purpose

Track public changes in X recommendation, ranking, candidate retrieval, visibility filtering, engagement quality, and creator distribution. This project is analytical, not a guide to gaming the platform.

## GPT + GitHub operating contract

- **GitHub is the canonical source of truth.** Research notes, definitions, source records, decisions, changelog, and playbooks live here.
- **GPT is the research and drafting layer.** It may investigate, compare evidence, propose hypotheses, and draft updates, but must align with the latest repository documents before producing project work.
- **No silent terminology drift.** Reuse documented terms. Propose a definition change explicitly and update the glossary/changelog when accepted.
- **Every material claim needs provenance.** Record source URL, publisher, publication or observation date, access date, and evidence class.
- **Separate fact from interpretation.** Never promote a third-party report, anecdote, or hypothesis into a confirmed platform rule.
- **No fabricated algorithm weights or universal growth formulas.** Do not present inferred ranking factors as exact weights.
- **Changes are not synced automatically by this document.** A GPT/GitHub write integration or explicit repository update is required for each change.

## Evidence classes

| Class | Meaning |
|---|---|
| First-party code | Public source code maintained by X or an explicitly attributable X repository |
| First-party statement | Official X documentation, engineering post, or product announcement |
| Independent observation | Reproducible measurement with methodology and limitations |
| Third-party report | Reporting or commentary not independently confirmed |
| Hypothesis | Plausible interpretation requiring validation |
| Opinion | Strategic recommendation, not a factual platform claim |

## Research map

- [Evidence log](evidence-log.md)
- [Initial research note: engagement quality and creator claims](engagement-quality-and-creator-claims.md)
- [Creator playbook](creator-playbook.md)
- [Terminology](glossary.md)
- [Changelog](CHANGELOG.md)

## Primary public code reference

- [eden-lab-x/x-algorithm](https://github.com/eden-lab-x/x-algorithm) — public code and documentation used as a research reference. Confirm repository provenance, commit history, and current contents before attributing implementation details directly to X.

## Research areas

1. Candidate retrieval and recommendation
2. Ranking and prediction
3. Engagement quality and feedback signals
4. Visibility filtering and content eligibility
5. In-network and out-of-network distribution
6. Creator strategy and content packaging
7. Experiments, measurement, and analytics

## Non-goals

- Reverse-engineering private production weights without evidence
- Buying or selling engagement
- Coordinated engagement manipulation, spam, or evasion
- Promising reach, virality, or follower growth

## Update workflow

1. Read this index and the latest relevant research notes before drafting.
2. Capture the exact source and date.
3. Label each claim with an evidence class.
4. Record uncertainty, counter-evidence, and what would falsify the claim.
5. Update the relevant note, evidence log, and changelog in the same change.
6. Keep GPT-produced drafts consistent with the committed repository version.
