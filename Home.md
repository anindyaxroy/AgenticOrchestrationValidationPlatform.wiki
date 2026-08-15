# Conceptual Model & Theoretical Framework

## Conceptual Model

Figure summarises the framework: a process trace is reduced to the
six-feature state vector described in Chapter 4; the RL agent (and, for
comparison, the greedy baseline) maps that state to a recommended action;
the action is routed through the human-in-the-loop gate for approval or
rejection; and H1–H3 are the specific, falsifiable claims about how three
of the six features are theorized to relate to that action-recommendation
step. H4 is tested separately, on trace-level feature differences by
conformance label, and is not itself a step in this pipeline (see
[H4 note](#a-note-on-h4-and-this-figure) below).

<img width="494" height="236" alt="image" src="https://github.com/user-attachments/assets/b007182c-5059-45fe-a229-14838a789e13" />


**Figure: ** Conceptual model: process trace to HITL-gated action
recommendation, with H1–H3 annotated at the points of the pipeline they
concern. Solid arrows indicate data/control flow; dashed arrows indicate
the hypothesized relationships tested in Chapter 5.

### Pipeline steps

| Step | Description |
|---|---|
| Process trace (XES event log) | Raw input case from BPI 2012 / BPI 2017 / PDC 2016 |
| State vector (6 features, Ch. 4) | MDP feature extraction, including conformance label where available |
| Conformance label (`pdc:isPos`, where available) | PDC 2016-only signal feeding the state vector |
| RL agent / greedy baseline | Action-selection policy under comparison |
| Recommended action | Output routed to human reviewer |
| HITL review (approve/reject) | Human-in-the-loop gate |

## 3.4 Theoretical Framework: Constructs and Hypotheses

Each of the six state-vector features is a construct grounded in the
literature reviewed in Chapter 2. H1–H4 are specified ahead of the
analysis that tests them, so they function as genuine a priori
predictions, not post-hoc rationalisations.

| ID | Hypothesis | Grounding | Test basis |
|---|---|---|---|
| **H1** | Bottleneck score is positively associated with the agent recommending a parallelisation or reallocation action, relative to states with lower bottleneck score. | Little's Law (Little, 1961) | Full trace set (n≈200), agent output vs. computed feature |
| **H2** | The performance gap between the RL agent and the greedy baseline is larger on high-rework-probability traces than on low-rework-probability traces. | Dumas et al. (2018) | Stratified re-analysis of the robustness reruns (Track A) |
| **H3** | SLA risk index is positively associated with the agent recommending a prioritisation or reordering action, relative to states with lower SLA risk. | Reijers (2003) | Full trace set (n≈200), agent output vs. computed feature |
| **H4** | Non-conforming traces exhibit higher bottleneck score and rework probability than conforming traces. | van der Aalst (2016) | Labelled subset only (`pdc:isPos` present, PDC 2016) |

All four hypotheses are reported whichever direction the data supports;
none are pre-committed to a positive result.

### Retained descriptive (non-hypothesized) features

Cost variance, resource utilisation, and dominant activity share are
retained in the state vector as covariates and reported descriptively in
Chapter 5, but are not independently hypothesized. This is stated
explicitly rather than left implicit — silently dropping three of six
state features from the theoretical discussion would understate what the
model actually conditions its decisions on. These may be revisited as
hypothesis-bearing constructs in future work (e.g. once timestamped data
allows cost variance to be tied to actual elapsed cost).

### A note on H4 and this figure

H4 does not appear as a dashed arrow in Figure 3.1. H1–H3 all test a
relationship between a state feature and the **action-recommendation
step** (agent output vs. computed feature) — that's the pipeline the
figure draws. H4 tests something structurally different: whether
non-conforming traces differ from conforming traces **on the state
features themselves** (bottleneck score, rework probability), evaluated
only on the PDC 2016 labelled subset, upstream of and independent of
which action gets recommended. It's a feature-level comparison, not a
feature→action relationship, so it has no natural arrow to draw into this
particular pipeline. This is a legitimate reason to omit it — but the
prose introducing the figure should say so explicitly (as above) rather
than claiming all four are "annotated at the points of the pipeline they
concern," which overstates what Figure 3.1 actually shows.

## Related open questions (going into supervisor review)

- Whether a matched-pool re-run is needed before submission to address
  the BPI 2012→2017 effect-size jump (a pattern also visible in PDC 2016
  Training vs. Test/GroundTruth).
- Whether H4's conformance-split analysis, as currently scoped to the
  PDC 2016 labelled subset only, needs any additional cross-dataset
  validation.
- Whether BPI 2019 is still needed as a fourth dataset given three
  datasets already show a consistent qualitative RL-vs-greedy pattern.

## References cited in this section

- Little, J. D. C. (1961). A proof for the queuing formula: *L = λW*.
  *Operations Research, 9*(3), 383–387.
- Dumas, M., La Rosa, M., Mendling, J., & Reijers, H. A. (2018).
  *Fundamentals of Business Process Management* (2nd ed.). Springer.
- Reijers, H. A. (2003). *Design and Control of Workflow Processes:
  Business Process Management for the Service Industry*. Springer.
- van der Aalst, W. M. P. (2016). *Process Mining: Data Science in
  Action* (2nd ed.). Springer.
