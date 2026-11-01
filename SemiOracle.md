# SemiOracle

SemiOracle provides host-side verification for declared, bounded rule
families: small two-player placement games, one-variable linear equations over exact
rational numbers, and Target Hunt mazes. A deterministic verifier still needs trustworthy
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

## Target Hunt and search guarantees

Target Hunt separates a fixed movement RuleSet from individual map problems.
`oracle.problem.define` admits a bounded rectangular map with start/target positions;
verified legal moves update host state, while `oracle.goal.search` returns a proof path
without executing it. Maps are at most 32 by 32. A proved path is `SATISFIED`, exhausted
reachable space is `VIOLATED`, and a budget stop is `UNKNOWN`. This domain grants no
teaching/FlyDelta credit.

For exact A*, `f(n)=g(n)+h(n)` remains primary. Historical order can precede or follow
`h` only among equal-f entries. Target Hunt can use focal A* instead:

$$FOCAL=\{n\in OPEN:f(n)\leq w\min_{m\in OPEN}f(m)\},\qquad 1\leq w\leq2.$$

The host sets `w`; a proof may establish the selected suboptimality bound without
establishing exact optimality. Algebra always remains exact. Inferred rules, invalid
transitions and overflow do not become exhaustive negative proofs.

```json
{
  "runtime": {
    "adaptation": {
      "semi_oracle": {
        "search": {"algorithm": "exact", "suboptimality_bound": 1.0},
        "outcome_guidance": {
          "mode": "shadow",
          "sampling_policy": "posterior_sampling",
          "seed": 0,
          "max_history_evaluations": 128
        }
      }
    }
  }
}
```

Merge this fragment into a host configuration and restart. Guidance freezes a bounded
history projection per search, groups repeated fixtures and excludes the current fixture.
Default shadow preserves ordinary execution; experimental guidance orders only legal
frontier choices. Algebra suffix history and Target Hunt history retain distinct vocabularies.
Unexpanded siblings and budget stops remain unknown; independent BFS truth used by the
maze evaluation smoke never enters prediction features. The read-only `prediction.predict`
tool can inspect Target Hunt history under the active RuleSet. See [Outcome guidance](Outcome-Guidance).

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
