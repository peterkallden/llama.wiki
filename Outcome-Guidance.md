# Historical outcome guidance

Outcome guidance uses verified history to advise bounded search. The shared statistical
core estimates how often an outcome is known and, conditional on that, which outcome
occurs. Domain adapters retain ownership of meaning, compatibility, grouping and truth.
FlyDelta intervention history and SemiOracle search history never become one mixed corpus.

Positive-only concept capture/synthesis creates no intervention observation, including
UNKNOWN, and does not update these posteriors. Its persisted geometry diagnostics remain
descriptive; a later actually executed/verified intervention uses the ordinary outcome path.

## Posterior and utility

For weighted known/unknown counts, the core uses a Beta posterior for verifiability and
a Dirichlet posterior for the known categories:

$$p_K \sim \operatorname{Beta}(a+n_K,b+n_U),\qquad
\boldsymbol{p}\mid K \sim \operatorname{Dirichlet}(\boldsymbol{\alpha}+\boldsymbol{n}).$$

Unknown observations can inform coverage without becoming negative behavioral outcomes.
Each independent fixture group contributes at most one normalized unit per category;
repeated arms are not independent experiments. A compatible coarser partition can supply
bounded prior weight. Identity includes scope, model/runtime or RuleSet, verifier,
objective and search policy as appropriate to the domain.

FlyDelta combines HELPED/HARMED utility with a separate partial-progress posterior:

$$U = P(K)\,[P(HELPED\mid K)-\lambda P(HARMED\mid K)]
 + \rho P(K_p)P(IMPROVED\mid K_p).$$

Here `harm_penalty` defaults to 5 and `progress_reward` to 0.25. Solved/HELPED observations
do not also earn an actual partial-success reward. Missing control coverage cannot
establish regression-free progress. The weight is host policy, not a measured optimum.
A posterior mean or seeded Thompson draw can order candidates within the allowed search.
Reported intervals are approximate marginal diagnostics; products of their bounds do
not establish a joint 95-percent credible interval.

```mermaid
flowchart LR
    A[Host-verified observations] --> B[Immutable compatible history snapshot]
    B --> C[Domain-specific grouping and projection]
    C --> D[Shared Beta and Dirichlet math]
    D --> E[Bounded domain ordering decision]
    E --> F[Existing search and verifier]
    F --> A
```

## Modes and selection authority

`off` skips automatic adviser history work. Default `shadow` records predictions and
hypothetical order without changing the executed selection or ordinary model-call count.
`experimental` permits bounded guidance where the decision point allows it. Deep's
full-generation subset additionally needs a compatible qualification; otherwise its
effective mode remains shadow even when experimental was requested.

Opt-in matched evaluation freezes ordinary, guided and random Top-K sets, executes their
deduplicated union through the existing batch runner and records actual outcomes.
It spends additional bounded inference. Deep qualification requires at least 20
independent fixture groups, positive paired utility lower bound and no increased harm
or progress-regression rate. Qualification is specific to budget, policy, model and scope,
and cannot grant promotion or activation. Equal-share batch time is an allocation, not
measured standalone latency or proof of speedup.

Cross-fixture history supports a forecast; earlier waves of the current fixture provide
separately scoped local progress. Local rows cannot increase qualification fixture counts.
Each wave freezes its history/cursor; retry reuses that decision, while a later committed
wave may consume new evidence. A resumed anchor must preserve its parent's achieved goals.

## SemiOracle and inspection

SemiOracle uses separate exact-search successor/suffix categories and its own configuration.
Exact A* always selects minimum `f=g+h`; guidance only orders the permitted frontier.
Target Hunt can opt into a host-bounded focal frontier. Unknown siblings and budget stops
are not proven dead ends. See [SemiOracle](SemiOracle) for proof and cost guarantees.

Read-only `prediction.predict` accepts host-issued candidate references, not model-supplied
features or outcomes. Default `family: "flydelta"` returns chronological estimates using
earlier compatible fixtures; `family: "target_hunt"` is retrospective under the active
RuleSet. These are estimates for observed references, not arbitrary future interventions.
`insufficient_history` is not a failure label. Explicit inspection remains available when
the automatic adviser is off, subject to host tool policy.

Cross-behavior backoff and other-session project history are separate opt-ins under
`runtime.adaptation.outcome_guidance.generalization`, both false by default. Neither
changes the automatic search policy or mixes domains. See the [generalization example](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-outcome-generalization.json).

## Source anchors

- [Shared posterior implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/prediction/outcome-guidance.cpp)
- [FlyDelta history, qualification and prediction boundary](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md#historical-outcome-guidance-for-whirlpool-deep-and-tfo-lite)
- [Partial progress and reproducible waves](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-architecture.md#partial-progress-outcome-guidance)
- [SemiOracle history adapter](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-semi-oracle.md#historical-ordering-for-algebra-search)
