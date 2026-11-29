<img src="assets/night-soundings.svg" alt="Reggae Shark. What would still be true in a different future?" width="100%">

# Prince Upadhyay

“You're a day early,” says the stranger at my door. In her hand is tomorrow's newspaper. In the photograph, I'm the one knocking.

That's what I love about stories like *Back to the Future*. Change one detail and an ordinary scene becomes a question. Which detail would I change to find out what's really going on?

## How I came to build SharkByte

I started with a question about judgment. Would a language model judge an answer differently if it had written the answer itself? To study that, I had to keep track of who wrote each answer, what changed in a rewrite, and what I could learn from the difference. Along the way, I built **SharkByte** from scratch: an experimental programming language, a CPU simulator for quantum circuits, and tools for checking the results.

| What I can do with SharkByte | Why I built it this way |
| --- | --- |
| ![Sparse simulation](https://img.shields.io/badge/SIMULATE-sparse_states-24595d?style=flat-square) | A circuit can have many possible outcomes but give only some of them a nonzero amplitude. For circuits with that structure, I can store the populated entries and avoid allocating a slot for every possibility. |
| ![Reference checks](https://img.shields.io/badge/CHECK-every_entry-514277?style=flat-square) | I can compare each stored outcome and its amplitude with a known formula. That lets me catch a wrong entry even when a few sampled answers look right. |
| ![Replay](https://img.shields.io/badge/REPLAY-across_machines-78452f?style=flat-square) | I can carry a benchmark from one machine to another and compare fingerprints of the output arrays. With a general-purpose language I'd ordinarily have to assemble that checking workflow myself. In SharkByte I can reuse it. |

**What did four billion entries prove?** A 50-qubit system has over a quadrillion possible basis states. For one connected circuit in the GHZ family, I had a formula that told me which entries to expect and what their amplitudes should be. That gave me a way to ask a practical question: could my software handle **4,294,967,296 populated entries** and still check every one of them? I ran the comparison on both Colab and Google Compute Engine. Both runs checked the entries against the formula, and their output fingerprints matched. The milestone is the size of the result I could verify and reproduce for this circuit. Other circuits can require very different amounts of memory. [Benchmark receipts and further milestones](#computing)

## What each project does

| Repository | The idea in everyday words | What I built or established |
| --- | --- | --- |
| [SharkByte](https://github.com/reggaesharkk/SharkByte) | Imagine a book with a trillion numbered pages and writing on only a few. I keep the page numbers and the writing so I can check each entry without storing a book full of blanks. | I checked all 4,294,967,296 populated entries of one connected 50-qubit circuit against a formula and reproduced the output hashes on two platforms. |
| [Odd-ring spectral rank](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) | Think of 50 dials you could read. If you only want the final answer, you can read fewer dials. If you also want the pattern that produced it, you need more. I worked out exactly how many for one ring. | On a fixed 99-site ring, I certified that 11 channels suffice for the output and 25 are necessary and sufficient for both field and output at the specified tolerance. |
| [Dynamical sector](https://github.com/reggaesharkk/physics-v1-dynamical-sector) | Picture a marble inside an invisible box. At each wall I check which directions the rules let it move. Checking all six walls tells me whether it can ever get out. | I checked the inequalities on all six faces of a three-dimensional box in Lean. Together they establish that trajectories of the specified model stay inside. |
| [Theory of Bounded Existence](https://github.com/reggaesharkk/theory-of-bounded-existence) | Can the same set of rules let one system settle down and another keep circling? I built a model where both behaviors are possible, depending on where you start. | In my four-dimensional model, I established coexistence of a stable origin and a periodic orbit at zero drive. The release includes 17 Lean boundary theorems. |
| [Navier–Stokes bridge audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | Imagine replaying the same swirl of water at eight levels of detail. I keep the starting swirl fixed so a reader can see which changes come from the level of detail. | I published runs from the same initial data at eight cutoffs, N = 11 through 18. Readers can compare resolutions and trace the open step to continuum regularity. |
| [Riemann bandwidth-one verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | A shortcut in a long calculation can change the sign of its answer. I found cases where that happens and proved a rule for one simplified calculation connected to the study of prime numbers. | I proved a finite matrix truncation theorem and certified counterexamples to a sign assumption. The reported 79.627% belongs to the finite model. |
| [Riemann frontier audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | Think of a long proof as a bridge built in sections. I give readers calculations they can repeat for individual sections and mark the gaps that still stand between those sections and the final claim. | I archived exact-arithmetic replays and Lean proofs for individual steps. The audit identifies the root and prime-sum conditions still needed for the proposed simple-zero bound. |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | A teacher grading unsigned homework might recognize their own handwriting. I use another model to rewrite an answer in a neutral style, then ask the original model to judge it again. | I ran 4,000 simulated fits to check my method. In the separate v9 GPU study, my 29 November checkpoint covered 686 model/item pairs, including 594 complete pipelines. |
| [Ψ Self-Modeling Benchmark](https://github.com/reggaesharkk/psi-self-modeling-benchmark) | I hide the names on two answers and ask a model which one it wrote. A coin flip would get about half right. Changing the wording helps me check whether style gave the answer away. | I built a two-choice test with matched examples, style controls and a 50% chance baseline. Those controls give readers a way to interpret a model's score. |
| [STRENGTH-B3 Interceptor Core](https://github.com/reggaesharkk/STRENGTH-B3-Interceptor-Core) | If a warning light goes on during a practice drill, how do I know it will work next time? I reviewed what my early tests actually showed and published the claims I had to withdraw. | I published a correction withdrawing earlier performance and firewall claims and identified the holdout and deployment evidence needed to evaluate them. |
| [Strength Intent · Lean](https://github.com/reggaesharkk/strength-intent-ns-lean) | I wrote the same small calculation in two languages. It takes the previous set of numbers and computes the next one. I also used a proof checker to verify two rules about the math. | I implemented the update in Python and C++ and proved two elementary inequalities in Lean. That gives reviewers concrete code and explicit mathematical assumptions. |
| [IntentSeal and VRK](https://github.com/reggaesharkk/intentseal) | Think of a permission slip stapled to the evidence for a decision. I built checks that can reject a submission when those pieces do not fit together. | I released VRK v0.3.1. Its release checks passed 30 tests and rejected all 33 adversarial cases in the suite. |
| [The Reggae Shark Protocol](https://github.com/reggaesharkk/The-Reggae-Shark-Protocol) | I built the equivalent of a signed receipt book for a software gateway. A reviewer can check a receipt's digital signature when tracing an action. | I built an Ed25519-signed execution ledger. Release v1.3.2 records 42 Lean theorems and 42 passing tests. |
| [SharkLang](https://github.com/reggaesharkk/sharklang-v2.4.2-release) | I built a language for writing rules such as “this action needs approval.” The program running the rule can check for that approval before letting the action proceed. | I released a policy compiler and runtime with a signed example and a Lean certificate. The Ubuntu ARM release passed all 70 tests. |
| [SharkLang Evidence Desk](https://github.com/reggaesharkk/sharklang-evidence-desk) | Before trying software someone sends me, I can inspect its ZIP like a packing list. I check the names and contents against the recorded file fingerprints without running the software. | I built a local auditor that checks archive paths, readability, file hashes and selected credential patterns without executing the contents. |
| [Reggae Shark Universe](https://github.com/reggaesharkk/Reggae-shark-universe-) | If a result changes next year, how do you find the version someone read today? I keep a dated map linking papers and claims to the code behind them. | I gathered the papers, pinned source revisions and dated milestones into one research archive so readers can follow a claim back to its record. |
| [Research profile and CV](https://github.com/reggaesharkk/reggaesharkk) | This page is the front door. I explain the question behind each project here so you can choose which experiment, proof or tool to explore. | I organized this overview around the questions behind my projects and linked each milestone to its public repository. |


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

[Open the integrated Colab notebook](https://colab.research.google.com/github/reggaesharkk/SharkByte/blob/main/notebooks/SharkByte-Colab-Integrated-Verification.ipynb) · [All SharkByte milestones and notebooks](https://github.com/reggaesharkk/SharkByte#verified-achievements--google-cloud-colab-and-local-systems) · [↑ Back to navigation](#navigate)

## Mathematics

<img src="assets/ring.svg" alt="" width="100%">

| Project | Mathematical milestone |
| --- | --- |
| [LRSC odd-ring spectral rank](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) | Proved that the channel-family rank equals the number of active reflection orbits under the stated masking conditions. A separate **99-site** certificate excludes every subset of ten or fewer channels and exhibits **11** that meet relative complex L₂ error 0.001 for the fixed instance. [Finite certificate](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/main/finite-benchmark/k001-certificate/CERTIFICATE.md) |
| [Dynamical sector · Appendix A](https://github.com/reggaesharkk/physics-v1-dynamical-sector) | Lean verifies the vector-field inequalities on **all six faces** of the 3D box used in the forward-invariance proof. Numerical return maps and Floquet calculations examine attraction for the reported parameters. The observer-to-horizon bridge remains open. |
| [Theory of Bounded Existence · Appendix B](https://github.com/reggaesharkk/theory-of-bounded-existence) | Extended the analysis to a **4D soft-wall ODE**. The release records **17 Lean boundary theorems**, an exact rational Hopf monotonicity result, and coexistence of a stable origin and a periodic orbit at zero drive in the specified model. |
| [Navier–Stokes bridge audit](https://github.com/reggaesharkk/navier-stokes-bridge-audit) | Published finite Fourier–Galerkin records for the same initial data across cutoffs **N = 11 through 18**. The M14 recurrence depends on imported bounds. M15 and the passage to continuum regularity remain open. [Evidence timeline](https://github.com/reggaesharkk/navier-stokes-bridge-audit/blob/main/notes/NAVIER_STOKES_EVIDENCE_TIMELINE_2026_11_04.md) |
| [Riemann bandwidth-one verification](https://github.com/reggaesharkk/riemann-bandwidth1-verification) | Proved a finite-dimensional discrete Loewner band-truncation theorem and certified finite-filter sign counterexamples. The **68.820273%** calculation is conditional. **79.627%** is a finite-model result. [Mathematical status](https://github.com/reggaesharkk/riemann-bandwidth1-verification#current-mathematical-status) |
| [Riemann frontier audit](https://github.com/reggaesharkk/riemann-bandwidth1-frontier-audit) | Preserved exact-arithmetic replays and selected Lean proofs for individual steps. The **A1294** root predicate, the **WP84** ordinary-prime aggregate, the strict **>79%** simple-zero bound and the Riemann Hypothesis remain open. |

### LRSC field and output certificates

On the 99-site benchmark at threshold 0.08, the post-stencil channel space has rank 41. Eleven channels suffice for output alone. S1 quantifies how that witness loses masked-field accuracy. S2 certifies an exact minimum of 25 channels for both errors at tolerance 0.001, including an independent exclusion of every smaller support. The separate industrial compression study closed with zero incremental primary savings. [Mathematical certificates and research record](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/pull/11)

**LRSC research consolidation — published 29 November 2026.** My [LRSC research archive](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/tree/917605a1ce5c60191fade07926ebf5dd8d7b5708) brings together the Windows and Ubuntu development history, exact rank 41 and finite output-only minimum 11 at the specified benchmark, the joint field/output minimum of 25 among 50 channels, and independent exclusion accounting for 499,744,650,202,436 subsets. The measured synthetic codec comparisons include 50 winning configurations and four highlighted savings from 12.24% to 67.55% against the smallest recorded passing alternatives. The separate industrial studies found zero incremental primary-gate curvature savings. These results remain scoped to their documented hypotheses and benchmarks. [Published research](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank) · [Compression evidence](https://github.com/reggaesharkk/lrsc-odd-ring-spectral-rank/blob/917605a1ce5c60191fade07926ebf5dd8d7b5708/compression/synthetic/wins.csv).

[↑ Back to navigation](#navigate)

## AI evaluation

<img src="assets/signals.svg" alt="" width="100%">

| Project | Experiment or audit |
| --- | --- |
| [Self-Referential Processing Design Lab](https://github.com/reggaesharkk/self-referential-processing-designlab) | Completed **4,000 simulated model fits** across 500 replicates. Under the prespecified calibration rule, Phase 7 retained the correlated M1 model for a future study. My v8.6.3 master lock remains paused. In the separate v9 local GPU study, I processed **686 of 1,040 model/item pairs** by 29 November 2026. Of these, 594 completed the pipeline, 73 were skipped and 19 failed closed. [Dated checkpoint ledger](https://github.com/reggaesharkk/self-referential-processing-designlab/blob/5dbc30aa46d1edc2d137c67393785fa021a4d136/research/v9_0_prospective/provenance_2026_11_26/run_count_summary.json) |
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
