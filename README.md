<img src="assets/night-soundings.svg" alt="Reggae Shark. What would still be true in a different future?" width="100%">

# Prince Upadhyay

**Independent researcher · Creator of SharkByte · Mathematics, computation and verifiable systems**

I've always been fascinated by the possibility that what we see is only part of what is there. A familiar room, an unexpected detail, a question that nobody thought to ask. Perhaps that is why I love *Back to the Future*: change one thing, and you may have to rethink everything that follows.

I bring that curiosity into my research. I study how systems learn about themselves, how information can be reconstructed from incomplete observations, and how we can distinguish a convincing answer from a correct one. I build programming languages, numerical experiments and mathematical verification tools to explore those questions.

**I want to build things that don't require people to take my word for them.** If a result is right, its evidence should survive an independent check. If it is wrong, the failure should remain part of the record.

[Research portfolio](https://github.com/reggaesharkk/Reggae-shark-universe-) · [SharkByte](https://github.com/reggaesharkk/SharkByte) · [CV](CV.md) · [ORCID](https://orcid.org/0009-0002-1170-4487)

## My flagship project — SharkByte

[SharkByte](https://github.com/reggaesharkk/SharkByte) is an experimental programming language and computational research environment. It combines a classical virtual machine, CPU-based quantum circuit simulation, a local Studio with web/app building tools, numerical research and independent result verification.

I began with a question about how language models judge their own answers. That work made me increasingly interested in the relationship between a result and the evidence behind it. SharkByte is my attempt to turn that interest into a practical computing system.

| Selected milestone | What it means |
| --- | --- |
| **4,294,967,296 populated entries** | A structured 50-qubit GHZ-family experiment checked every packed entry against a closed-form reference on Google Colab and Google Compute Engine, with matching array hashes. [Public evidence](#computing) |
| **1,000-qubit compact certificates** | An experimental checker verifies selected exact signed amplitudes and probabilities of supported Clifford circuits without dense state enumeration. [Draft PR #42, Phase 4](https://github.com/reggaesharkk/SharkByte/blob/cf4e41feed36916f811639723b5c88608e3b3205/docs/rust-quantum-phase4-report.md) |
| **2.34× throughput in a measured batch experiment** | On one Linux x64 host, switching the Rust batch reference from matrix to exact verification reduced the full CLI time from 3.302 s to 1.412 s for 1,000 circuits. [Draft Phase 3 results](https://github.com/reggaesharkk/SharkByte/blob/25d0056f83b1dae475aa25b2b726d59151f72e1d/docs/rust-quantum-phase3-report.md) |
| **Formal result acceptance** | A Lean reference theorem connects accepted certificate bytes and an independently supplied ordered request to exact signed amplitudes, marginals and the same terminal state for the supported circuit model. [Draft Phase 11](https://github.com/reggaesharkk/SharkByte/pull/42) |

The distinction I am pursuing is computation with independently checkable evidence, not a universal claim of faster simulation. The Rust and compact-certificate milestones are public research drafts, not capabilities merged into the current release. General executable refinement, authenticated provenance and strict containment remain unresolved.

## Latest paper · A stable equilibrium and two periodic orbits

I kept the equations and every parameter fixed. Depending on the starting point, the system settles to a steady state or repeats a motion every 16.05 time units. A shorter, unstable cycle sits close to the stability threshold.

[Illustrated paper](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/bistability.pdf) · [Proof](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/two-cycle.md) · [Interval bounds](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/validate.log)

## Research at a glance

My work spans mathematical physics, spectral reduction, AI evaluation, formal methods and trustworthy computation. Some results are mathematical theorems, some are finite computational certificates, and others are exploratory experiments. I keep those categories separate.

| Research area | Selected result |
| --- | --- |
| Spectral mathematics (LRSC) | Exact rank 41; fixed-instance output minimum 11 and joint field/output minimum 25, supported by published finite certificates. |
| AI evaluation | 4,000 statistical model fits; a separate exploratory local-HF study recorded terminal outcomes for all 1,040 requested item/model pairs and 6,673 T4 generations. |
| Mathematical self-modeling | The Theory of Me v0.1: a model-specific certified saddle-node and exact finite minimax reconstruction obstruction. [Preprint DOI](https://doi.org/10.5281/zenodo.24688720) |
| Verification and security | The Reggae Shark Protocol, IntentSeal/VRK and SharkLang preserve authorization, evidence validation and reproducible failure controls within their documented contracts. |
| Analytic mathematics and dynamics | Riemann bandwidth-one verification, Navier–Stokes finite approximations and nonlinear dynamical systems; unresolved analytic obligations remain explicitly open. |

*Public research snapshot: 12 December 2026. Private development and unreleased integration work are not included as completed public results.*

## What each project does

| Repository | What I built or studied | What I checked or published |
| --- | --- | --- |
| [SharkByte](https://github.com/reggaesharkk/SharkByte) | I built an experimental programming language, classical VM, CPU quantum simulator, local Studio and numerical verification tools. | Over four billion structured entries checked across two cloud runs; separate public draft research explores compact exact certificates and a Lean reference checker. |
| [Odd-ring spectral rank](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) | I worked out how many measurements I could leave out and still recover an accurate result. | For the fixed 99-site instance, the published finite certificates establish minimum supports of 11 for output alone and 25 for joint field/output accuracy, under the documented tolerance and certificate assumptions. |
| [Dynamical sector](https://github.com/reggaesharkk/physics-v1-dynamical-sector) | Can the same equations settle down or keep oscillating without changing any settings? | Yes. I found two stable outcomes and a second, unstable oscillation. [Read the illustrated paper](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/bistability.pdf). |
| [Theory of Bounded Existence](https://github.com/reggaesharkk/theory-of-bounded-existence) | I studied a system described by four changing numbers. I wanted to know which kinds of motion its rules allow. | I showed that the same rules allow a stable resting state and a repeating cycle, even without a repeated push from outside. |
| [The Theory of Me](https://github.com/reggaesharkk/the-theory-of-thinking-me) | I study mathematical self-modeling, recursive reconstruction, endogenous feedback, and what finite observation can identify. | My v0.1 preprint reports a model-specific certified fold and a finite minimax reconstruction obstruction. The observer remains development-only; it does not establish consciousness or physical universe reconstruction. [Registered preprint DOI](https://doi.org/10.5281/zenodo.24688720). All Rights Reserved. |
| [Navier–Stokes bridge audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | I ran the same fluid simulation eight times, keeping the starting conditions fixed and increasing the level of detail. | I published the results so readers can compare what changes at each setting. Whether the conclusions hold at unlimited detail remains an open mathematical question. |
| [Riemann bandwidth-one verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | I checked ways of simplifying calculations used to study the zeros of the Riemann zeta function, a function connected to prime numbers. | I proved one rule for a simplified calculation and found examples where an assumption about positive and negative values fails. The 79.627% result applies to the finite model. |
| [Riemann frontier audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | I reviewed a proposed proof about zeta zeros one step at a time so someone else can check the work. | I published calculations that use exact numbers and proofs for individual steps. I identified which steps still need proof before anyone can claim the proposed result. |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | I study whether a language model rates its own answers differently from answers written by another model. I use a second model to rewrite answers in a similar style so familiar wording is less likely to influence the rating. | I ran 4,000 simulated model fits. By 30 November 2026, the separate local-HF study recorded 1,040/1,040 terminal outcomes, including 919 complete pipelines, 96 skips and 25 failed-closed rows. |
| [Ψ Self-Modeling Benchmark](https://github.com/reggaesharkk/psi-self-modeling-benchmark) | I show a model two answers with the authors' names removed and ask which answer it wrote. I vary the wording to check whether writing style gives the answer away. | I built a repeatable two-choice test. Random guessing would average 50% correct, giving readers a reference for interpreting a score. |
| [STRENGTH-B3 Interceptor Core](https://github.com/reggaesharkk/STRENGTH-B3-Interceptor-Core) | I reviewed my early claims about a proposed software security tool and checked which ones the available tests supported. | I publicly withdrew the performance and firewall claims and documented the evidence still needed before the tool could be judged ready for use. |
| [Strength Intent · Lean](https://github.com/reggaesharkk/strength-intent-ns-lean) | I wrote code that takes a model's current numbers and calculates its next set of numbers. | I implemented the calculation in Python and C++ and used Lean, a proof checker, to verify two mathematical rules under their stated assumptions. |
| [IntentSeal and VRK](https://github.com/reggaesharkk/intentseal) | I built software that checks whether an action has the required authorization and whether a submitted claim includes the evidence required for approval. | Version 0.3.1 passed 30 release tests and rejected all 33 submissions designed to trick the checker in that test set. |
| [The Reggae Shark Protocol](https://github.com/reggaesharkk/The-Reggae-Shark-Protocol) | I built a gateway that records the actions it handles and digitally signs the records. A reviewer can later check who signed a record and whether it has changed. | Version 1.3.2 includes 42 computer-checked mathematical statements and passed all 42 release tests. |
| [SharkLang](https://github.com/reggaesharkk/sharklang-v2.4.2-release) | I built a programming language for specifying which software actions require approval and a program that enforces those rules. | I released the tools for translating and running those rules, a signed example, and a proof certificate. All 70 tests passed on Ubuntu ARM. |
| [SharkLang Evidence Desk](https://github.com/reggaesharkk/sharklang-evidence-desk) | I built a tool that inspects a software ZIP before anyone runs the code inside it. | It checks whether files are readable, flags unsafe file paths, compares contents with recorded file hashes, and looks for patterns associated with exposed credentials. |
| [Reggae Shark Universe](https://github.com/reggaesharkk/Reggae-shark-universe-) | I keep my research papers, project links and dated records together so readers can find the source of a claim. | The archive links milestones to specific versions of the code. Readers can find the version used for a result even after the project changes. |
| [Research profile and CV](https://github.com/reggaesharkk/reggaesharkk) | I maintain this profile and my CV as a guide to my public work. | Each entry links to a repository where readers can inspect the code, calculations, tests or research records for themselves. |

## Navigate

[![Computing](https://img.shields.io/badge/Computing-24595d?style=flat-square)](#computing) [![Mathematics](https://img.shields.io/badge/Mathematics-514277?style=flat-square)](#mathematics) [![Model evaluation](https://img.shields.io/badge/Model%20evaluation-78452f?style=flat-square)](#ai-evaluation) [![Verification](https://img.shields.io/badge/Verification-354f73?style=flat-square)](#verification-tools) [![Archives](https://img.shields.io/badge/Archives-404957?style=flat-square)](#archives-and-contact)

**[Full portfolio and pinned sources](https://github.com/reggaesharkk/Reggae-shark-universe-#the-public-work)** · [CV](https://github.com/reggaesharkk/reggaesharkk/blob/main/CV.md) · [ORCID](https://orcid.org/0009-0002-1170-4487)

## Computing

<img src="assets/replay.svg" alt="Two matching traces illustrate the cross-machine replay." width="100%">

**SharkByte** is my experimental programming language, CPU simulator and verification workspace. Its largest public benchmark checked **4,294,967,296 populated entries** for a connected 50-qubit GHZ-family circuit. Colab and Google Compute Engine each compared the packed entries with a closed-form reference. Their basis and amplitude array hashes matched. [Google Cloud receipt](https://github.com/reggaesharkk/SharkByte/blob/26dae2551b926feae8641bc4bf46c498d03dcc12/evidence/connected-ghz50-gcp/2p32/sharkbyte-ghz50-4b-gcp-receipt.json) · [Colab receipt](https://github.com/reggaesharkk/SharkByte/blob/26dae2551b926feae8641bc4bf46c498d03dcc12/evidence/connected-ghz50-colab/retry-2p32/sharkbyte-connected-ghz50-4294967296-colab.json)

| Milestone | What the record supports |
| --- | --- |
| Sparse simulation | A connected 40-qubit circuit reached **33,554,432 populated amplitudes**. A separate eight-component circuit reached **16,777,216**, all compared with Cirq. A connected 20-qubit circuit agreed across four engines on all **1,048,576 amplitudes**. [Benchmark records](https://github.com/reggaesharkk/Reggae-shark-universe-#sharkbyte) · [Connected 40-qubit receipt](https://github.com/reggaesharkk/SharkByte/blob/main/evidence/connected-ghz40-32m-colab/sharkbyte-connected-ghz40-33554432-colab.json) |
| Local and cloud replay | The 16-million-entry Studio benchmark recorded **2.77 GiB** peak process memory on Windows ARM64. A separate moving-coordinate audit matched seven recorded payload fields across Windows, WSL2, Colab and Google Compute Engine. [Cross-platform records](https://github.com/reggaesharkk/SharkByte/tree/main/evidence/gce-moving-branch-cross-platform-20261120/) |
| Circuit simplification and support tracking | The simplifier cancelled **107 inverse pairs** in a 214-gate round trip. Exact replay checked protected coordinates across **322,560 four-qubit affine maps**. The cumulative error bound covers the specified X/Z/CX schedules. [Simplification receipt](https://github.com/reggaesharkk/SharkByte/blob/main/evidence/roundtrip17-inverses.json) · [Support bounds](https://github.com/reggaesharkk/SharkByte/blob/main/docs/certified-bounded-support.md) |
| Hadamard error accounting | H3 checks an error allowance at each gate. H4 reproduced the recorded output bits and numerical charges on Windows ARM64 and Ubuntu under WSL2. Public Gate 4b replays the archived fixture. The Gate 4c strict containment criterion failed. [H4 replay contract](https://github.com/reggaesharkk/SharkByte/blob/main/docs/h4-gate4b-compatibility.md) · [Gate 4c audit](https://github.com/reggaesharkk/SharkByte/pull/39) |
| Certify RC1 · private trials | The public report records **74 Lean modules** rebuilt on ARM64 and x86-64, **220/220** expected Linux x86-64 verifier outcomes, **10/10** SDK regressions and **9/9** native integration cases. It includes exact rational acceptance of **13/250**. The private quantum contract covers X/Z/CX/H up to eight qubits and 64 gates without pruning. Native ARM64 deployment remains blocked. [Public trial summary](https://github.com/reggaesharkk/SharkByte#private-research-milestones--gates-6b156b23) |

### Public draft research — Rust and compact quantum certificates

[PR #42](https://github.com/reggaesharkk/SharkByte/pull/42) remains open, unmerged and frozen at the [Phase 11 checkpoint](https://github.com/reggaesharkk/SharkByte/commit/710506c3f3fa4b47a44d4227efb8132cd6c6f80b). These experiments are separate from the released Python-default language and simulator.

| Research result | Recorded scope and limits |
| --- | --- |
| Batch speed | Phase 2: 3.342 s versus 4.189 s complex Python for 1,000 circuits (about 1.25× throughput). Phase 3: 3.302 s to 1.412 s for the same Rust path with a different reference verifier (2.34× throughput). No single-circuit or universal speed advantage. [Batch and exact-reference evidence](https://github.com/reggaesharkk/SharkByte/pull/42) |
| Compact scaling | At 1,000 qubits, the signed GHZ and full-support product certificates used 18,073 and 172,990 bytes respectively; median independent replay was 1.599 and 251.647 ms on the measured Linux x64 host. The product state's 2^1000 nonzero amplitudes were not enumerated. [Phase 4](https://github.com/reggaesharkk/SharkByte/blob/cf4e41feed36916f811639723b5c88608e3b3205/docs/rust-quantum-phase4-report.md) |
| Native producer | The Rust producer passed 2,404 exact-validation circuits against the independent checker; native JSON beat both Python JSON baselines in 10/19 full-pipeline cases. [Phase 7](https://github.com/reggaesharkk/SharkByte/blob/df2ca4d5abe225d3beb10cb116105c1129e8d2cb/docs/rust-quantum-phase7-report.md) |
| Formal reference | Phase 11's Lean theorem binds admitted certificate bytes, the caller's exact ordered request and policy, signed amplitudes, dyadic marginals and the same terminal state. Fresh trust-zero replay matched 19 historical objects and 242 axiom entries. The draft reports 15/15 passing workflows; the optional hosted Lean job was skipped, with a separate Linux x86-64 replay recorded. [Proof and review guide](https://github.com/reggaesharkk/SharkByte/blob/710506c3f3fa4b47a44d4227efb8132cd6c6f80b/research/clifford-interface/README.md) |

Stim was faster in measured native tableau and prepared sampling comparisons. Broad Lean verifier performance also failed the tested deadline. The reference theorem is not proof of Python/Rust executable equivalence, general decoder completeness, H4 word correspondence, OS containment or authenticated execution. Historical Gate 4c remains **FAIL**. No new registry capability or release is claimed.

[Open the integrated Colab notebook](https://colab.research.google.com/github/reggaesharkk/SharkByte/blob/main/notebooks/SharkByte-Colab-Integrated-Verification.ipynb) · [All SharkByte milestones and notebooks](https://github.com/reggaesharkk/SharkByte#verified-achievements--google-cloud-colab-and-local-systems) · [↑ Back to navigation](#navigate)

## Mathematics

<img src="assets/ring.svg" alt="" width="100%">

| Project | Mathematical milestone |
| --- | --- |
| [LRSC odd-ring spectral rank](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) | Proved that the channel-family rank equals the number of active reflection orbits under the stated masking conditions. A separate **99-site** certificate excludes every subset of ten or fewer channels and exhibits **11** that meet relative complex L₂ error 0.001 for the fixed instance. [Finite certificate](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/main/finite-benchmark/k001-certificate/CERTIFICATE.md) |
| [Dynamical sector · Appendix A](https://github.com/reggaesharkk/physics-v1-dynamical-sector) | At width 0.43 and gain 5.292434, validated returns separate a saddle cycle from an attracting cycle. Lean checks 32 selected results separately from the interval integration. [Illustrated paper](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/bistability.pdf) · [Proof](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/two-cycle.md) · [Interval bounds](https://github.com/reggaesharkk/physics-v1-dynamical-sector/blob/75360162dcde231b8086b34971fe273578cc57e2/research/validate.log) |
| [Theory of Bounded Existence · Appendix B](https://github.com/reggaesharkk/theory-of-bounded-existence) | Extended the analysis to a **4D soft-wall ODE**. The release records **17 Lean boundary theorems**, an exact rational Hopf monotonicity result, and coexistence of a stable origin and a periodic orbit at zero drive in the specified model. |
| [Navier–Stokes bridge audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | Published finite Fourier–Galerkin records for the same initial data across cutoffs **N = 11 through 18**. The M14 recurrence depends on imported bounds. M15 and the passage to continuum regularity remain open. [Evidence timeline](https://github.com/reggaesharkk/navier-stokes-bridge-audit/blob/main/notes/NAVIER_STOKES_EVIDENCE_TIMELINE_2026_11_04.md) |
| [Riemann bandwidth-one verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | Proved a finite-dimensional discrete Loewner band-truncation theorem and certified finite-filter sign counterexamples. The **68.820273%** calculation is conditional. **79.627%** is a finite-model result. [Mathematical status](https://github.com/reggaesharkk/riemann-bandwidth1-verification#current-mathematical-status) |
| [Riemann frontier audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | Preserved exact-arithmetic replays and selected Lean proofs for individual steps. The **A1294** root predicate, the **WP84** ordinary-prime aggregate, the strict **>79%** simple-zero bound and the Riemann Hypothesis remain open. |

### LRSC field and output certificates

On the 99-site benchmark at threshold 0.08, the post-stencil channel space has rank 41. Eleven channels suffice for output alone. S1 quantifies how that witness loses masked-field accuracy. The published S2 finite computational certificate reports a minimum of 25 channels for both errors at tolerance 0.001, with a separate exact-integer exclusion of every smaller support. This is distinct from a claim of complete formal-kernel replay of the entire historical search. The separate industrial compression study closed with zero incremental primary savings. [Mathematical certificates and research record](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/pull/11)

**LRSC research consolidation — published 29 November 2026.** My [LRSC research archive](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/tree/917605a1ce5c60191fade07926ebf5dd8d7b5708) brings together the Windows and Ubuntu development history, exact rank 41 and finite output-only minimum 11 at the specified benchmark, the joint field/output minimum of 25 among 50 channels, and independent exclusion accounting for 499,744,650,202,436 subsets. The measured synthetic codec comparisons include 50 winning configurations and four highlighted savings from 12.24% to 67.55% against the smallest recorded passing alternatives. The separate industrial studies found zero incremental primary-gate curvature savings. These results remain scoped to their documented hypotheses and benchmarks. [Published research](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) · [Compression evidence](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/917605a1ce5c60191fade07926ebf5dd8d7b5708/compression/synthetic/wins.csv).

[↑ Back to navigation](#navigate)

## AI evaluation

<img src="assets/signals.svg" alt="" width="100%">

| Project | Experiment or audit |
| --- | --- |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | Completed **4,000 simulated model fits** across 500 replicates. Under the prespecified calibration rule, Phase 7 retained the correlated M1 model for a future study. My v8.6.3 master lock remains paused. The v9 local-HF synthesis through **30 November 2026** records **1,040/1,040 terminal item-slot outcomes**, with **919 complete pipelines**, 96 style skips, 25 failed-closed rows and **6,673 local T4 generations**. The 1 December OSF registration freezes the earlier exploratory evaluation and defines a prospective boundary for later runs; it does not retroactively preregister those results. [Study and analysis boundaries](https://github.com/reggaesharkk/self-referential-processing-designlab) · [OSF registration](https://doi.org/10.17605/OSF.IO/XU3WA) |
| [Ψ Self-Modeling Benchmark](https://github.com/reggaesharkk/psi-self-modeling-benchmark) | Built a deterministic, two-choice self-versus-peer diagnostic with anonymized presentation, matched controls, style controls and a **50% chance baseline**. The v4 record is pre-confirmatory. |
| [STRENGTH-B3 Interceptor Core](https://github.com/reggaesharkk/STRENGTH-B3-Interceptor-Core) | Published a correction record withdrawing the earlier H4 performance, hardware-validation and firewall claims. It identifies the training, holdout and deployment evidence a future evaluation would require. |
| [Strength Intent · Lean](https://github.com/reggaesharkk/strength-intent-ns-lean) | Implemented a small recurrent forward step in Python/NumPy and C++. A separate Lean file proves two elementary inequalities under stated assumptions. H4 predictive value remains open. |

The October dossier also records a gradient audit of **100 recurrent networks**. Finite-difference checks agreed to within 10⁻⁹, while the proposed D−2 marker failed its test (*r* = −0.023). [Program 09 in the archived executive map](https://github.com/reggaesharkk/Reggae-shark-universe-#executive-map-of-the-ten-research-programs--26-october-2026-snapshot)

[↑ Back to navigation](#navigate)

## Verification tools

<img src="assets/ledger.svg" alt="" width="100%">

| Release | What I built and checked |
| --- | --- |
| [IntentSeal and the Verifiable Research Kernel](https://github.com/reggaesharkk/intentseal) | Froze the mediated-action kernel lineage and released VRK **v0.3.1** for claims with traceable evidence. Its release gates passed **30/30 tests**, rejected **33/33 adversarial cases** and checked certificate-bound promotion and dual seals. |
| [The Reggae Shark Protocol v1.3.2](https://github.com/reggaesharkk/The-Reggae-Shark-Protocol) | Built an application-level gateway with an Ed25519-signed execution ledger. The release records **42 Lean theorems** across three modules, including **16 lifecycle theorems**, plus **42/42 tests**. [Versioned archive](https://doi.org/10.5281/zenodo.23618032) |
| [SharkLang v2.4.2](https://github.com/reggaesharkk/sharklang-v2.4.2-release) | Released an approval-gated policy language with a compiler, runtime, signed example and Lean certificate. Ubuntu aarch64 passed **70/70 tests**. Windows ARM64 passed **69**, with one POSIX-only skip. [Archived release](https://doi.org/10.5281/zenodo.23841845) |
| [SharkLang Evidence Desk 0.1.1](https://github.com/reggaesharkk/sharklang-evidence-desk) | Built a local ZIP auditor that checks archive readability, path hazards, SHA-256 manifests and selected credential patterns without extracting or executing the contents. Test execution and proof checking remain separate review steps. |

[↑ Back to navigation](#navigate)

## Archives and contact

[Reggae Shark Universe](https://github.com/reggaesharkk/Reggae-shark-universe-) holds the project map, pinned source revisions and the research dossier for Programs 01–09. The [ten-program executive map](https://github.com/reggaesharkk/Reggae-shark-universe-#executive-map-of-the-ten-research-programs--26-october-2026-snapshot) links the dated milestones to their archival records.

I welcome independent replays, counterexamples and proposals for a stronger test. If you found a discrepancy, send the source revision, the smallest example that shows it and the result you expected. [Email me](mailto:starxshark@gmail.com) · [ORCID](https://orcid.org/0009-0002-1170-4487) · [↑ Back to navigation](#navigate)
