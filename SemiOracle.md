# SemiOracle

SemiOracle provides host-side verification for declared, bounded rule
families: small two-player placement games and one-variable linear equations
over exact rational numbers. A deterministic verifier still needs trustworthy
rules, so each assertion retains declared, verified or inferred provenance.
RuleSet identity, revision, session state, search budget and scope are host-owned.

## Runtime flow

```mermaid
flowchart LR
    A[Explicit user rules] --> B[Validate and bind RuleSet revision]
    B --> C[Host-owned session state]
    C --> D[Model proposes action or rewrite]
    D --> E[Deterministic local verifier]
    E -->|proved transition| C
    E --> F[Durable result and proof]
    F --> G[Verified contrast or offline demonstration]
```

`oracle.ruleset.define` accepts a bounded flat RuleSpec. `oracle.action.verify`
accepts only an action; the host supplies the active board/equation and checks
it. A proved transition advances state; `VIOLATED` or `UNKNOWN` leaves it
unchanged. Corrected rules create an immutable new revision with fresh state.

Placement strategy uses bounded memoized minimax. Legal but worse moves are
preferences, not rule violations: two actions must have complete persisted
proofs from the same state/revision, with strictly different outcomes
(`loss < draw < win`). Ties produce no preference.

For algebra, `oracle.goal.search` uses a bounded A* rewrite graph with exact
rational equivalence checks on every edge. It returns a proof path toward
`x = rational` without advancing the active equation. The teaching producer
may use its first verified successor; it does not present the solver's final
solution as model output. Budget exhaustion yields `UNKNOWN`.

## Learning destinations

| Destination | Admission |
| --- | --- |
| FlyDelta teaching relation | Same-session/revision verified contrast, proof/evaluation refs and matched control; source is `semi_oracle_preference` |
| Offline SFT | Curator-approved, redaction-attested host demonstration with persisted proof; no invented model occurrence/recovery counts |
| Offline DPO | Strictly preferred/rejected same-state pair, both proofs, plus explicit `allow_host_verified_dpo_pairs` corpus opt-in |

Inferred rules, incomplete proofs and unknown verdicts cannot earn training
credit. The daemon's dedicated relation provider passes accepted interactions
through the existing evidence, teaching-material and capture pipeline. A
runtime preference signal alone is not a completed FlyDelta capture or a
demonstration of improved model behavior.

Game examples use a symmetry-canonical `split_group_key` so equivalent
rotated/reflected states remain in one corpus split. RuleSet revision and
side-to-move are part of that identity. SFT/DPO reuse the shared corpus and
trainer queue; no new training store or automatic activation is introduced.

## Source anchors

- [RuleSet, verification, search and teaching design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-semi-oracle.md)
- [Shared bounded search implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/adaptation/semi-oracle-search.cpp)
- [Model adaptation](Model-Adaptation), [FlyDelta concepts](FlyDelta-Concepts-and-Synthesis)
