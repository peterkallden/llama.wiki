# FlyDelta algorithms

This page describes the algorithms used by the bounded FlyDelta phases. It is
an experimental search system, not gradient training: each algorithm proposes
or evaluates a small intervention, while the host owns model execution,
verification, budget and state transitions.

Let `h_l` denote the hidden representation at layer `l`, `d` a candidate
direction, and `alpha` its dose. A sparse sideband applies:

$$h'_l = h_l + alpha_l d_l$$

where the selected layer set and all coefficients are bounded by the current
phase. A model result supplies a host verifier outcome and compact diagnostics:
cosine, progress, leakage, shift norm and, when available, the
teacher-forced decision-margin delta.

## Execution class: diagnostics before generation

The algorithms do not generate a full completion for every proposal. A
diagnostic arm evaluates the prompt, may capture state, and obtains
teacher-forced margin/geometry with `n_predict=0`. It is then ranked by
search fitness. Only the bounded top-K frontier plus a fresh baseline are
given full generation and host Oracle verification.

This applies to Whirlpool/region search, BootstrapZoom, AdaptiveAlpha,
orthogonal controls, Shallow/Deep and TFO-lite. The split reduces execution
cost without changing proposal order, phase budgets or lifecycle authority:
diagnostics cannot create a counterfactual outcome by themselves.

AdaptiveAlpha retains sequential adaptive ordering: each safe diagnostic probe
may proceed to its full counterfactual evaluation. It does not precompute an
independent top-K population like the staged coefficient waves.

## 1. Whirlpool: WHERE search

Whirlpool is the normal bounded region search. It probes candidate layer
regions and doses, ranks their safety and utility, then recentres later rounds
on a promising local region. It answers WHERE; it does not create a
multidimensional direction basis or promotion evidence.

For a region `R` and arm `a`, the host returns a compact score based on
verifier margin where available, otherwise safe geometry. The policy retains
only a safe, promising continuation. A `HELPED` arm is preferred, but a safe
diagnostic `UNKNOWN` arm can continue search without becoming learning credit.

New jobs also reserve one previously unvisited allowed layer outside the local radius
per round through `whirlpool_global_probes_per_round`. It consumes the same round budget;
it is bounded exploration, not an extra inference allowance. Legacy envelopes missing
the field retain their original local-only policy. Historical guidance may advise
the regional order under its own mode/compatibility rules.

## 2. Bootstrap and BootstrapZoom: rank-one surface

Bootstrap tests the first rank-one surface. BootstrapZoom then persists the
best local profile, arm diagnostics and remaining budget, so the next worker
slice resumes rather than replays completed work.

The normalized layer profile `p` has unit L2 energy:

$$\lVert p \rVert_2 = 1$$

This makes different layer masks comparable. BootstrapZoom changes a local
profile and scale under the same bounded rank-one direction; it does not open
a new worker lane or claim a new evidence axis.

## 3. AdaptiveAlpha: HOW-MUCH search

AdaptiveAlpha continues a promising rank-one BootstrapZoom state. It first
expands geometrically, then performs golden-section refinement within observed
safe bounds, followed by an optional minimum-effective bracket after a
verified improvement.

~~~text
seed alpha
  -> geometric expansion
  -> safe bracket
  -> golden-section zoom
  -> optional minimum-effective HELPED bracket
~~~

Each golden-section iteration counts actual new model evaluations; reused
bracket points are not disguised as extra work. A rising response stopped by
budget is `range_not_exhausted`, not plateau evidence. This algorithm changes
only search utility and the next bounded action, never evidence rank.

## 4. Natural-basis controls: Shallow, Deep and TFO-lite

Compatible host-certified samples form a natural evidence matrix `D`. Effective
rank, alignment stability and condition bounds decide the maximum depth:

| Depth | Gate | Work |
| --- | --- | --- |
| Bootstrap | rank-one evidence | local region and dose work |
| Shallow | at least two compatible samples and effective rank at least two | small rank-two controls |
| Deep | at least six compatible samples, stable geometry and valid condition | broader basis and controls |

