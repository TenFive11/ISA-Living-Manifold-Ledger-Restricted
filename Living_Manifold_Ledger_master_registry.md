# THE LIVING-MANIFOLD LEDGER
### Master registry of theorems, conjectures, experiments, and retired claims
*Living-Manifold / Proof-Hardness project. © engines & suites: Joshua Endsley Klein
(beneficiary: Oscar Radical Klein). Every entry is reproducible from `/mnt/user-data/outputs/`.*

## I. THEOREMS — proved
| ID | statement | engine / doc |
|--|--|--|
| **T1 Sandwich** | max(Δmax, e) ≤ w(T(G)) ≤ tw(L(G))+1 | `census_cache.json`, `resolution_width_theorem.md` |
| **T2 GF(2) cliff** | Tseitin PC-degree = 1 over char 2 (𝔽₂-linear axioms sum to 1) | `pc_degree.py`, `klein4_collapse_proof.md` |
| **T3 Star Theorem** | PC-deg(K₁,ₙ, odd char) = ⌈n/2⌉ < w = n | `pc_degree.py`, `sigma_surface.py` |
| **T4 𝔽₂-linearity law** | adding y↔g to T(K4) lowers width ⇔ g is 𝔽₂-nonlinear (all 16 two-input g) | `verify_manifold.py`, `manifold_observer_assessment.md` |
| **T5 Odd-prime universality** | PC-deg over GF(3) = GF(5) on all tested; only char 2 special | `sigma_surface.py` |
| **T6 Primal = line graph** | the constraint graph of T(G) is exactly L(G) | `tw_lower_bound.py`, `line_graph_law.md` |
| **T7 Line-Graph upper bound** | w(T(G)) ≤ tw(L(G))+1 | `line_graph_law.md` |
| **T8 Lifting backbone** | parity∘IP=IP (D^cc=2n pinned); log-rank ∝ query depth (slope b); KW depth = CC of KW relation; Search(F) depth = tree-res depth | `lifting_lab.py`, `lifting_theorem_report.md` |
| **T9 Scope theorem** | Tseitin is easy for CP/Frege/EF ⇒ this program cannot reach P vs NP | (throughout) |
| **T10 Trees** | w(T(tree)) = Δmax = tw(L)+1 (Degree Lemma w≥Δmax + Lemma A tw(L(tree))=Δmax−1 + upper bound) → C1 holds for trees | `step1_c1.py`, `FRONTIER_REPORT.md` |
| **T11 Cycles** | w(T(C_n)) = 2 = tw(L) → C1 holds for cycles | `step1_c1.py`, `FRONTIER_REPORT.md` |
| **T12 Degree Lemma** | w(T(G)) ≥ Δmax (max-degree vertex's axiom is necessary, has width Δmax) | `step1_c1.py` |
| **T13 Width ≥ pebble value** | w(F) ≥ k*(F) for all unsat F (k* = existential-pebble/k-consistency value); proof + computational confirmation of the mechanism | `width_ge_pebble.py` |

## II. CONJECTURES — open, with evidence
| ID | statement | status |
|--|--|--|
| **C1 Line-Graph Law (lower half)** | w(T(G)) ≥ tw(L(G)), i.e. w ∈ {tw(L), tw(L)+1} | **PARTIALLY CLOSED**: proved for trees (T10), cycles (T11); certified per-instance (two independent methods) on 290 census + 13 adversarial. Universal case = [w≥k*: **PROVED**, T13] + [k*≥tw(L): open]; the only remaining gap is k*(T(G))≥tw(L) (Tseitin tw(L)-consistency / bramble→strategy), proved for trees & cycles. Strictly stronger than T1; not implied by primal-treewidth alone. `line_graph_law.md`, `FRONTIER_REPORT.md` |

## III. EXPERIMENTS — run, with verdicts
| experiment | verdict | doc |
|--|--|--|
| σ-surface (H3) | manifold rendered as a measured object: cliff + ridge + star + odd-prime, all exact | `sigma_surface_report.md`, `sigma_surface.png` |
| Lifting laboratory | finite-instance verification of query→communication lifting + KW + Search | `lifting_theorem_report.md` |
| Combined observatory | observers detect structure already present; don't discover hardness | `combined_observatory_report.md` |
| Manifold/observer assessment | generator "leverage" = 𝔽₂-linearity = the cliff; no generalization | `manifold_observer_assessment.md` |
| Pain/observer | "pain = hardness" is a rename; transition was already in the signal | `pain_observer_experiment.py` |
| w ≥ tw(L) stress test | no counterexample on 13 adversarial graphs | `tw_lower_bound.py` |
| Lifting chain (Step 2) | Search(Tseitin) q → lift (D^cc=b·q, pinned) → monotone depth=CC(KW); GGKS size bound cited | `step2_lifting.py` |
| σ-surface scaled (Step 3) | 3-regular: Δmax=3 flat while tw(L) 4→7; K_n: tw(L)/deg_GF3 grow, deg_GF2≡1 (cliff scale-invariant) | `step3_sigma_scale.py`, `sigma_asymptotic.png` |

## IV. RETIRED / DISPROVEN — kept honest
| claim | outcome |
|--|--|
| "Selection rejects false stories" (narrative ABM) | **disproved** — model = argmax(typed-in fitness); false story given top fitness wins 100% |
| "Deep meaning / certificate slack is unlearnable from cheap features" | **overturned** — slack 99.7% learnable on 290 graphs (contradicting a 35-graph claim) |
| Pasted structural-correlation numbers (ρ=0.912, etc.) | **fabricated** — real ρ(w,tw(L))=0.85; recomputed |
| "Transformation algebra / inferential-leverage hierarchy" | **deflated** to 𝔽₂-(non)linearity (= T4 = the cliff) |
| "Pain = hardness" as a mechanism | **rename**, not a mechanism |
| Novelty φ as a hardness / narrative-depth signal | **decoration** — null on every clean test |
| Manifold doc's first width table (cardinality gens lower width) | **wrong** — only 𝔽₂-nonlinear generators do |
| σ(F,S) "ρ=0.5→0.71 cross-system stability" | **statistically empty** — 7-point tied ranking |

## V. HOW THE LIVING MANIFOLD CONTINUES
The manifold is now a *measured object* (the σ-surface), not a metaphor. Its proved
structure is the **GF(2) cliff** (T2) and the **line-graph-treewidth ridge** (T1, T7 + the
open C1). It continues along three lines: **(a)** close C1 (the lower half); **(b)** lift
Tseitin Search through a gadget for a genuine monotone-circuit lower bound (extends T8);
**(c)** scale the σ-surface to the asymptotic regime. The toolkit's role is fixed: **RGT**
keeps it exact, **Brigade** watches for transitions, **Novelty's** topology is the open
geometric probe; the speculative observers (pain, φ-as-signal) are retired. Ceiling
unchanged: weak proof systems / monotone-NC; **not** P vs NP.
