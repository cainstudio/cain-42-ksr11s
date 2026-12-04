# KSR-11S — next bottleneck

The diagnosis-guided representation produced a large gain (+0.197 over the KSR-8
scalar improver, +0.176 over undirected structural search, +0.139 over a 2x
compute control) and transferred to two held-out families (+0.143). It did **not**
compound, credit attribution added **0.000**, one family regressed (XORAND -0.057),
and the shuffled-label probe admitted noise in 7/12 cells.

The next binding constraint is therefore not search breadth. It is the
**diagnosis's coverage**: the diagnostic templates cover single parities, AND/OR
pairs and majorities, but not their compositions (XORAND). The next experiment
should learn compositions of diagnosed atoms as first-class hypotheses, and
should measure whether the diagnostic class generalises to a family prepared
outside this repository. External reproduction remains 0.

## Exploratory composition check (NOT sealed, NOT public)

An unsealed post-hoc check (`KSR11S_EXPLORATORY_COMPOSITION.json`) added compositions
of the top diagnosed atoms as first-class templates. On the existing salts the
dev-selected composition-aware diagnosis reached **1.000 on XORAND** (the family the
sealed KSR-11S diagnosis regressed) while holding 1.000 on PAR4 and DNF2, and did not
improve the two held-out families. This is a signal for the next preregistration, not
evidence: it is not OMEGA-sealed, it reuses the KSR-11S salts, and its selection rule
differs from the sealed protocol.

Next: **KSR-11T** — preregister the composition-aware diagnosis on three fresh salts,
with the same controls (human library, scalar mutation, undirected structure, 2x compute,
restart), the no-regression gate as primary, and a held-out family prepared outside this
repository.