Shallow and Deep first evaluate a small rank-two control set. For a
two-direction basis, the standard controls include:

$$[1,0],\quad [0,1],\quad [1,1]/\sqrt{2},\quad [1,-1]/\sqrt{2}$$

The `1/sqrt(2)` normalization keeps combined controls comparable to singleton
energy. Only after positive Deep utility may TFO-lite perform bounded
coefficient proposals over the basis:

$$h'_l = h_l + \sum_i c_i d_{i,l}$$

Coordinate search and TFO-lite are separate coefficient strategies. Coordinate search
tests bounded signed coordinates and controls. TFO-lite starts a seeded small population,
keeps a useful safe parent and perturbs it with a shrinking radius:

$$c_{j,t+1}=bound(c_t^*+\epsilon_{j,t}),\qquad
\epsilon_{j,t,i}\sim U(-r_t,r_t),\quad r_t=step\cdot exploration\_scale/(t+2).$$

Its fitness uses margin delta (or host quality fallback), coefficient cost, leakage and
harm penalties. Populations are deduplicated and limited by actual evaluations. Guidance
may reorder execution, but results return to population order before parent/tie decisions.
Calibrated `direction_dose` normalizes a proposed direction by the composed basis norm,
then explores nearby allowed doses; the legacy raw path bounds coefficients directly.
See [Dose and experiments](FlyDelta-Dose-and-Experiments).

## 5. Rank-one plateau and orthogonal residual search

When BootstrapZoom remains safe and locally useful but shows diminishing gain,
Rank1PlateauGate can request one experimental second axis. The residual is fit
from the actual intervention descriptors, not merely different alpha values.
Alpha-only probes remain collinear and cannot manufacture a new dimension.

Decision-margin response is preferred. When it is absent, the search may use
the documented geometry fallback:

$$g = \sqrt{progress^2 + leakage^2}$$

Safe `UNKNOWN` and `NEUTRAL` arms may contribute a search response; `HARMED`
arms are excluded. The fit yields one residual direction and positive/negative
probes. A resulting rank-two surface is `search_derived`: it may improve
search_rank, but never evidence_rank or promotion eligibility.

## 6. Representation augmentation

Augmentation is the fallback when no useful residual axis is found. The host
qualifies a donor context, captures both target and target-plus-donor at the
same compatible location, and forms:

$$c = h(target + donor) - h(target)$$

It then removes the component already represented by the permitted natural
evidence surface `Q`:

$$c_\perp = (I - P_Q)c$$

The V0 controls test the existing surface, `c_perp`, and normalized positive
and negative combinations. A failed orthogonal axis is deliberately not folded
into this residual. Augmentation can add at most one experimental search axis;
it cannot claim new natural evidence or learning credit.

## 7. Concept synthesis

Concept synthesis uses host-verified matched baseline, conditioned and control
trajectories at a persisted local anchor layer. It control-residualises those
trajectories and builds a raw, trimmed or diagonal-whitened rank-one candidate:

$$d_{concept} = whiten(trim(residualised\ contrast))$$

This notation describes the builder family, not a claim that every configured
run uses every transformation. The persisted result is an
`experimental_only` graft direction. It replaces WHAT, preserves the existing
WHERE anchor and BootstrapZoom HOW-MUCH resume state, then re-enters ordinary
Bootstrap for normal controls and verification.

The current synthesis set can contain two comparable positive strategies:
`control_residualized` and `positive_prototype`. An explicit host-verified
undesired capture may additionally contribute a non-standalone repulsion
component:

$$d_{repel} = control - negative$$

It is admissible only beside verified positive material and a protected
control. It may participate in a later paired low-rank/coefficient basis, but
never becomes an independent rank-one answer or earns learning credit.

An explicit layer-localization challenge repeats verified capture/synthesis per authorized
layer and produces a family of actual layer-bound directions. Whirlpool can test only
those realizations. It does not transplant one captured vector across layers. The inherited
anchor becomes a search prior; diagnostics and verified relocalization remain distinct.
See [Concepts and synthesis](FlyDelta-Concepts-and-Synthesis).

