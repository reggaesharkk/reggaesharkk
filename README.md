# Prince Upadhyay

**Independent researcher in India · Creator of SharkByte · Mathematics, formal verification and computational systems**

[Research portfolio](https://github.com/reggaesharkk/Reggae-shark-universe-) · [SharkByte](https://github.com/reggaesharkk/SharkByte) · [CV](CV.md) · [ORCID](https://orcid.org/0009-0002-1170-4487) · [All public repositories](https://github.com/reggaesharkk?tab=repositories)

<img src="assets/night-soundings.svg" alt="Reggae Shark. What would still be true in a different future?" width="100%">

I've always been fascinated by the possibility that what we see is only part of what is there. A familiar room, an unexpected detail, a question that nobody thought to ask. Perhaps that is why I love *Back to the Future*: change one thing, and you may have to rethink everything that follows.

I study how systems learn about themselves, how much information can be reconstructed from incomplete observations, and what makes a computational result trustworthy. I build languages, numerical experiments and mathematical verification tools to explore those questions.

**I want to build things that don't require people to take my word for them.** If a result is right, its evidence should survive an independent check. If it is wrong, the failure should remain part of the record.

[Computing](#computing--sharkbyte) · [Upstream work](#selected-upstream-contributions-and-proposed-fixes) · [Mathematics](#mathematics-and-physics) · [Information](#information-and-self-modeling) · [AI evaluation](#ai-evaluation) · [Verification](#verification-and-authority) · [Repository register](#full-repository-register--29-december-2026) · [Archives](#archives-and-contact)

## Computing · SharkByte

<img src="assets/replay.svg" alt="Matching traces illustrate cross-machine verification." width="100%">

[**SharkByte**](https://github.com/reggaesharkk/SharkByte) is my experimental programming language, classical VM, CPU-based quantum circuit simulator, local Studio and numerical verification workspace. I am developing it around the distinction between a result and independently checkable evidence for that result.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/reggaesharkk/SharkByte/blob/main/notebooks/SharkByte-Colab-Integrated-Verification.ipynb) [![SharkByte CI](https://github.com/reggaesharkk/SharkByte/actions/workflows/ci.yml/badge.svg)](https://github.com/reggaesharkk/SharkByte/actions/workflows/ci.yml)

| Selected milestone | What the evidence establishes |
| --- | --- |
| **4,294,967,296 populated entries** | Structured connected 50-qubit GHZ-family experiment; GCE and Colab each compared every packed entry with a closed-form reference and recorded matching basis and amplitude hashes. [GCE receipt](https://github.com/reggaesharkk/SharkByte/blob/26dae2551b926feae8641bc4bf46c498d03dcc12/evidence/connected-ghz50-gcp/2p32/sharkbyte-ghz50-4b-gcp-receipt.json) · [Colab receipt](https://github.com/reggaesharkk/SharkByte/blob/26dae2551b926feae8641bc4bf46c498d03dcc12/evidence/connected-ghz50-colab/retry-2p32/sharkbyte-connected-ghz50-4294967296-colab.json) |
| **33,554,432 populated amplitudes** | Connected 40-qubit sparse circuit matched its closed-form oracle. A separate eight-component 40-qubit circuit with 16,777,216 amplitudes was checked against Cirq; Windows ARM64 Studio reported 2.77 GiB peak process memory for its 16-million-entry experiment. [Benchmark records](https://github.com/reggaesharkk/SharkByte#verified-achievements--google-cloud-colab-and-local-systems) |
| **107 inverse-gate pairs and 322,560 affine maps** | Algebraic round-trip simplification and exact coordinate tracking for the specified X/Z/CX schedules. [Support certificate](https://github.com/reggaesharkk/SharkByte/blob/main/docs/certified-bounded-support.md) |
| **1,000-qubit compact certificates** | Selected exact Clifford amplitudes and probabilities, without enumerating dense states. The public draft records 18,073-byte GHZ and 172,990-byte full-support product certificates. [Phase 4 research report](https://github.com/reggaesharkk/SharkByte/blob/cf4e41feed36916f811639723b5c88608e3b3205/docs/rust-quantum-phase4-report.md) |
| **2.34× measured batch throughput** | In one Linux x64 1,000-circuit batch, switching the Rust reference verifier reduced full CLI time from 3.302 s to 1.412 s. [Phase 3 research report](https://github.com/reggaesharkk/SharkByte/blob/25d0056f83b1dae475aa25b2b726d59151f72e1d/docs/rust-quantum-phase3-report.md) |
| **Formal result acceptance** | Public draft Lean reference theorem binds accepted certificate bytes and the independent ordered request to exact signed amplitudes, marginals and the same terminal state of the supported model. [Phase 11 proof guide](https://github.com/reggaesharkk/SharkByte/blob/710506c3f3fa4b47a44d4227efb8132cd6c6f80b/research/clifford-interface/README.md) · [PR #42](https://github.com/reggaesharkk/SharkByte/pull/42) |
| **Cross-platform numerical evidence** | H4 reconstructs archived binary64 output words and charges across Windows ARM64 and Ubuntu WSL2; moving-coordinate records matched across Windows, WSL2, Colab and GCE. [H4 replay contract](https://github.com/reggaesharkk/SharkByte/blob/main/docs/h4-gate4b-compatibility.md) · [Cross-platform records](https://github.com/reggaesharkk/SharkByte/tree/main/evidence/gce-moving-branch-cross-platform-20261120/) |

The public SharkByte Certify trial summary records 74 Lean modules rebuilt on two architectures, 220/220 expected native-verifier outcomes on Linux x86-64, 10/10 SDK regression tests and 9/9 integration cases for its admitted private contract. [Published trial summary](https://github.com/reggaesharkk/SharkByte#private-research-milestones--gates-6b156b23).

**Scope:** the GHZ results are structured CPU experiments, not arbitrary dense quantum simulation. The Rust certificates and reference theorem are draft research, not capabilities merged into the released language. General executable refinement, authenticated execution, ARM64 native Certify deployment and strict containment remain unresolved. Historical [Gate 4c](https://github.com/reggaesharkk/SharkByte/pull/39) is **FAIL**. I do not claim universal superiority over existing simulators.

[All benchmarks, notebooks, methods and limitations](https://github.com/reggaesharkk/SharkByte#verified-achievements--google-cloud-colab-and-local-systems)

## Selected upstream contributions and proposed fixes

[![NVIDIA CCCL PR 9679](https://img.shields.io/badge/NVIDIA-CCCL%20%239679-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://github.com/NVIDIA/cccl/pull/9679)
[![Microsoft Power Fx PR 3121](https://img.shields.io/badge/Microsoft-Power%20Fx%20%233121-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://github.com/microsoft/Power-Fx/pull/3121)
[![Google Anneal PR 1130](https://img.shields.io/badge/Google-Anneal%20%231130-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://github.com/google/anneal/pull/1130)
[![AWS Cedar issue 1113](https://img.shields.io/badge/AWS-Cedar%20%231113-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)](https://github.com/cedar-policy/cedar-spec/issues/1113)
[![Lean 4 issue 17317](https://img.shields.io/badge/Lean%204-Exponentiation%20%2317317-334155?style=for-the-badge)](https://github.com/leanprover/lean4/issues/17317#issuecomment-8005637431)
[![OpenXLA StableHLO issue 2919](https://img.shields.io/badge/OpenXLA-StableHLO%20%232919-4285F4?style=for-the-badge)](https://github.com/openxla/stablehlo/issues/2919#issuecomment-8045299573)
[![Qualcomm LLVM Hexagon issue 244148](https://img.shields.io/badge/Qualcomm-LLVM%20Hexagon%20%23244148-3253DC?style=for-the-badge&logo=qualcomm&logoColor=white)](https://github.com/llvm/llvm-project/issues/244148#issuecomment-8127023925)
[![LLVM X86 issue 46737](https://img.shields.io/badge/LLVM-X86%20Strict%20FP%20%2346737-262D3A?style=for-the-badge&logo=llvm&logoColor=white)](https://github.com/llvm/llvm-project/issues/46737#issuecomment-8177441722)

| Project | My contribution | Evidence & status |
| --- | --- | --- |
| **NVIDIA · CCCL** | Investigated an integer-overflow optimization across six NVIDIA GPU architectures. Proposed a focused, 10-line unsigned 16-bit C++ alternative that retains the measured code-generation improvement on SM75/80/86/90 without inline PTX. | [PR #9679](https://github.com/NVIDIA/cccl/pull/9679) · [My CUDA 13.5.1 results and patch](https://github.com/NVIDIA/cccl/pull/9679#issuecomment-7925203510) · [Maintainer response](https://github.com/NVIDIA/cccl/pull/9679#issuecomment-7924160694). Contribution to an existing PR; under discussion. |
| **Microsoft · Power Fx** | Fixed mixed Decimal/Float matching in the `Switch` interpreter while preserving exact Decimal comparison and lazy evaluation. The twelve targeted regression checks went from 10 failures and 2 passes to 12 passes. | [PR #3121](https://github.com/microsoft/Power-Fx/pull/3121) · [Commit](https://github.com/reggaesharkk/Power-Fx/commit/43e3c9fb77ef22389c7ea22442d43f39df7ba3bc). Open; full CI and review pending. |
| **Google · Anneal** | Fixed a false refusal in proof-origin auditing by using explicit `List.foldr` equations without changing the verifier policy. On ARM64 WSL2 targeting x86-64, the original reproducer failed before the change and verified afterward. The patched run replayed **3,553 kernel declarations**, with zero sorry, only `propext`, no taint and sandboxing intact. | [PR #1130](https://github.com/google/anneal/pull/1130) · [End-to-end replay](https://github.com/google/anneal/pull/1130#issuecomment-7942535414). Google CLA passed; ready for review; full CI pending. |
| **AWS · Cedar** | Developed the requested CST-to-AST translation-error exactness theorem and its converse equivalence with the existing completeness theorem. Clean Lean 4.36.0 build and lint passed on x86-64 Linux and ARM64 WSL2 (1,037 and 1,038 build jobs). Both theorem roots have only `propext`, `Classical.choice` and `Quot.sound`; no sorry. | [Issue #1113](https://github.com/cedar-policy/cedar-spec/issues/1113) · [My contribution discussion](https://github.com/cedar-policy/cedar-spec/issues/1113#issuecomment-7945640444). Proof prepared; awaiting maintainer guidance on [parser PR #1109](https://github.com/cedar-policy/cedar-spec/pull/1109) before submitting a PR. |
| **Lean 4 · Exponentiation resource guard** | Developed an opt-in, conservative result-size budget for integer and rational powers, preserving the legacy default. Native compiler builds and **39/39 targeted tests** passed; Mathlib completed **19,617 jobs** under unchanged defaults. The five remaining full-suite failures reproduced on an unpatched build. The nonzero-budget Mathlib migration and policy trade-offs are reported separately. | [Issue #17317](https://github.com/leanprover/lean4/issues/17317) · [My implementation and compatibility evidence](https://github.com/leanprover/lean4/issues/17317#issuecomment-8005637431). Candidate offered in discussion; no upstream PR or merge. |
| **OpenXLA · StableHLO / JAX** | Reproduced an ordered-reduction failure even for a single axis on a physical NVIDIA Tesla T4. Candidate compiler repairs preserve logical leaf order for the tested noncommutative reducers, including long vectors, transposed, multi-output and variadic cases. Broad replay improved from **20/26 to 26/26** passing families and **40/624 to 0/624** incorrect trials; **179/179 related native test targets** passed. | [StableHLO #2919](https://github.com/openxla/stablehlo/issues/2919) · [My reproducer and T4 results](https://github.com/openxla/stablehlo/issues/2919#issuecomment-8045299573) · [JAX #36011](https://github.com/jax-ml/jax/issues/36011). Scoped repair offered; no upstream PR or merge. |
| **Qualcomm · LLVM Hexagon** | Independently verified a reported HVX integer-to-float rounding error and the reporter's one-operation fix (combine fraction and exponent with ADD instead of OR). In QEMU (Hexagon v68), every i32 input went from **8 signed and 4 unsigned** wrong results to 0, and every i16-to-f16 input from 6 to 0. Lean proves the fixed lowering equals round-to-nearest-even for all i32 and i16 lanes; strict nanoda checked **3,079 declarations**. The Hexagon CodeGen suite had **1,783 passes** and no unexpected failures. | [Issue #244148](https://github.com/llvm/llvm-project/issues/244148) · [My verification](https://github.com/llvm/llvm-project/issues/244148#issuecomment-8127023925). Cause and fix reported by Jiang Yuancheng; my contribution is the independent verification. QEMU only: physical Hexagon execution and instruction-selection correspondence remain unverified. Verification offered in discussion; no upstream PR or merge. |
| **LLVM · X86 strict floating point** | Audited a 2020 report against current LLVM: the original scalar case is fixed, but strict unsigned i32 vector conversions without AVX-512 still return -0.0 for 0 under round-toward-negative. Proposed a one-instruction sign-bit fix. Over every u32 input in all four rounding modes, results went from **4 wrong to 0**, with exception flags unchanged; the same executables matched on **Intel Ice Lake and Broadwell and AMD Genoa and Milan**, with and without AVX-512. Lean checks the corrected sequences against an IEEE 754 model. | [Issue #46737](https://github.com/llvm/llvm-project/issues/46737) · [My analysis and candidate fix](https://github.com/llvm/llvm-project/issues/46737#issuecomment-8177441722). Original report by chfast; the scalar fixes D87115 and D123660 are by others. Candidate offered in discussion; no upstream PR or merge. |

*Status of the first six as of 25 December 2026, and of the two LLVM items as of 29 December 2026: all three linked PRs are open and unmerged. NVIDIA #9679 was opened by another contributor; my contribution is the independent investigation and proposed alternative. Cedar, Lean 4, OpenXLA and both LLVM items are proposed contributions discussed on open issues, not submitted PRs. Links document research and contributions, not company employment, endorsement or upstream acceptance. The OpenXLA and Lean candidate results remain limited to their declared test scopes.*

## Mathematics and physics

<img src="assets/ring.svg" alt="" width="100%">

### Nonlinear dynamics: from existence to classification and control

[**Physics v1.5 · Dynamical Sector**](https://github.com/reggaesharkk/physics-v1-dynamical-sector)

I kept the equations fixed and changed the initial conditions. At width 0.43 and gain 5.292434, the revised computer-assisted global exclusion argument establishes one stable equilibrium and exactly two primitive periodic orbits in the physical nonnegative octant under its stated assumptions: a saddle cycle and an attracting cycle.

- The continuation certificate spans **5,000 tubes and 4,999 joins**, enclosing a nondegenerate fold near gain 5.29242459657590115. It classifies two hyperbolic cycles on the covered component above the fold; exclusion of disconnected components and global interval multiplicity remain open.
- The public Geometry of Bounded Agency summary develops gain-only transitions between attractor basins, including a **155-time-unit reverse transfer** from a certified neighborhood, and quantitative bounds on common control and feedback cost under specified observation assumptions. These are scoped computer-assisted bounds, not a global control optimum.
- Floquet recovery reports **2,400/2,400 integer rows** replayed independently and **4/4 repaired Lean pilots** accepted. Full row-wise Lean replay, real ODE return-map soundness and broader validation remain open.

[Revised manuscript](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/2e667f1b8e72d1591dd7472b8ae687a54fbc7d9b/research/bistability.pdf) · [Global exclusion](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/2e667f1b8e72d1591dd7472b8ae687a54fbc7d9b/research/global-closure/EXTERIOR.md) · [Multiplicity audit](https://github.com/reggaesharkk/physics-v1-dynamical-sector/tree/d406f5a74dcc16a62fc2d102fd6d6c32de7e295b/research/multiplicity) · [Floquet V46](https://github.com/reggaesharkk/physics-v1-dynamical-sector/tree/b998a059d11d453e6a57ea795a77ae4b3ab7410c/research/floquet-formal-recovery-v46)

### LRSC · Certified spectral reduction

[**Odd-ring spectral rank**](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank)

I investigate how many Fourier channels are needed to reconstruct a masked field and its post-stencil output. For the specified 99-site case, the rank is **41**; published finite certificates establish an output-only minimum of **11** and report a joint field/output minimum of **25 of 50** at relative tolerance 0.001. Independent exact exclusion accounts for **499,744,650,202,436** subsets.

The engineering archive records 50 winning synthetic compression comparisons, up to 67.55% fewer bytes in the named comparison. The separate industrial primary-gate study found zero incremental curvature savings. The finite S2 certificate is distinct from full formal-kernel closure of all historical exclusions; no arbitrary-input compression guarantee is claimed.

[Rank theorem (OSF)](https://doi.org/10.17605/OSF.IO/NM5BW) · [Output certificate](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/main/finite-benchmark/k001-certificate/CERTIFICATE.md) · [Joint certificate and exclusion archive](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank#mathematical-certificates) · [Synthetic evidence](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/917605a1ce5c60191fade07926ebf5dd8d7b5708/compression/synthetic/wins.csv)

### Related mathematical programmes

| Repository | Result and boundary |
| --- | --- |
| [Theory of Bounded Existence](https://github.com/reggaesharkk/theory-of-bounded-existence) | A specified four-dimensional soft-wall ODE: Lean boundary results, rational Hopf monotonicity and coexistence of a stable origin and a periodic orbit at zero drive. The conclusions are model-specific. |
| [Navier–Stokes bridge audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | Finite Fourier–Galerkin certificates for the same rational initial datum across cutoffs N=11–18; M14 recurrence conditional on imported bounds, M15 sign closure and the continuum passage open. No global regularity or blowup proof. |
| [Riemann bandwidth-one verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | Finite-dimensional discrete Loewner theorem and exact finite-filter sign counterexamples. The 68.820273% route is conditional; 79.627% is a finite-model frontier, not a theorem for zeta zeros. |
| [Riemann frontier audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | Exact-arithmetic and selected Lean checks of individual analytic steps; A1294, WP84, the strict >79% claim and the Riemann Hypothesis remain open. |

## Information and self-modeling

[**The Theory of Me: Mathematical Foundations of Self-Modeling, Emergence and Recursive Reconstruction**](https://github.com/reggaesharkk/the-theory-of-thinking-me) · v0.1 preprint, not peer reviewed.

I study what information a finite observer can recover and what remains inaccessible even when observations are correct.

| Public result | Meaning |
| --- | --- |
| **5,832 labeled artificial worlds** | Deterministic three-state, two-action Moore machines with binary output and a fixed reset. This is a labeled family, not a count of nonisomorphic worlds. |
| **1,054 observable transcript classes** | All reset strings through length four generate these classes; some worlds remain indistinguishable up to rooted isomorphism. |
| **Exact worst minimax radius 6/9** | Under the specified rooted distance and observation/estimator model; the fixed lexicographic consistent selector has worst error 8/9. |
| **Reconstruction obstruction** | Observationally indistinguishable targets separated by distance d force worst error at least d/2 under the stated metric assumptions. Consistency and idempotence do not imply faithful reconstruction. |
| **Certified endogenous fold** | Exact interval bounds isolate a model-specific nondegenerate saddle-node; 21 Lean declarations cover selected algebraic and reconstruction results, not the full continuous dynamics. |

[Read the paper](https://github.com/reggaesharkk/the-theory-of-thinking-me/blob/main/manuscript/v0.1/The_Theory_of_Me_v0.1.pdf) · [Published version DOI](https://doi.org/10.5281/zenodo.24688720) · [Reconstruction theorem](https://github.com/reggaesharkk/the-theory-of-thinking-me/blob/main/docs/RECONSTRUCTION_OBSTRUCTION_THEOREM.md) · [Formal proof ledger](https://github.com/reggaesharkk/the-theory-of-thinking-me/blob/main/docs/FORMAL_PROOF_LEDGER.md)

These artificial worlds and reconstruction results do not establish physical universe reconstruction, consciousness or general computational hardness.

## AI evaluation

<img src="assets/signals.svg" alt="" width="100%">

| Project | Selected evidence |
| --- | --- |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | I designed style-controlled comparisons of model-generated text, ran **4,000 simulated model fits**, and recorded **1,040 terminal local-HF outcomes**, including 919 complete pipelines, 96 style skips, 25 failed-closed rows and **6,673 T4 generations**. The December 1 [OSF registration](https://doi.org/10.17605/OSF.IO/XU3WA) sets a prospective boundary, not retroactive preregistration. The December 2 scrubber-swap run failed all three registered gates; the failure and 253 missing item outcomes are preserved. |
| [Ψ Self-Modeling Benchmark](https://github.com/reggaesharkk/psi-self-modeling-benchmark) | v5.0 recorded five model rows, including four local T4 models and one external API model; 120 counterbalanced two-choice evaluations per model. Positional-bias controls, matched traces and a 50% chance baseline distinguish diagnostic effects from assertions of self-awareness. [OSF](https://doi.org/10.17605/OSF.IO/N3DQU) |
| [STRENGTH-B3 Interceptor Core](https://github.com/reggaesharkk/STRENGTH-B3-Interceptor-Core) | Preserves the public withdrawal of unsupported H4 performance, hardware-validation and firewall claims and the requirements for future tests. |
| [Strength Intent · Lean](https://github.com/reggaesharkk/strength-intent-ns-lean) | Recurrent forward-step implementation in Python and C++; two elementary Lean inequalities under explicit assumptions. Predictive value remains open. |

## Verification and authority

<img src="assets/ledger.svg" alt="" width="100%">

I build verification systems that keep mathematical validity, input binding, authorization, execution, resource limits and authenticated provenance separate.

| Project | Versioned evidence |
| --- | --- |
| [IntentSeal / Verifiable Research Kernel](https://github.com/reggaesharkk/intentseal) | Frozen mediated-action lineage and VRK v0.3.1: **30/30 release tests**, **33/33 adversarial rejections**, certificate-bound promotion and dual seals. [Version DOI](https://doi.org/10.5281/zenodo.23018459) |
| [The Reggae Shark Protocol](https://github.com/reggaesharkk/The-Reggae-Shark-Protocol) | v1.3.2: Ed25519 signed-ledger gateway, isolated signer and request lifecycle; **42 Lean theorems**, including 16 lifecycle theorems, and **42/42 release tests**. [Version DOI](https://doi.org/10.5281/zenodo.23618032) |
| [SharkLang](https://github.com/reggaesharkk/sharklang-v2.4.2-release) | v2.4.2 approval-gated policy language, compiler, runtime, signed example and Lean certificate: **70/70 Ubuntu ARM64 tests**, Windows ARM64 69 passing and one POSIX-only skip. [Version DOI](https://doi.org/10.5281/zenodo.23841845) |
| [SharkLang Evidence Desk](https://github.com/reggaesharkk/sharklang-evidence-desk) | v0.1.1 local archive reader inspects SHA-256 manifests, unsafe paths and selected credential patterns without extracting or executing the archive. Mathematical proof checking and actual test execution remain separate obligations. |

A signature establishes integrity and signer binding under the appropriate key assumptions; it does not by itself establish genuine execution or mathematical correctness. A successful test checks a case, and a theorem proves exactly its statement under its hypotheses.

## Full repository register · 29 December 2026

The following register covers **all 33 repositories currently visible in my connected GitHub account inventory**: **21 public and 12 private**. Work in external upstream repositories is described separately in [Selected upstream contributions](#selected-upstream-contributions-and-proposed-fixes). This is a current account inventory, not a claim to recover deleted, renamed or inaccessible historical repositories.

Private repository names are disclosed here intentionally, but private repositories remain private. Private rows are **not linked**. The summary is deliberately limited to project purpose and broad status; it does not expose private source, internal files, evidence archives, credentials, unreleased implementation details or private branches.

### Computing, languages and verifiable execution

| Repository | Visibility | Scope |
| --- | --- | --- |
| [SharkByte](https://github.com/reggaesharkk/SharkByte) | Public | My experimental programming language, VM, Studio, circuit-simulation and numerical-verification environment. Its public record separates tested capabilities from research prototypes and unresolved assurance boundaries. |
| `SharkByte-Certify` | Private | Contract-based verification infrastructure for checking results against the requests that produced them. Work includes exact arithmetic and quantum certificate checking, cross-architecture proof rebuilds and a pinned native-verifier trial; broader correspondence and containment questions remain open. |
| [SharkLang v2.4.2](https://github.com/reggaesharkk/sharklang-v2.4.2-release) | Public | Approval-gated policy language, compiler and runtime, with signed examples and Lean-backed certificate work. |
| [SharkLang Evidence Desk](https://github.com/reggaesharkk/sharklang-evidence-desk) | Public | Local archive-inspection utility for manifests, hashes, unsafe paths and selected credential patterns; inspection is kept separate from extraction or execution. |
| [The Reggae Shark Protocol](https://github.com/reggaesharkk/The-Reggae-Shark-Protocol) | Public | Signed-ledger gateway and request lifecycle with isolated signing and a versioned formal/release record. |
| [IntentSeal](https://github.com/reggaesharkk/intentseal) | Public | Verifiable research-kernel and mediated-action lineage work, including certificate-bound promotion and dual-seal records. |
| `claimcheck` | Private | Receipts for claims made by software agents. It checks claims against Git changes and recorded command evidence, with optional replay; its verdicts distinguish confirmed, recorded, partial, stale, asserted and contradicted claims. The 0.4 regression-proof checker work was merged in the private repository. |
| `SharkPilot` | Private | Private exploratory development workspace. Its repository currently has no substantive public project description, so I make no broader capability claim here. |
| [`anneal` working repository](https://github.com/reggaesharkk/anneal) | Public | Working repository associated with my formal-verification research and proposed proof-maintenance contribution to Google's Anneal project. |
| [`Power-Fx` working repository](https://github.com/reggaesharkk/Power-Fx) | Public | Working repository associated with my mixed-numeric `Switch` interpreter change proposed to Microsoft Power Fx. |
| [Profile README repository](https://github.com/reggaesharkk/reggaesharkk) | Public | This profile and its portfolio documentation. |
| [Personal website source](https://github.com/reggaesharkk/reggaesharkk.github.io) | Public | Source for my personal research website. |

### Mathematics, physics and information

| Repository | Visibility | Scope |
| --- | --- | --- |
| [Physics v1.5 · Dynamical Sector](https://github.com/reggaesharkk/physics-v1-dynamical-sector) | Public | Computer-assisted nonlinear dynamics, periodic-orbit classification, continuation, control bounds and formal-recovery work. Global and theorem-boundary limitations are recorded with the results. |
| [Theory of Bounded Existence](https://github.com/reggaesharkk/theory-of-bounded-existence) | Public | Model-specific nonlinear ODE, boundary and bifurcation analysis, with Lean formalization of selected results. |
| [Navier–Stokes Bridge Audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | Public | Finite Fourier–Galerkin certificates and audits of the steps needed to connect finite-dimensional calculations to continuum conclusions. No global regularity or blow-up proof is claimed. |
| [LRSC · Odd-Ring Spectral Rank](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) | Public | Exact spectral-rank, subset-optimization and finite approximation certificates, alongside numerical compression experiments and their limits. |
| [Riemann Bandwidth-One Verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | Public | Finite-matrix and bandwidth-one Weil-form research, exact arithmetic and selected Lean verification. The strict greater-than-79% simple critical-line-zero target remains open. |
| [Riemann Bandwidth-One Frontier Audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | Public | Independent audit of finite certificates and proof bridges in the same programme. The Riemann Hypothesis is not proved. |
| [The Theory of Me](https://github.com/reggaesharkk/the-theory-of-thinking-me) | Public | Preprint and formal/computational work on self-modeling, emergence, finite observation and limits of recursive reconstruction. The published v0.1 preprint is not peer reviewed. |
| `bounded-information-research` | Private | Research on information storage versus discovery, finite observation, reset/transition costs, resource accounting and exact strategy bounds. Private working evidence and formalization details are not reproduced here. |
| `geometry-of-perspective` | Private | Research on bounded observers, collective information, adaptive discovery, observational equivalence and recursive closure. Its current private checkpoint records 29 exploratory experiments, 7,050 computational checks and 26 formal theorem roots; the complete independent audit of all exploratory experiments remains open. |
| `matsya-time-was-born` — MATSYA / TRIKĀLA | Private | My central integration programme connecting Ramanujan-inspired mathematical exploration, arithmetic structure, information and discovery limits, formal verification, and SharkByte as an executable foundation. Its versioned research sequence has advanced through MATSYA V68; this is an ongoing private programme, not a claim that every research direction is complete or peer reviewed. |
| [Reggae Shark Universe](https://github.com/reggaesharkk/Reggae-shark-universe-) | Public | Public directory and dated map connecting research programmes, repositories, manuscripts and evidence snapshots. |

### AI evaluation, agency and retention

| Repository | Visibility | Scope |
| --- | --- | --- |
| [Ψ Self-Modeling Benchmark](https://github.com/reggaesharkk/psi-self-modeling-benchmark) | Public | Controlled evaluations of self-modeling-related behaviours, with matched traces, counterbalancing and explicit limits on interpretation. It is not a consciousness test. |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | Public | Experimental design and evaluation of model-generated text under controlled style and processing conditions, including recorded failures and prospective-study boundaries. |
| `strength-interventional-retention-profile` | Private | STRENGTH intervention/retention research. The current v1.2 record supports an engineering/reproducibility result and exploratory predictive findings; the confirmatory H4 claim remains **OPEN**, with cross-platform differences preserved rather than dismissed. |
| [STRENGTH-B3 Interceptor Core](https://github.com/reggaesharkk/STRENGTH-B3-Interceptor-Core) | Public | Public record of claim withdrawals and requirements for future hardware, performance and firewall validation. |
| [Strength Intent · Lean](https://github.com/reggaesharkk/strength-intent-ns-lean) | Public | Recurrent forward-step implementation and selected elementary Lean inequalities under explicit assumptions; predictive value remains open. |

### Private upstream-review and verification workspaces

These repositories preserve issue-specific investigations and reproducibility material. They are not upstream projects, do not imply endorsement by the upstream maintainers, and are not evidence that a proposed change has been accepted.

| Repository | Visibility | Scope |
| --- | --- | --- |
| `cedar-spec-issue-1113-review` | Private | Working review package for Cedar formalization and translation-error exactness research. The proof work is distinct from upstream acceptance or merge. |
| `lean-exponentiation-resource-review` | Private | Research package for a conservative, opt-in result-size budget for exponentiation, compatibility tests and resource-policy analysis. |
| `openxla-reduction-order-review` | Private | Reproduction and candidate-repair work on ordered reductions and noncommutative reducer semantics in the OpenXLA/StableHLO ecosystem. |
| `hexagon-hvx-int-to-fp-review` | Private | Independent verification package for an HVX integer-to-floating-point rounding-carry issue and candidate repair. The recorded emulator evidence is not physical Hexagon hardware validation. |
| `llvm-uitofp-signed-zero-review` | Private | Strict floating-point investigation of unsigned integer vector conversion and negative zero on x86, with a candidate correction and formal model. |

## Archives and contact

[**Reggae Shark Universe**](https://github.com/reggaesharkk/Reggae-shark-universe-) is my public research directory with dated milestones and pinned source revisions. For the full evidence history, see the [research dossier and executive map](https://github.com/reggaesharkk/Reggae-shark-universe-#executive-map-of-the-ten-research-programs--26-october-2026-snapshot) and each specialist repository. Rights and licenses are project-specific.

I welcome independent replays, counterexamples and stronger tests. If you find a discrepancy, please share the source revision, smallest reproducible example and expected result.

[Email](mailto:starxshark@gmail.com) · [ORCID](https://orcid.org/0009-0002-1170-4487) · [CV](CV.md) · [All repositories](https://github.com/reggaesharkk?tab=repositories)

*Portfolio snapshot: 29 December 2026. Public links point to public repositories and published material. Private repository names and short, high-level descriptions are intentionally disclosed in the register by choice; the repositories remain private. No private source code, raw evidence packages, credentials, internal branches or unreleased technical specifications are published here. Each result remains limited to its cited evidence, assumptions and stated status.*
