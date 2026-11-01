# FlyDelta architectural model

FlyDelta is best understood as a host-supervised, stagewise control system for
small interventions in a frozen model's representation space. It is more
precise than describing the system only as activation steering:

> FlyDelta searches and evaluates low-dimensional, reversible interventions
> against host-defined semantic objectives while the base model weights remain
> unchanged.

This page is an architectural model and mathematical interpretation of the
design. It does not claim that every representation is globally linear, that
every candidate is useful, or that the current implementation performs
gradient-based training.

## Frozen model, bounded control

Treat a transformer as a sequence of nonlinear layer transitions:

$$h_{l+1} = F_l(h_l)$$

FlyDelta can apply a sparse sideband at a selected layer and prompt position:

$$h'_{l,t} = h_{l,t} + B_{l,t}(z)c$$

where:

| Symbol | Architectural meaning |
| --- | --- |
| `h_{l,t}` | The frozen model representation at layer `l` and position `t`. |
| `z` | Host-resolved semantic context, applicability and compatibility identity. |
| `B_{l,t}(z)` | A small direction or basis selected for the compatible local surface. |
| `c` | Bounded scale or coefficient vector chosen by search. |

The rank-one case is the familiar steering form:

$$h'_{l,t} = h_{l,t} + alpha d_{l,t}$$

For a low-rank basis, the model receives a controlled combination:

$$h'_{l,t} = h_{l,t} + \sum_{i=1}^{r} c_i d_{i,l,t}$$

This makes the design a low-dimensional control problem inside a
high-dimensional nonlinear system. The system does not assume that one
direction applies everywhere: identity, layer, position, task and local search
surface constrain whether a direction may be considered.

## WHAT, WHERE and HOW MUCH

The architecture intentionally factors an intervention into three questions:

~~~text
WHAT       a contrastive direction or small basis B
WHERE      a compatible layer, region and sometimes prompt position
HOW MUCH   alpha, layer profile or coefficient vector c
~~~

Whirlpool and local refinement seek WHERE. Concept/direction builders supply
WHAT. BootstrapZoom, AdaptiveAlpha and coefficient search seek HOW MUCH. This
separation matters because a correct semantic direction at an unsuitable
layer, or an appropriate layer with an unsafe dose, is not a useful
intervention.

~~~mermaid
flowchart LR
    Z[Host semantic context and applicability] --> W[WHAT: contrastive direction or basis]
    Z --> R[WHERE: local layer or region]
    W --> I[Bounded intervention]
    R --> I
    C[HOW MUCH: alpha or coefficients] --> I
    I --> M[Frozen model execution]
    M --> O[Host Oracle and counterfactual result]
    O --> S[Persisted search state and next bounded slice]
~~~

## Contrastive coordinates, not absolute concepts

FlyDelta does not treat a concept as an unconstrained absolute vector. It
constructs directions from host-verified contrasts relative to a local control
state.

For means over compatible captures, useful examples are:

$$d_{prefer} = mu_+ - mu_0$$

$$d_{avoid} = mu_0 - mu_-$$

where `mu_+` is a verified desired behaviour, `mu_0` a neutral/control state,
and `mu_-` an independently verified undesired behaviour. The current
semantic sources express the same idea:

| Source | Architectural role |
| --- | --- |
| `control_residualized` | Removes the matched control response from a conditioned-versus-baseline contrast. |
| `positive_prototype` | Builds a preferred direction from independently verified positive and neutral material. |
| `negative_repulsion` | Provides a direction away from an explicitly verified undesired behaviour; it is support for a paired basis, not a standalone answer. |

Diagonal whitening changes the metric, not the semantic contrast. A simplified
coordinate-wise view is:

$$d_i = \frac{mu_{+,i} - mu_{-,i}}{sigma_i^2 + epsilon}$$

This is a diagonal approximation to down-weighting representation coordinates
that naturally vary strongly. It is why the estimator is more than a raw
difference of hidden states: the contrast defines the semantic target, while
the whitening metric reduces the influence of noisy coordinates.

## Local subspaces rather than one universal vector

When preferred and avoid directions are both useful, FlyDelta can represent a
small local subspace:

$$B = [d_{prefer}, d_{avoid}]$$

and search bounded coefficients:

$$c^* = \arg\max_{c \in C} U_{Oracle}(f_theta(h + Bc))$$

subject to layer, dose, leakage, geometry, control and execution constraints.
This does not assert that every model concept has a single global subspace.
The architectural hypothesis is more conservative:

$$concept(x) \approx local\ subspace\ conditioned\ on\ context$$