## 8. Causal residual patch diagnostics

The internal causal patch seam is separate from a FlyDelta sideband. Given one
prepared F32 layer-input vector `v` at absolute prompt position `p`, it can
replace or add at that row:

$$h_{l,p}' = v \qquad \text{or} \qquad h_{l,p}' = h_{l,p} + v$$

It is request-scoped, serialized and fail-closed for a mismatched
layer/position/width. Prompt/KV reuse is disabled. The seam is used to test a
causal hypothesis with full-generation Oracle evaluation; it creates no
artifact, learning credit, promotion or activation authority.

## Optional local coefficient sensitivity

TFO-lite can propose one next-population candidate from matched coordinate probes at the
initial zero center, using actual symmetric applied coefficients and teacher-forced margins:

$$s_j=\frac{m(+a e_j)-m(-a e_j)}{2a},\qquad
(ss^T+\lambda(B^TB+I))\,\Delta c=\tau s.$$

The regularized solution is clipped to the coefficient trust ball. Every coordinate needs
a valid pair; unavailable, asymmetric, safety-limited or known-harmed probes cannot contribute.
Flat signal yields no proposal. One `sensitivity_proposal` uses an existing population slot,
does not change the TFO anchor and adds no unbudgeted calls or posterior changes.

This is a local heuristic, not exact constrained optimization or a protected-behavior model.
The C++ seam defaults off, requires at least `2*rank` population slots, two iterations and
a candidate budget above `2*rank`, and has no daemon JSON/model switch. DoseController,
Oracle and lifecycle gates remain. The [sensitivity guide](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/flydelta-coefficient-sensitivity.md)
describes the matched model smoke; inconclusive/no-executed-proposal runs establish no benefit.

## Shared low-rank wave execution

For a basis `B` with embedding width `d` and rank `r`, and a wave of `m`
coefficient rows `C`, the backend can compose:

$$V = BC^T,\qquad B\in\mathbb{R}^{d\times r},\quad C\in\mathbb{R}^{m\times r}$$

The wave shares the basis rather than uploading a separate dense vector for
every arm. Compatible basis and composed-wave buffers stay resident for reuse;
the key includes basis identity, rank, width, layer layout, device identity and
exact coefficient rows. Lookup happens before normalization/allocation, and
batch lifetime must extend through graph completion.

This path is enabled by default for eligible Deep/TFO waves with at least two
parallel sequences. Single-row tails and incompatible/unsupported requests
use the established sparse path; graph execution failure aborts the batch.
Telemetry distinguishes requested, bound and actually applied overlays.
Backend batching by itself does not establish GPU residency or speedup.

Experimental rank sweeps measure independent capture-pair geometry separately
from learning-eligible evidence rank. Replayed or derived samples cannot turn
a rank-N smoke into production evidence. Recorded matching sparse/factorized
outputs establish execution agreement on those fixtures, not adaptation quality.

## Progress and historical ordering

A strict `UNKNOWN` pair can still have a host-assessed `IMPROVED` goal transition.
An anchor is retained only with compatible objective/verifier identity, known control
coverage and no lost parent goal. Coordinate search replays the full basis-bound center,
perturbs it locally and reserves at least half of its proposals for independent exploration.
Calibrated TFO can also restore the physical center. A normalized direction alone does
not reconstruct the original coefficients and dose.

The shared posterior math estimates outcome/coverage separately; FlyDelta adds a bounded
partial-progress utility without turning it into learning credit. See [Outcome guidance](Outcome-Guidance)
for equations, shadow mode and the separate Deep subset qualification gate.

## Authority boundaries

~~~text
evidence depth  -> search capacity
search utility  -> permitted expenditure
host outcome    -> learning and promotion credit
~~~

No equation above bypasses this separation. The model backend may batch
independent arms, but the CPU/host remains responsible for proposing arms,
forming brackets, enforcing budgets, applying UtilityGate and advancing the
lifecycle.

Source: [FlyDelta design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md).
