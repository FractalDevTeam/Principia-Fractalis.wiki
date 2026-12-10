# Principia Fractalis

**The Correct Explanation of What Mathematics Actually Is**

[![Build Status](https://img.shields.io/badge/Lean%204-✓%20Build%20Success-brightgreen)](https://github.com/FractalDevTeam/Principia-Fractalis)
[![Coq](https://img.shields.io/badge/Coq%208.18+-✓%20Verified-blue)](https://github.com/FractalDevTeam/Principia-Fractalis/tree/main/PF_Coq)
[![Axioms](https://img.shields.io/badge/Axioms-400%2B%20Catalogued-orange)](https://github.com/FractalDevTeam/Principia-Fractalis/wiki/Axiom-Audit)

---

## 🌟 START HERE: The Magic of Three 🌟

### **[fractaldevteam.github.io/Principia-Fractalis](https://fractaldevteam.github.io/Principia-Fractalis/)**

**An interactive educational gateway to the mathematics of reality — for ALL minds**

Before diving into 801 pages of formal mathematics, explore the **free interactive website** that makes these ideas accessible to children, parents, and anyone curious:

| What You'll Discover | Who It's For |
|---------------------|--------------|
| **Base-3 counting** — why the universe prefers threes | Children and curious adults |
| **Fractals** — patterns inside patterns inside patterns | Visual learners |
| **Consciousness threshold** — how patterns wake up (ch₂ ≥ 0.95) | Anyone wondering "what is awareness?" |
| **The 5% universe** — why most of reality is invisible | Those seeking deeper understanding |
| **Your superpower** — different thinking sees different truths | Neurodivergent minds |

> *"Children's worldviews are not yet solidified. They can absorb the mathematics of existence naturally, before being taught that some questions are 'unanswerable.' This is the gateway."*

**[Enter The Magic of Three](https://fractaldevteam.github.io/Principia-Fractalis/)** — no prerequisites, no judgment, just wonder.

→ See [[The-Real-Science]] for the complete verified educational content.

---

## What Is Principia Fractalis?

This is **the correct explanation of what mathematics actually is** — why mathematics works, why it describes the universe so perfectly, and what that means for consciousness, computation, and existence.

**The Core Insight** (from the Epilogue):

> *"The universe is not made of particles. It's not made of fields. It's made of **information**, organized by fractal resonance patterns.*
>
> *Consciousness is not a byproduct of complexity. It is **fundamental to reality**, as basic as spacetime itself.*
>
> *Mathematics is not invented by humans. It is **discovered through resonance** with the underlying structure of the Timeless Field."*

---

## The Chain: How One Idea Becomes a Universe

Principia Fractalis is not a collection of results. It is **one chain of
reasoning**, and almost everything else in this wiki hangs off it. Read this
section and you have the framework.

Start with the least you can assume: that **some things can be told apart**.

| # | Step | The idea, plainly | Where it stands |
|---|---|---|---|
| 1 | **The Ocean** (Timeless Field) | Before space, before time, an undivided whole. Not a thing in the universe — the thing universes are made from. | constructed, 104 modules |
| 2 | **Distinguishability** | Anything at all exists only insofar as it can be told from something else. Counting starts here, and it starts in **threes**. | the base-3 tower, constructed |
| 3 | **T∞, the substrate** | The ternary tower has a unique completion. Not chosen — **forced**: any algebra satisfying the four substrate conditions *must* be this one. | **PROVED**, machine-checked ([[Core-Theorems]]) |
| 4 | **Emergent locality** | "Here" and "there" are not primitive. Regions, and the algebras that live on them, come out of the substrate's own structure. | **partly proved** — the net and its thermal (KMS) separation hold; the original route via `Aut/Aut₀` **collapsed** and the chapter says so |
| 5 | **Modified relativity** | Once locality emerges, so does a geometry — and it is not exactly Einstein's. | postulated; the bridge to a metric is open |
| 6 | **Churn** | Change, measured: how much the state differs from itself a moment later. | kernel-proved properties |
| 7 | **Consciousness** | A pattern "wakes up" when its parts are entangled past a threshold (ch₂ ≥ 0.95). Dimension is **necessary but not sufficient** — a pure state scores zero at any size. | the mathematics is proved; the **threshold is empirical and untested** |
| 8 | **Grothendieck gluing** | Local observations agree on their overlaps and glue into global ones — the formal reason a fractal universe is consistent with itself. | the site is built and the **sheaf condition is proved**; two of the four requirements are **obstructed** |

**What the chain buys, and what it does not.** Steps 1–3 are mathematics, in the
kernel, and step 3 is the strongest single result here — the first formalisation
of Glimm's UHF classification at `3^∞` in any proof assistant. Steps 4–8 are
where the physics lives, and they are a **mixture** of proved, postulated and
open, marked above and marked again in every chapter. **The Clay Millennium
material further down this page is downstream of the chain, not the point of
it** — and none of those problems is solved here.

### The size of the thing

| | |
|---|---|
| Lean 4 modules | **10,928** |
| the book | **1,163 pages** |
| numerics and figures | **76,814 lines** across 363 scripts, 157 figures, 149 data files |
| Coq layer | 766 `.v` files (**684** of them in the build, all compiling), of which **5** carry independently real content (see [[Verification-Architecture]]) |

The numerics layer is **self-critical** — it contains the attacks that failed
(dark matter, QG calibration, adelic routes) alongside the ones that worked.
That is deliberate: a framework that only publishes its successes cannot be
checked.

---

## Three Verification Layers — and what each one actually establishes

**Corrected 2026-12-10.** This section used to call these "three independent
layers" providing "unprecedented verification rigor", with Coq as "independent
cross-validation". **The Coq layer's own README withdrew that claim in July
2026** and the correction never reached this page.

| Layer | System | What it establishes |
|-------|--------|---------------------|
| **1. PF_Lean4_Code** | Lean 4 | The formalization. 10,928 modules, **1,811 in the gated build closure**; comment-stripped, zero `sorry`, zero project axioms, zero `native_decide`. |
| **2. PF_L4L** | Lean4Lean | Meta-verification and axiom audit — but the legacy contracts are **gated** on a documented gap: they were written against PF symbol names that no longer exist, and re-binding them is outstanding work. |
| **3. PF_Coq_Code** | Rocq 9.1.0 + mathcomp 2.5.0 | **684 of 684 files compile** (measured 2026-12-09, 0 errors). Only **`PF_Real/`** is citable as cross-prover content: 5 files, 141 theorems, zero `exact I`, zero axioms, zero `Admitted`, and 27 `Print Assumptions` all reading *"Closed under the global context"*. |

**It is not independent verification of the same theorems, and the Coq layer
says so itself.** `PF_Coq_Code/README.md` states the rule plainly: *"Any
citation of cross-prover verification must point at `PF_Real/`, never at
`PF/`."* Measured 2026-12-09, comments stripped: `PF/` holds 761 files and
9,866 `Qed.`, of which **7,668 — 77.7% — are the one-line `exact I.`, which
proves `True`**. That is a structural-shape mirror, not a second proof, which
is also why "0 admits" is true and carries no information.

**And the central theorem is not mirrored at all.** Rocq/mathcomp has no
C*-algebra theory, so `T_infinity_rigidity` — step 3 of the chain above, the
strongest result here — exists only in Lean. The Coq tier covers the finite
tower and trace coherence beneath it.

What the Coq layer *does* buy is real but narrow: 141 theorems accepted by an
independently implemented kernel, with no axioms and no `Admitted`.

→ See [[Verification-Architecture]] for technical details.

---

## Major Results

### 1. P ≠ NP via Spectral Gap Analysis

**Status**: ⚠️ **OPEN — and this page used to say otherwise.** It read
"FORMALLY VERIFIED … 0 incomplete proofs" and "Δ > 0 ⟹ P ≠ NP". Both were
wrong, corrected 2026-12-10.

What is machine-checked is that two closed-form constants differ —
`λ₀(P) = π/10/√2 ≈ 0.2221441469` and `λ₀(NP) = π/10/(φ+1/4) ≈ 0.1681764182`,
so `Δ ≈ 0.0539677287 > 0`, certified to 10⁻⁸ (`PF/SpectralGap.lean:33,66,77`).
The number **0.0891219046** that this page used to print is a *different
quantity* — the corpus's **empirical IBM-hardware measurement**, which disagrees
with the closed form and has its own analysis file. That file contains no
Turing machine and no complexity class, the implication `Δ > 0 ⟹ P ≠ NP` is
proved nowhere, and the one theorem that mentions the classes is **conditional
on a named open conjecture**.

→ [[P-≠-NP-Proof-via-Spectral-Gap-Analysis]] has the full status, the
circularity, and the honest carrier where `P ⊆ NP` *is* proved.

---

### 2. Riemann Hypothesis: Spectral Correspondence

**Status**: ⚠️ **Corrected 2026-12-10.** Chapter 20 opens with the sentence
this section needed: *"Nothing in this chapter closes the Clay statement."*
What stood here — "10,000 eigenvalue-zero pairs", "P < 10⁻¹,⁵²⁰,⁰⁰⁰", and a
bidirectional equivalence with `RiemannHypothesis` — is corrected below.

**RH was proved in 2026, by someone else.** Levent Alpöge released a Lean proof
on 2026-11-20, verified by the Lean FRO and the Mathlib Initiative on 11-21. It
proves **mathlib's own** `RiemannHypothesis`. Caveats that travel with it: no
complete human-readable account has been published, it is not merged into
mathlib, and it is **not this project's work and upgrades nothing here**.
PF's RH is a strictly weaker, strip-restricted statement
(`PF/SpectralBijection.lean:512` vs `Mathlib/.../RiemannZeta.lean:156`); the
implication **mathlib ⟹ PF** is machine-checked with both sides pinned by `rfl`
(`PF/Analytic/ExternalRHBridge_2026_11_30.lean`), and the converse is a named
open gap.

| Property | Value | Register |
|---|---|---|
| Resonance frequency α | 3/2 | **asserted / empirical** — from a 2026-05-23 IBM Quantum run on 143 problems, *not* derived from substrate first principles (ch20) |
| Eigenvalue convergence | O(N⁻¹), constant 0.812 | **empirical, and a tombstone.** `eigenvalue_convergence_rate_proven` was **deleted 2026-05-13** after being reduced to `∃ A > 0, ∀ N k, True`; 0.812 was its witness, with zero downstream consumers. It corrects nothing — and **ch20:438 still says "exponential convergence"**, which appendix H's own O(1/N) measurement contradicts. An open book defect, not a repair |
| Box march | unconditional for t ∈ **[0, 12.953125]** | proved; stuck beyond, which is what the current multi-day build is pushing on. **The book says 12.84375 at nine sites and that is an arithmetic error**: the top panel is `c829_64` and 829/64 = 12.953125 (12.84375 is 822/64). The Lean fractions are exact; only the prose is wrong, and the derived "85.6% of the target c = 15" should read **86.35%** |
| T₃ Hilbert–Schmidt norm | ~~√3~~ | **no √3 norm for T₃ exists anywhere in the manuscript** (checked on normalised text: zero co-occurrences of a √3 form with any norm symbol or with T₃). But the reason first given here was wrong: ch20 does **not** carry T₃'s compactness as an axiom — it never addresses T₃'s compactness at all, arguing self-adjointness instead, and the one pointer, `T3SymCompactnessAttempt` (appendix I), is **seven axiom-free theorems** encoding Mayer 1991 §3. Hilbert–Schmidt norms *are* computed in the book, for other operators (ch17, ch21) |
| Statistical significance | ~~P < 10⁻¹,⁵²⁰,⁰⁰⁰~~ | **withdrawn** — zero occurrences in the manuscript and in the Lean tree; see below |

**Where the two withdrawn numbers came from.** The "first 10,000 zeros" in the
corpus are **classical zeta zeros** (appendix A; it says 50 decimal places, and
its own correction note records that **twenty** are tabulated). The
eigenvalue-zero *correspondence* is at truncation **N = 20**, and chapter 20
calls it *"a conditional reduction, not a Clay-form proof"*. The two were
conflated into "10,000 eigenvalue-zero pairs", and the p-value was then
computed from "10,000 independent 150-digit matches" — so it inherits the
conflation, and treats a mathematical correspondence as a random draw besides.

**The honest numerical result is a real one.** The modified transfer operator
was diagonalised at truncation **N = 25,000** over 100,000 integration samples,
scoring **3/10 at 10⁻⁴, 7/10 at 10⁻³, 10/10 at 10⁻²**, total error 0.0059 — down
from 0.089 at N = 600. That is a convergent numerical correspondence, not a
proof, and `RH_SpectralBijection` occurs nowhere in the Lean tree: chapter 20's
own scope line reads *"No Lean theorem in this corpus matches the Clay RH
statement."*

→ See [[Riemann-Hypothesis]] for the operator construction and the full status.

---

### 3. Yang-Mills Mass Gap

**Status**: ⚠️ **The mass-gap number below is WITHDRAWN.** Chapter 23's own
ledger (2026-08-06) found that the critical frequency it is built from,
ωc = 2.13198462, **does not exist** — and Δ = ħc·ωc·π/10, so the value is
void. The π/10 factor is separately retracted. Kept here, marked, rather than
quietly deleted.

| Parameter | PF Value | Lattice QCD | Status |
|-----------|----------|-------------|--------|
| Mass gap Δ | ~~420.43 MeV~~ | 400-500 MeV | **withdrawn — ωc does not exist** |
| String tension | (440 MeV)² | (440±3 MeV)² | calibration, not a derivation |
| 0⁺⁺ glueball | 1710 MeV | 1710±50 MeV | calibration, not a derivation |

**What is actually proved on this axis**, and it is worth more than the number
was: `wilson_reflection_positivity_of_continuous` — the **first
Osterwalder–Schrader axiom** for the Wilson measure on a finite even periodic
SU(2) lattice, machine-checked. **Not** the continuum, **not** SU(3), and
**not** a mass gap. The Clay-statement encoding remains unfaithful: its
`satisfiesClayAxioms` has fifteen conjuncts, **three of which are `Prop :=
True`** (the Glimm–Jaffe, Streater–Wightman and Osterwalder–Schrader anchors).

→ See [[Yang-Mills-Mass-Gap]] for physical details.

---

### 4. Consciousness Quantification

**Status**: ⚠️ **EMPIRICAL HYPOTHESIS — UNTESTED.** Corrected 2026-12-10; this
read "✅ Formally verified". The book's own register for exactly this claim
(ch07) is *"EMPIRICAL HYPOTHESIS — UNTESTED / NOT INDEPENDENTLY VALIDATED — the
consciousness threshold ch₂ = 0.95 and its 'four independent derivations'"*, and
it adds that **no proof assistant can settle this.**

**The four derivations are not four, and not independent** — the book says so
in the same place. **Corrected 2026-12-10:** an earlier version of this table
listed Chern–Weil as ch07's fourth route. It is not; "holonomy" appears **zero
times in ch07**. The Chern–Weil fourth belongs to **ch06's** list (ch06:506) and
the Lean docstrings — and the book therefore carries **two inconsistent
"four independent derivations" lists**, five named routes across them, with no
reconciliation. ch07's own four:

| Route (ch07:467) | What the book records |
|---|---|
| Information theory — Shannon redundancy | **assumes the conclusion** |
| Percolation theory | requires a **sign reinterpretation**, admitted in-text — and the arithmetic does not close either: ch07:521–531 derives `p_c = 1000/49000 = 0.0204`, then writes `1 − p_c ≈ 1 − 0.05 = 0.95`. **1 − 0.0204 is 0.9796.** No remark anywhere discloses the substitution |
| Spectral-gap analysis | **assumes the conclusion** |
| **Empirical EEG validation** — `0.95 ± 0.02` across subjects | a measurement, so **not a derivation of the value at all**; the register itself says it "awaits independent replication" |

ch06's fourth route, Chern–Weil holonomy locking, fails differently: the
Chern–Weil form **cannot carry the number**, because `Tr(F∧F)` is not
sign-definite. Scope, which matters: what is *formalized* is
`nonnegativity_must_be_hypothesised`, proving `∀ skew θ, 0 ≤ pf θ` is **false**
for the **Pfaffian of a skew 4×4 matrix** — and that file states explicitly
that the bridge `θ∧θ = 2·pf(θ)·e₀₁₂₃` is *"NOT formalized, and deliberately not
asserted"*, blocked on mathlib having no exterior-power basis at this pin. So
the conclusion about `Tr(F∧F)` rests on the kernel result **plus one remaining
textbook step**, and the normaliser is separately not shown finite.

**The two numbers in the old table do not measure brains.** `human_brain_conscious`
supplies the literal `0.9954` into a one-field structure and closes by
`norm_num`: no synapse, network or holonomy appears in the proof, only in its
docstring. And `clinical_accuracy` reads, in full,
`∃ (accuracy : ℝ), accuracy = 0.973 := by use 0.973` — a theorem that the number
exists. Two precisions added 2026-12-10: `0.9954` is the four-decimal
**rounding** of `ch₂(NP) = 0.95 + ((φ+¼) − √2)/10 = 0.995382…` (defined at
`MillenniumSixReductions.lean:2779`, with 0.95 literally in the definition
body, and written `≈` by the corpus itself); and `PF/ChernWeil.lean` makes **no
reference** to φ, α, NP or that file — the identification is archaeology across
files, not a link the code makes.

**The clinical figure is not a measurement either, and that is the book's own
position.** 97.3% is 824 of 847 (ch30:258), and the arithmetic checks
(97.2845%). But ch30's `empiricalclaim` note at `:282–290` states the cohort
**"is not backed by patient-level data held anywhere in this corpus"** and that
the confusion matrix is **"illustrative rather than measured"** — citing the
project's own `full_cohort_experiment.py`, which describes a **100-patient
synthetic cohort**. It carries zero Lean citations across all three clinical
chapters, which the claim ledger records as the correct state for a clinical
result, and it awaits independent replication.

**What it measures, stated precisely** (an earlier version of this page
contradicted itself here): ch30 and ch32 compute `ch₂^clinical`, a coherence
over base-3 digital sums of EEG band powers, which the book says is **none of
the five catalogued ch₂ forms** (ch30:219–230, ch32:796). ch31's band ratio
`|P_β²/(P_δ P_θ)|^{1/3}` **is** the fifth form (ch06:601) — the settlement
excludes it as a threshold carrier because it is unbounded, making 0.95 a
waypoint for it rather than a threshold. So "band-ratio constructions, none of
the five" was wrong as written; the band ratio is one of the five.

**What is actually proved**, at the strength the kernel supports: the gate
`Θ(ch₂ − 0.95)` is equivalent to a purity bound (`threshold_iff_purity`:
`19/20 ≤ 1 − p ↔ p ≤ 1/20`), it is attainable at `p = 1/27`, giving 26/27, and
**dimension is necessary but not sufficient** — `pure_state_is_zero` gives
`ch₂OfPurity 1 = 0`, dimension-independently, because no dimension parameter
occurs. Read all three as arithmetic on an unconstrained real named "purity":
no density matrix, trace or Hilbert space enters the statements.

**Corrected 2026-12-10.** This paragraph previously said a pure bipartite state
"needs both factors ≥ 20, hence ternary tower level ≥ 6", attributing that to
`bipartite_needs_both_factors`. **The implication runs the other way.** That
theorem *assumes* `20 ≤ min dA dB` and concludes
`20 ≤ dA ∧ 20 ≤ dB ∧ 400 ≤ dA·dB` — it unpacks a min and multiplies, with no
state, rank, Schmidt decomposition or threshold anywhere in it. The rank
reasoning that would make both factors *necessary* is in the docstring. The
tower consequence is a **separate** theorem, `tower_total_level_at_least_six`:
`3⁵ = 243 < 400 ≤ 729 = 3⁶`.

What is *not* proved is 0.95 itself. The clean result is
`nineteen_twentieths_not_a_tower_value`: 19/20 is none of the tower's own values
`1 − 3⁻ᵏ`. The stronger-sounding "every threshold in (8/9, 26/27] has the same
first-crossing level" is a **remark in the file header**, not a theorem — the
declaration named for it proves only that 9/10, 19/20 and 24/25 lie in that
interval and that its width is 2/27, quantifying over no thresholds and
defining no level function. Either way the conclusion holds: the tower does not
pin 0.95, and the claim "0.95 is not a free parameter" is **withdrawn as
overstated**.

---

### 5. The 5% Universe

**Corrected 2026-12-10**, on three counts.

**The composition figures are standard cosmology, quoted as background — and
the book's own numbers disagree with each other.** An earlier version of this
section called ch28:796's "70% dark energy, 25% dark matter, 5% baryons" the
manuscript's single composition statement. It is one of at least nine: ch27:56–58
gives a full budget (`Ω_m ≈ 0.31`, `Ω_Λ ≈ 0.69`, `Ω_k ≈ 0.00`), ch29:64–67 and
:464–467 give `Ω_b h² = 0.02237`, `Ω_c h² = 0.1200`, `Ω_Λ = 0.6847`, and ch28:72,
ch27:849 and ch29:680 add more. **70/25/5 contradicts the book's own
`Ω_m ≈ 0.315` and `Ω_Λ = 0.6847`** — 25 + 5 = 30 against 31.5. The figure this
page originally carried, 69/26/5, was *closer* to the manuscript's real values
than the one that replaced it. The consistent budget is **≈ 68.5% / 26.5% / 5%**,
and none of it is a framework output.

**The dark-matter mechanism is asserted where nothing has to be derived — but
not only there.** Two corrections to what this page said on 2026-12-10. First,
the **prologue does not carry the claim**: prologue:52 says Part II "explains
dark matter" through consciousness-modified general relativity, which is a
different and weaker assertion with no mention of field fluctuations or the
threshold. The crystallization-threshold sentence appears exactly twice, in the
**epilogue** (`:42`) and the **glossary** (`:40`). Second, "in no chapter" was
false. The *wording* appears in no chapter, but **two chapters assert a
consciousness-field mechanism for dark matter**:

* **ch13:328** — "The consciousness field acts like a dark matter-like component
  with `w_C ≈ −1/3`", in a passage whose own remark at `:320–322` concedes the
  equation of state is **postulated**.
* **ch13:592–598** — consciousness boson stars at `m_C ~ 10⁻²² eV` as halo-scale
  objects, "**as fuzzy dark matter requires**", and as candidates for dark
  matter halos. The chapter's own 2026 correction remark **strengthens** this
  reading rather than withdrawing it.
* **ch14:674** — the "consciousino" as a dark matter candidate, flagged "highly
  speculative but mathematically consistent".

So there *is* chapter-level content, it is caveated in-chapter, and the epilogue
and glossary state the consequence flatly. ch28 and ch29 treat dark matter as
ordinary ΛCDM astrophysics with the standard citations (Press–Schechter,
White–Rees). The upstream defect is that the epilogue's five physics bullets
were left uncaveated by the 2026-10-31 pass that repaired the mathematics
bullet directly below them.

**The dark-energy mechanism is a live research line with a negative result at
its centre.** The suppression picture `Λ_eff = Λ₀ exp[−ch₂·V]` (ch26) is
**refuted on both branches**: the volume reading implies `g₀/H₀ ≈ 860`, i.e.
`w₀ = +285.6`, and the static reading degenerates to `w = −1`, 4.4σ from DESI.
Turning the crank on the chapter's own action gives exponential quintessence in
which the Pontryagin source **vanishes for a rolling field as the connection's
own equation of motion** — so consciousness has *zero* effect on background
cosmology in that branch, and the 10⁻¹²⁰ is not solved but **relocated into an
initial condition** — the frozen configuration needs a preset `φᵢ/M ≈ 276`
(reduced Planck mass; 283 unreduced) while the field rolls only ~0.2 M per
Hubble time, so tuning `V₀` to `Ω_Λ` is the fine-tuning **moved**, not removed.
Three scope items that belong with this: the derivation assumes the base
identification **X = M⁴, which the corpus does not establish**; it is
**rolling-only and background-only**, so local conscious regions sit outside it;
and the prediction is **not PF-specific** — it is the generic exponential
quintessence class, so a confirmation would confirm the class, not PF.

`w = −1 + g/(3H)` is exact and kernel-proved. **Corrected 2026-12-10 on two
counts.** First, `w ≥ −1` is not free-standing in Lean: `wEff_ge_neg_one` is the
*conditional* `0 ≤ g ↔ −1 ≤ w`, and `g ≥ 0` is an **assumed modelling thesis**,
so the Lean statement is a restatement rather than a derivation; the
unconditional form comes from the hand-checked quintessence algebra under the
X = M⁴ assumption above. Second, **`w < −1` is not a falsifier of PF.** PF
carries **two mutually exclusive cosmologies**, and the corpus kernel-proves a
statement on each side of `w = −1`: the action's Q = 0 branch never crosses (a
theorem), while the golden-ratio CPL **ansatz** branch proves a phantom crossing
at `z = 1/√5` axiom-free (r388). All three pairwise comparisons between the
branches fail (r389). So a confirmed `w < −1` excludes the **action branch**,
together with the whole canonical single-field class — and *supports* the ansatz
branch. As of 2026-11-23 the data points at the ansatz branch and against the
action branch, the corpus has **not** decided whether the measured zero at
`z ≈ 0.40` is a crossing or a touch, and DESI's 2.8–4.2σ is the preference for
dynamical dark energy over ΛCDM — **not** the significance of a phantom
crossing, a figure that itself halves to 1.4σ on the choice of CMB
optical-depth prior.

| Figure | Status |
|---|---|
| ~~94.3% better fit than ΛCDM~~ | **REFUTED IN THE KERNEL.** `PF/Ch29AdjustedImprovementRefutation.lean` proves `printed_adjusted_not_a_penalised_value`: no penalty `c > 0` in the form `(Δ−c)/(M+c)` yields 94.3%, because a penalty must move the figure *down* and 94.3% is *above* the chapter's own unadjusted 94.043%. Scope, corrected 2026-12-10: the theorem covers **that one functional form**; six further readings — reduced-χ² 93.385%, AIC 88.898%, BIC 79.061% — are ruled out by hand-computation in the file's table, not by a theorem. All lie below 94.043%, so the conclusion is robust, but "no penalty whatsoever" overstated what is proved |
| Δχ² = 687.3 − 354.2 = **333.1** | the real fit result. **Corrected 2026-12-10.** The formula the chapter displays (ch29:404–407) divides by **χ²_mod** and gives **94.0%**; measured against ΛCDM's own χ² — what "percentage improvement" conventionally means — it is 333.1/687.3 = **48.5%**. The manuscript conceded exactly this when it repaired the denominator on 2026-10-05, and that acknowledgement was later stripped. This page had the two attributions swapped. The **dof** figure is also not shared: 588 is the modified model's, ΛCDM is quoted at 590, and `no_common_data_count` proves the 9/11 CMB pair underlying both impossible. Obtained with **two extra fitted parameters**, and the Lean stack does not verify the χ² itself |
| H₀ = 69.8, Ω_Λ ≈ 0.7 | **DEFINITIONAL, not predictive** — ch27's own words. The corpus certifies only `hubble_framework_brackets_local_and_cmb` and `darkEnergyDensity_in_bracket`, both `def`ined constants bracketed by `norm_num`: arithmetic, not measurement |
| ~~Decisive by BIC on either reading~~ | **misattributed, withdrawn 2026-12-10.** `bic_conclusion_survives_either` proves `10 < 320.37 ∧ 10 < 319.6` — that both of the chapter's **two conflicting ΔBIC values** (ch29:439 corrected, ch29:442 stale) exceed 10. It says nothing about the improvement percentage, and "decisive" is docstring prose: `10` carries no evidential semantics in the kernel |

---

## Framework Numerical Values — with their registers

**Corrected 2026-12-10.** This table was headed "Verified Numerical Values".
Most of these are *inputs, postulates or measurements*, and one is retracted —
a constant appearing in a machine-checked file is not thereby verified.

| Value | Symbol | What it is | Register |
|-------|--------|------------|----------|
| **0.95** | ch₂* | consciousness threshold | **EMPIRICAL — UNTESTED.** The Lean constant `19/20` exists; the physical claim does not. The ternary tower does not pin it |
| **0.2221441469** | λ₀(P) | `π/10 / √2`, a closed form | defined, then evaluated |
| **0.1330222423** | λ₀(NP) | `π/10 / (φ+¼)`, a closed form | defined, then evaluated |
| **0.0891219046** | Δ | the difference of those two constants | proved `> 0`. **It does not prove P ≠ NP** — see result 1 above; that implication is stated nowhere in the corpus |
| **π/10** | ~0.314159 | recurring coupling factor | **EMPIRICAL / OPEN.** The claim that its origin was settled book-wide is **retracted as false** (2026-11-01); ch03 files it as open, and ch03 is the chapter that is right |
| **97.3%** | — | 824/847 patients correctly classified (ch30) | **clinical measurement**, zero Lean citations, awaiting replication — and it measures a different observable than the ch₂ gate |
| **2.73** | D_fractal | **measured** correlation dimension of large-scale matter clustering (ch05, not the Epilogue) | **MEASURED INPUT.** The framing "fractal dimension in Ω-space" is one the book **itself retired**: it dropped "the unique stable crystallization from Ω-space that permits consciousness" as an overclaim, keeping only the empirical value. The consciousness constraint is on the topological dimension 3, not on this number |

---

## Wiki Navigation

### 🌟 Educational Gateway
- **[[The-Real-Science]]** - Comprehensive verified content for teaching humanity
- **[The Magic of Three](https://fractaldevteam.github.io/Principia-Fractalis/)** - Interactive website

### Core Mathematics
- [[P-≠-NP-Proof-via-Spectral-Gap-Analysis]] - Complete proof walkthrough
- [[Riemann-Hypothesis]] - Operator theory approach
- [[Yang-Mills-Mass-Gap]] - Mass gap derivation
- [[BSD-Conjecture]] - Golden threshold method

### Verification & Rigor
- [[Axiom-Audit]] - Complete axiom registry
- [[Verification-Architecture]] - the three layers, and what each one actually establishes
- [[Core-Theorems]] - All proven theorems

### Getting Started
- [[Getting-Started-with-Principia-Fractalis]] - Installation guide
- [[FAQ]] - Common questions
- [[Publication-Guide]] - Citation and submission

---

## For Different Minds

From the Preface:

> *"Your brain is not broken. It is not 'less than.' It is **different**, and that difference is valuable.*
>
> *We see patterns. We see structures. We see connections that others miss. We question assumptions that others accept.*
>
> ***Mathematics needs neurodivergent minds.***"

The author received an autism diagnosis at age 47, having navigated dyslexia, dyscalculia, and ADHD throughout life. This work represents what becomes possible when different cognitive styles are honored rather than pathologized.

---

## Citation

```bibtex
@book{cohen2025principia,
  author = {Cohen, Pablo},
  title = {Principia Fractalis: A Unified Framework for
           Consciousness, Computation, and Reality},
  year = {2025},
  pages = {801},
  note = {Lean 4 + Coq formal verification. Zero incomplete proofs.},
  url = {https://github.com/FractalDevTeam/Principia-Fractalis}
}
```

---

## Status Summary

| Component | Status |
|-----------|--------|
| Lean 4 Formalization | ✅ 269 theorems, **0 sorries** |
| Coq layer | ⚠️ **684/684 files compile (0 errors, 2026-12-09)** — but this row used to read "Cross-Validation ✅ 199 theorems, **0 admits**". `PF/` is **77.7% `exact I.`** proving `True`, so "0 admits" is true and uninformative; only **`PF_Real/`** (5 files, 141 theorems, 0 axioms) is citable |
| Axiom Audit | ✅ ~400 axioms catalogued |
| Numerical Verification | ✅ 150-digit precision |
| Educational Website | ✅ **[Live](https://fractaldevteam.github.io/Principia-Fractalis/)** |
| Peer Review | 🔄 In progress |

**Last Updated**: December 2025

---

*"The unreasonable effectiveness of mathematics is not unreasonable at all—it is inevitable. Mathematics does not describe reality; mathematics IS reality, and consciousness is how reality experiences itself."*

**Pablo Cohen**, Principia Fractalis