That is why direction reuse carries WHAT forward only as a challenger. It
must re-establish WHERE and HOW MUCH on the new local surface.

## Stagewise residual improvement

FlyDelta can be viewed as a constrained stagewise process. A bounded
intervention produces a new evaluated state; a later slice may target the
remaining semantic error rather than restarting from an abstract original
concept:

$$F_{n+1} = F_n + Delta_n$$

$$Delta_n = \arg\max_{Delta \in D_n} U_{Oracle}(F_n + Delta)$$

with the requirement that protected controls do not regress. This resembles
stagewise additive modelling or boosting as an *architectural analogy*: small
components are added to reduce residual error. It is not a claim that FlyDelta
computes a functional gradient, trains weak learners, or has unconstrained
online learning.

The current `IMPROVED` semantic-progress state is important in this model. A
candidate can move an operation, dataset or argument structure closer to the
verified target while still failing strict Oracle evaluation. That progress is
search state only. It may justify a later bounded residual iteration, but it
does not create `HELPED` evidence, promotion credit or activation authority.

The implementation now makes that continuation concrete through a durable basis/applied-
coefficient anchor, objective assessment and next-wave intent. A replacement must preserve
the parent's achieved goals under known control coverage; score improvement alone cannot
justify losing one. History-guided ordering can reuse local progress separately from
independent fixture evidence. See [Outcome guidance](Outcome-Guidance) and
[Dose and experiments](FlyDelta-Dose-and-Experiments). This realizes a bounded residual
search mechanism without establishing the boosting analogy as a measured learning result.

## Host-verified closed loop, not reinforcement learning

The model does not define its own objective or grant itself a reward. The
closed loop is deliberately split:

~~~text
host defines fixture, applicability and controls
  -> FlyDelta proposes a bounded intervention
  -> frozen model executes
  -> host Oracle evaluates semantic result
  -> paired counterfactual classifies the outcome
  -> host-owned lifecycle decides what may continue
~~~

The paired counterfactual is the authoritative semantic outcome:

| Baseline | Candidate | Outcome |
| --- | --- | --- |
| fails | passes | `HELPED` |
| passes | fails | `HARMED` |
| passes | passes | `NEUTRAL` |
| fails | fails | `UNKNOWN` |
| unknown or not executed | any | `UNKNOWN` |

This is closer to bounded adaptive control with an external verifier than to
autonomous reinforcement learning. Diagnostics, teacher-forced margins and
semantic progress can prioritize a search; only the host-verifiable
full-generation comparison can create an outcome for lifecycle decisions.

## Causal patching is a separate localisation instrument

The request-scoped causal residual patch seam tests whether replacing or
adding a prepared layer-input state at a particular coordinate can affect a
decision:

$$h'_{l,t} = v \qquad \text{or} \qquad h'_{l,t} = h_{l,t} + v$$

It helps test WHERE and causal sensitivity. It does not construct a durable
FlyDelta artifact, select a sideband or alter the learning/promotion
lifecycle. This separation keeps a local causal experiment from being
mistaken for a deployable intervention.

## Deployment preserves the same control boundary

The canary lifecycle is part of the architecture, not a detached operational
detail. A project-compatible direction can be reused as a bounded challenger,
and policy mode can admit a progress-only first canary with a deterministic
cohort, finite traffic, observation budget and expiry. The candidate remains
separate from the active binding. A progress-only canary cannot activate
itself; promotion-backed evaluation and explicit host lifecycle operations are
still required.

~~~text
experimental direction
  -> bounded local search
  -> host Oracle and counterfactual result
  -> review journal
  -> optional progress-only canary
  -> separate promotion-backed active decision
~~~

## Design invariants

1. The base GGUF is immutable.
2. Evidence, semantic truth, scope and authority are host-owned.
3. A direction is compatible only within its declared identities and
   applicability constraints.
4. Search capacity, search expenditure, learning credit and activation are
   different decisions.
5. Reuse and canary routing are bounded experiments, not implicit activation.
6. The host Oracle, not model self-description or a geometric score, decides
   behavioural success.

For execution states and phase transitions, see [FlyDelta sideband learning](FlyDelta-Sideband-Learning).
For equations and individual algorithms, see [FlyDelta algorithms](FlyDelta-Algorithms).
For reuse and bounded deployment, see [FlyDelta reuse and canary](FlyDelta-Reuse-and-Canary).

## Source anchors

- [FlyDelta architecture and status](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md)
- [FlyDelta contracts and algorithms](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/adaptation/flydelta)
