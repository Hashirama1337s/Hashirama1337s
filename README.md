# Moki & Julio

**An independent lab for certified computation in mathematics and physics: rigorous proofs, bounds with
replayable certificates, and finite steps checked in Lean.**
A magic trick hides how it is done; we hand over the deck. Every project ships its code and data, every
certified step comes with the programs and outputs to replay it, and most projects ship a prediction written down and hashed
before the decisive run. Failed tests stay on the page, and each repository says what was and was not shown.

<p align="center">
<a href="#user-content-puzzles-and-shapes"><img src="brand/door-puzzles.svg" width="200" height="84" alt="Puzzles and shapes: 4 projects"></a>
<a href="#user-content-chaos-you-can-prove"><img src="brand/door-chaos.svg" width="200" height="84" alt="Chaos you can prove: 3 projects"></a>
<a href="#user-content-gravity-and-black-holes"><img src="brand/door-gravity.svg" width="200" height="84" alt="Gravity and black holes: 11 projects"></a>
<a href="#user-content-numbers-and-ramanujan"><img src="brand/door-numbers.svg" width="200" height="84" alt="Numbers and Ramanujan: 5 projects"></a>
<br>
<a href="#user-content-quantum-systems-and-their-parts"><img src="brand/door-quantum.svg" width="200" height="84" alt="Quantum systems and their parts: 3 projects"></a>
<a href="#user-content-measuring-real-devices"><img src="brand/door-devices.svg" width="200" height="84" alt="Measuring real devices: 2 projects"></a>
<a href="#user-content-information-and-codes"><img src="brand/door-information.svg" width="200" height="84" alt="Information and codes: 4 projects"></a>
</p>

<p align="center"><sub>Seven doors, thirty-two projects. Click a door to jump to its projects.</sub></p>

**Website:** [hashirama1337s.github.io](https://hashirama1337s.github.io/) (every project on one page, with claims, status and DOIs) · Moki & Julio · text and data CC BY 4.0, code MIT, unless a repository says otherwise

## Selected results

Each line is one repository's headline claim, in its own status words. These seven have been through internal
referee rounds only; **none has yet been read by a human expert or passed peer review.**

| Result | Status | Archive |
|---|---|---|
| **The twin tunnel.** A dark-photon cloud around a spinning black hole leaks through two tunnels, not one: the second is weaker by the horizon's Hawking factor, the Boltzmann factor at the black hole's temperature (matched to 0.02%) and subtracts from the first, on both sides of the superradiant threshold (spin 0.9, two tested points). A blind second solver agrees, and the result converts to the physical growth and decay rate. [kerr-proca-twin-tunnel](https://github.com/Hashirama1337s/kerr-proca-twin-tunnel) | ![NUMERICAL](brand/chips/numerical.svg) high precision, not certified; 5 sealed tests HOLD, 2 FAILED, 1 VOID | [10.5281/zenodo.24983124](https://doi.org/10.5281/zenodo.24983124) |
| **Time-blind data and a quantum split's mirror image.** Like a dance film with no label saying which way to run it: data built from real numbers only cannot tell a quantum world's split into parts from its reversed twin, whose recipe $`W = \overline{B}B^{-1}`$ comes from the energy and the state alone; for two qubits and for generic three-qubit worlds, nothing else sneaks in. [time-blind-twin](https://github.com/Hashirama1337s/time-blind-twin) | ![PROVED](brand/chips/proved.svg) for two qubits and generic three-qubit worlds (the three-qubit step trusts Singular); the stray count $`2d(d-1)`$ is proved with multiplicity, the generic count conjectured | [10.5281/zenodo.24868500](https://doi.org/10.5281/zenodo.24868500) |
| **De Bruijn-Newman constant of an elliptic curve.** $`0 \le \Lambda \le 0.449938`$ for the L-function of the curve 11a (classical bound $`1/2`$); at our dated search floor, the first explicit bound below $`1/2`$ for any newform of weight 2 or more. [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve) | ![PROVED](brand/chips/proved.svg) | [10.5281/zenodo.24668062](https://doi.org/10.5281/zenodo.24668062) |
| **The Page instanton.** Page's 1978 Einstein metric on $`\mathbb{CP}^2\#\overline{\mathbb{CP}^2}`$ has exactly one negative transverse-traceless mode of $`\Delta_L-2\Lambda`$, all sectors counted; "at least one" was proved before, "exactly one" only computed. [certified-page-instanton](https://github.com/Hashirama1337s/certified-page-instanton) | ![PROVED](brand/chips/proved.svg) two certificates (the second covers the four hardest cells); finite arithmetic in Lean | [10.5281/zenodo.24638248](https://doi.org/10.5281/zenodo.24638248) |
| **The many-ball trapdoor (grabbag) channel.** With feedback and the worst starting bag, the two-ball bag carries $`0.54246 \le C \le 0.54249`$ bits per use; certified floors and ceilings for bags of 1 to 9 balls, each rung strictly below the last, and a proof that a bigger bag never carries more. [certified-grabbag-ladder](https://github.com/Hashirama1337s/certified-grabbag-ladder) | ![CERTIFIED](brand/chips/certified.svg) | [10.5281/zenodo.25467964](https://doi.org/10.5281/zenodo.25467964) |
| **Blackwell's trapdoor channel (1961).** $`0.5749319 \le C \le 0.5749683`$ bits per use, where the best proven interval we found in print was $`0.5 < C \le 0.5849625`$. [certified-trapdoor-channel](https://github.com/Hashirama1337s/certified-trapdoor-channel) | ![CERTIFIED](brand/chips/certified.svg) | [10.5281/zenodo.24443961](https://doi.org/10.5281/zenodo.24443961) |
| **Quartic surfaces with record numbers of conics.** Explicit equations for six smooth quartics with exactly 656, 664, 704, 736, 660 and 640 conics, every conic exact; the 656 surface is real with all its conics real, the most known on a real quartic. Existence and lattice data are Degtyarev's. [conic-records](https://github.com/Hashirama1337s/conic-records) | exact; counts proved by a lattice argument; the 656 surface's reality and intersections ![CERTIFIED](brand/chips/certified.svg) | [10.5281/zenodo.24413371](https://doi.org/10.5281/zenodo.24413371) |
| **Critical collapse of radiation.** The Evans-Coleman self-similar solution exists and has exactly one growing spherical mode (analytic through the sonic point), with critical exponent $`\gamma \in [0.3558019224 \pm 6.97\times 10^{-11}]`$. [certified-evans-coleman](https://github.com/Hashirama1337s/certified-evans-coleman) | ![PROVED](brand/chips/proved.svg) | [10.5281/zenodo.24303877](https://doi.org/10.5281/zenodo.24303877) |

## In plain words

We do computational research: proofs a computer can check, very precise calculations with guaranteed error bars, and
measurements of real devices. **The idea in one picture:** a kitchen where every dish arrives with its recipe, the
shopping list, and a note on what burned. **Where the picture breaks:** tasting a dish is not proving it. Some results
here are proofs that an independent checker program verifies; others are numerical, simulated or measured on one
device. Each repository says which, claim by claim.

## How we work

- **Certificates.** Certified steps use exact rational arithmetic or interval (ball) arithmetic with outward
  rounding. Each ships a certificate, a checker, the commands and the expected output, so anyone can replay it.
- **Sealed predictions.** Before a decisive run, the prediction and its pass/fail bar are written down and hashed. The
  run is scored against that bar afterwards without moving it.
- **Blind replication.** In most recent projects, headline numbers are recomputed by a separately briefed seat that
  works from the specification and does not see the first code or the prediction. Where a blind seat saw more, or a
  step was not replicated, the repository says so.
- **Hostile referees.** In most recent projects, releases go through adversarial referee rounds by seats briefed to
  find errors, and the fixes are applied before release. This is not peer review.
- **Lean.** Where a step reduces to a finite statement about numbers, it is checked in Lean 4 with Mathlib. Coverage is
  partial, and each repository lists what Lean checked.
- **Failures on the record.** Failed and void tests stay on every scorecard, marked FAILED or VOID; corrections and
  errata are published in the open.

## What we do not claim

- **No human expert has checked this work yet.** Review so far is by internal AI referee seats and independent checker
  programs, not by human peer review. For some proofs (ramanujan-septic-galois and both de Bruijn-Newman repositories) the repository says
  so in its first line. An expert reading is the real bar, and [here is how to give one](https://hashirama1337s.github.io/for-human-reviewers/): four 30-minute checks, and how a review is noticed and credited.
- "We found no earlier ..." is a search floor (a dated search of named sources), not a clearance.
- Certified steps trust their arithmetic library; some also assume correctly rounded IEEE 754 floating point,
  and some are conditional on cited results. Each repository names its assumptions.
- A bound is a bound: the channel windows do not say where a capacity lies inside them, and a ceiling is not a capacity.
- Records can fall: circle-packing lists every packing others have since beaten or tied.
- The Wi-Fi cell is a simulation study; the Kinect results are one unit, one operator.

**Limits of individual projects.**

- debruijn-newman-elliptic-curve bears on neither the Birch and Swinnerton-Dyer conjecture nor the Riemann hypothesis;
  the gain over $`1/2`$ is modest. Its novelty rests on a dated search floor (arXiv to 2026-11-04, Zenodo to 2026-11-29).
- certified-page-instanton: the second, independent certificate covers the four hardest cells; the tail and the other
  low cells rest on the first program and a referee's re-derivation. It is not the first certified "exactly one
  unstable mode" proof in gravity (credited). The completeness of its 16 exact eigentensors is a numerical count.
- certified-trapdoor-channel and exact-channel-ceilings claim nothing about where a capacity lies inside its window or
  about optimality; the algebraicity theorem of exact-channel-ceilings is a proof draft with one internal referee round.
- conic-records credits the surfaces' existence, lattices, configurations and bounds to Degtyarev and the families to
  their published authors; its own part is the equations, the exact conics and counts, and the Goursat map. Two
  identifications (664 by invariants, 656 on a numerical Gram) are not explicit lattice isometries, and the completeness
  of the eight-curve map is argued.
- y56-atlas credits the surface, its 56-line count, its 32 symmetries and its conic count to their published authors;
  its own part is the family through Y56. The 56-line bound is not Lean-checked (it rests on computer algebra), the conic
  count uses one cited lattice number, and a few steps are argued in words.
- certified-dark-core proves linear (spectral) stability only, along one certified continuous family of states
  (locally unique, not globally); the edges are brackets 0.002 wide; nonlinear or orbital stability is not claimed.
- certified-quantum-ball assumes a Hadamard quantum state respecting self-similarity, whose existence is not proved; it
  computes only the state-independent part of the quantum push; the direction of the black-hole threshold shift is a
  conjecture; its conservation-width bar failed and is reported as failed.
- certified-page-time covers Page's model (a non-rotating black hole emitting photons and gravitons into empty space)
  and makes no claim about how the information paradox is resolved; its proofs are refereed internally, not
  machine-checked.
- certified-evans-coleman counts round (spherical) disturbances only, analytic through the sonic point; local
  uniqueness, nonlinear stability and the black-hole mass law are not claimed; the solution and its numbers were first
  computed numerically in 1994-1996 (credited).
- certified-bowen-york-spin concerns one family of computer-built black-hole data (conformally flat Bowen-York), not
  astrophysical black holes; it trusts ball arithmetic, cites standard facts listed in its paper, and credits Dain and
  Gabach Clement for the monotonicity it records.
- time-blind-twin: the three-qubit theorem trusts the computer algebra system Singular (1 of its 168 charts was
  re-implemented independently) and holds outside an exceptional set of worlds it does not describe. The stray count
  $`2d(d-1)`$ is proved with multiplicity only; that it is the generic count is a conjecture with exact evidence at
  d = 3 to 6. Lean checks six short identities, not the theorems. Two qutrits are open.
- kerr-proca-twin-tunnel is a high-precision measurement, not certified: one spin (a = 0.9), one mode (S = +1, fundamental),
  m from 6 to 128, and no proof of the law (it rests on one named assumption in a WKB derivation). The law is tested at
  detunings of plus and minus 1/50 only; the exact-threshold test failed, and one sealed test was void (scorer bug). For the
  scalar cloud the two-term form is already known (Eperon, Ganchev and Santos); what is new is the vector cloud.
- certified-chen-lebrun-weber is conditional on the results it cites (listed in its paper), one of them a preprint.
- certified-kummer-k3 is conditional on a floating-point rounding assumption and on standard facts it cites; it is not
  the first certified K3 metric (that is the Fermat quartic) and not the first explicit gluing bound (a hand-proved one
  exists on a Calabi-Yau threefold). Its paper credits both.

## Recent releases

- **certified-grabbag-ladder** v1.0 (December 2026). The trapdoor channel with a bag of M balls: certified capacity
  windows for 1 to 9 balls with and without feedback, a short exact proof that a bigger bag never carries more, and the
  exact zero-error feedback capacity for every bag size; thirteen sealed tests, eight HOLD and five FAILED, all kept.
- **kerr-proca-twin-tunnel** v1.0 (December 2026). How fast a dark-photon cloud leaks into a spinning black hole, or grows
  from it, is one tunnelling factor minus a weaker one, spaced by the hole's Boltzmann factor; measured at high precision
  (not certified) and checked by a blind second solver; five sealed tests HOLD, two FAILED and one VOID, all kept.
- **time-blind-twin** v1.0 (December 2026). A dance film with no label for which way it runs: real-number
  ("time-blind") probes of a quantum world miss its reversed twin and, for two qubits and generic three-qubit worlds,
  nothing else; five sealed tests, three HOLD and two FAILED, kept. Whether the same holds for two qutrits is open, and a sealed test of it is running.
- **debruijn-newman-elliptic-curve** v1.0 (November 2026). The degree-two method ported to weight 2; six sealed tests,
  all HOLD (two under sealed amendments).
- **certified-page-instanton** v1.0 (November 2026). Also identifies two coefficient slips in a published master
  equation and gives exact eigentensors built from Killing fields; twenty sealed tests, eleven FAILED and kept.
- **exact-channel-ceilings** v1.1 (November 2026). Adds a rule for the degree of each exact ceiling, whose degree-80
  prediction held under a sealed amendment, and a degree formula for the dicode erasure channel at every rational
  erasure rate (irreducibility proved; that it gives the optimum's field is a proof draft).

## The map of the lab

Pick the door that draws you. Each line is one project's plain hook; the repository climbs from there.

### Puzzles and shapes

- [**conic-records**](https://github.com/Hashirama1337s/conic-records) - Equations for six record surfaces, most of them
  known before only from lattice data, including a real quartic carrying 656 real conics. Every conic exact, every count proved.
- [**y56-atlas**](https://github.com/Hashirama1337s/y56-atlas) - The one quartic surface with the most real straight
  lines, 56, written out exactly. Turn one dial in its equation and 16 lines vanish at once: they exist only where
  $`2s^4 = 81`$. 524 Lean-checked theorems and a [3-D viewer](https://hashirama1337s.github.io/y56-atlas/viewer/).
- [**szilassi-12**](https://github.com/Hashirama1337s/szilassi-12) - Szilassi's polyhedron is a ring of seven hexagons
  in which every face touches every other. Such a ring (without "overarching" faces) always has exactly one un-dented
  face, and the next possible solid of this kind, with twelve faces, cannot have any symmetry. Proof files an
  independent checker reads.
- [**moki-julio-circle-packing**](https://github.com/Hashirama1337s/moki-julio-circle-packing) - 6,071 record packings
  of equal circles, spheres and higher-dimensional balls, each verified by two independent exact checkers; others have
  since beaten or tied 2,008 of them, and 4,063 were still best known on 2026-10-18.

### Chaos you can prove

- [**ueda-chaos**](https://github.com/Hashirama1337s/ueda-chaos) - Ueda's forced oscillator,
  $`\ddot x + 0.05\dot x + x^3 = 7.5\cos t`$, called chaotic for decades on the strength of simulations, proved to have
  chaotic motions with two independently written rigorous checkers.
- [**rikitake-chaos**](https://github.com/Hashirama1337s/rikitake-chaos) - Rikitake's 1958 two-disc dynamo, a model of
  a planet's magnetic field flipping, proved chaotic at three parameter settings.
- [**laser-chaos**](https://github.com/Hashirama1337s/laser-chaos) - The CO2-laser chaos model provably contains a
  chaotic set, yet long simulations at the same settings settle into a rhythm that repeats every 16 modulation periods
  (the rhythm is numerical, not proved).

### Gravity and black holes

- [**kerr-proca-twin-tunnel**](https://github.com/Hashirama1337s/kerr-proca-twin-tunnel) - A spinning black hole can hold a cloud of a hypothetical light particle, a "dark
  photon", the way an atom holds an electron, and the cloud leaks into the hole or grows from it. For a large cloud the
  rate is one tunnelling factor minus a second, weaker one, spaced by the hole's Boltzmann factor, and the formula runs
  straight through the point where the leak changes sign. Measured at high precision, not certified; no proof.
- [**certified-page-instanton**](https://github.com/Hashirama1337s/certified-page-instanton) - Page's 1978 instanton
  has exactly one unstable direction, proved with replayable certificates, the hardest cells twice; plus exact eigentensors built from symmetries.
- [**certified-dark-core**](https://github.com/Hashirama1337s/certified-dark-core) - Linear stability of the one-node
  Gross-Pitaevskii-Poisson state (a hollow-shell dark-matter core) along one certified family of states, for every
  central amplitude in [1.597, 1.983], with
  certified growing modes at 1.595 and 1.985.
- [**certified-quantum-ball**](https://github.com/Hashirama1337s/certified-quantum-ball) - The certified one-loop quantum
  source on the Evans-Coleman critical solution and the sign of its push on the peak compactness:
  $`\Psi_2 = 3.4616358037141656915 \pm 3.02\times 10^{-12}`$, toward trapping (conditional on a self-similar quantum state).
- [**certified-page-time**](https://github.com/Hashirama1337s/certified-page-time) - Page's model of black-hole
  evaporation: entropy ratio $`\beta = 1.4846916919 \pm 7.81\times 10^{-11}`$ and Page time
  $`0.5381024532 \pm 8.99\times 10^{-11}`$ of the hole's life, both certified.
- [**certified-evans-coleman**](https://github.com/Hashirama1337s/certified-evans-coleman) - The critical solution of
  radiation collapse exists and has exactly one growing spherical mode, with
  $`\gamma \in [0.3558019224 \pm 6.97\times 10^{-11}]`$.
- [**certified-bowen-york-spin**](https://github.com/Hashirama1337s/certified-bowen-york-spin) - The spin ceiling of
  Bowen-York black-hole data, $`J/M^2`$ in [0.9282004538, 0.9282004687], and the limiting throat's spin to about 11
  digits; plus hand proofs that the mass is convex in the bare mass and that the limiting throat has no horizon.
- [**certified-kummer-k3**](https://github.com/Hashirama1337s/certified-kummer-k3) - The Ricci-flat metric on one
  Kummer K3 surface pinned against an explicit glued metric for every bubble size up to 0.03: closeness $`d \le 0.002851`$
  at size 0.01 and $`d \le 0.121974`$ at 0.03, the true metric lying between $`(1+d)^{-1}`$ and $`(1-d)^{-1}`$ times the
  glued one (conditional on a floating-point assumption and cited standard facts).
- [**certified-chen-lebrun-weber**](https://github.com/Hashirama1337s/certified-chen-lebrun-weber) - An Einstein metric
  known since 2008 only as an existence theorem, now located: an explicit approximation and a proof that the true metric
  lies within about 5.5 parts in 100 million of it (conditional on cited results).
- [**large-d-gregory-laflamme**](https://github.com/Hashirama1337s/large-d-gregory-laflamme) - The large-dimension series
  for when a black string starts to break apart, pushed from five exact terms to thirteen; resummed with 38 numerical
  terms, it predicted a holographic plasma's screening mass to about 9 and 15 digits at two untuned dimensions.
- [**airy-edge-hydrodynamics**](https://github.com/Hashirama1337s/airy-edge-hydrodynamics) - Where the fluid description
  of a holographic plasma stops working, followed from 3 to 32768 dimensions: it approaches a fixed point as one over the
  cube root of the dimension, with an Airy-function coefficient (formal, no error bounds; the forward test was not
  strictly blind).

### Numbers and Ramanujan

- [**debruijn-newman-delta-powers**](https://github.com/Hashirama1337s/debruijn-newman-delta-powers) - Ramanujan's
  Delta builds a ladder of L-functions, one for each power m. Every rung from m = 2 to 20000 has heat dial below
  2 log2(m)/m, down to below 0.0014 at m = 20000, where 1950 gave 1/2. Proved, every constant certified under rules
  sealed before the runs.
- [**debruijn-newman-every-newform**](https://github.com/Hashirama1337s/debruijn-newman-every-newform) - One heat-flow
  bound for every holomorphic newform of trivial character: 0.4921 where 1950 gave 1/2, 0.4817 for every elliptic
  curve and 0.49201 for Ramanujan's Delta. Proved, every constant certified under rules sealed before the run.
- [**ramanujan-septic-galois**](https://github.com/Hashirama1337s/ramanujan-septic-galois) - Ramanujan left three
  pieces of a formula blank on page 206 of his lost notebook; Rebák filled them in in 2023. We found the pieces at the
  primes 11 and 13, computed them for every prime below 100, and proved most of the rules that govern them.
- [**debruijn-newman-degree-two**](https://github.com/Hashirama1337s/debruijn-newman-degree-two) - The de Bruijn-Newman
  constant of an L-function, bounded by 0.449938 for the modular form $`\eta(z)\eta(23z)`$, where classical theory
  gives 1/2; we found no earlier bound below 1/2 in degree 2. Nothing here bears on the Riemann hypothesis.
- [**debruijn-newman-elliptic-curve**](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve) - The same
  constant for the elliptic curve of conductor 11, bounded by 0.449938; at our dated search floor, the first explicit bound
  for any newform of weight 2 or more. It bears on neither BSD nor the Riemann hypothesis.

### Quantum systems and their parts

- [**moment-map-local-maxima**](https://github.com/Hashirama1337s/moment-map-local-maxima) - Which ways of splitting a
  quantum system into parts are stable (locally least-interacting)? For a simple spectrum, an exact classification with complete
  proofs, which explains class counts McConnell and Jennings had computed numerically; degenerate spectra stay open.
- [**time-blind-twin**](https://github.com/Hashirama1337s/time-blind-twin) - Hand someone a film of a dance with no
  label saying which way to run it: they can work out the dancers and the partners, but never which way the film runs.
  Real-number ("time-blind") data on a quantum world have the same blind spot, a reversed twin of its split into parts
  with an explicit recipe, and we proved nothing else sneaks in: for two qubits, and for almost every
  three-qubit world.
- [**certified-qubit-peel**](https://github.com/Hashirama1337s/certified-qubit-peel) - A published qubit-building search,
  re-run with its authors' own notebook against certified best splits: 2 to 3.4 times the best on the four largest
  splits, the best on the six smaller ones, and its headline result (a leftover interaction of about 2.9 percent) holds.

### Information and codes

- [**certified-grabbag-ladder**](https://github.com/Hashirama1337s/certified-grabbag-ladder) - The same ball box with a bag of M balls. For bags of 1 to
  9 balls, certified floors and ceilings with and without feedback, each rung strictly below the last; for every size,
  a proof that a bigger bag never does better; with feedback and zero errors, the exact answer for every bag size.
- [**exact-channel-ceilings**](https://github.com/Hashirama1337s/exact-channel-ceilings) - For five channels with
  memory at rational noise levels, 2 to the minus each standard computed ceiling is an exact algebraic number (a proof draft). Also: 29 exact
  ceilings with replayable certificates, a certified Ising window, one plateau where a longer memory buys nothing, and a
  rule for their degrees.
- [**certified-memory-channels**](https://github.com/Hashirama1337s/certified-memory-channels) - Three classic channels
  that remember your last symbol, each at five noise levels: certified floors and ceilings on their capacity, some
  windows narrower than a trillionth of a bit.
- [**certified-trapdoor-channel**](https://github.com/Hashirama1337s/certified-trapdoor-channel) - Drop a ball into a
  box that holds one, and one of the two falls out at random. Blackwell's 1961 question of how much can be said that way,
  now pinned to $`0.5749319 \le C \le 0.5749683`$ bits per drop, both ends re-checked by independent programs.

### Measuring real devices

- [**kinect-v1-depth-levels**](https://github.com/Hashirama1337s/kinect-v1-depth-levels) - Our Xbox 360 Kinect cannot
  report just any distance: between 1 and 4 metres it has exactly 259 possible answers, all on one published table. Also
  three kinds of noisy pixel, warm-up drift, and a map of what the hardware can and cannot do.
- [**moki-julio-wifi-ris-cell**](https://github.com/Hashirama1337s/moki-julio-wifi-ris-cell) - A "smart mirror" cell
  for Wi-Fi, 15 mm across, whose single 1-bit state serves 2.4 GHz and the full 5.15-7.125 GHz span within a 2 dB loss
  budget at every simulated angle but one; the strict phase target is met only in part. Simulation only.

## How to read any of our repositories

```mermaid
flowchart LR
  A[In plain words<br/>top of the README] --> B[The paper or note<br/>exact claims]
  B --> C[Scorecard<br/>HOLD / FAILED / VOID]
  C --> D[REPRODUCE<br/>re-run it yourself]
```

The status words mean the same thing everywhere.

| Claims | Meaning |
|---|---|
| ![PROVED](brand/chips/proved.svg) | a written proof; the repository says which steps a checker or Lean verified |
| ![CERTIFIED](brand/chips/certified.svg) | a bound or exact value produced by rigorous arithmetic, with a certificate a separate program replays |
| ![CONDITIONAL](brand/chips/conditional.svg) | proved, but resting on named assumptions or cited results |
| ![NUMERICAL](brand/chips/numerical.svg) | computed carefully, not proved |
| ![OPEN](brand/chips/open.svg) | asked, not answered |

| Sealed tests | Meaning |
|---|---|
| ![HOLD](brand/chips/hold.svg) | passed a bar written before the data (older pages print HOLDS) |
| ![FAILED](brand/chips/failed.svg) | did not pass, and stays on the page |
| ![VOID](brand/chips/void.svg) ![NO VERDICT](brand/chips/no-verdict.svg) | the test could not decide |
| ![RETRACTED](brand/chips/retracted.svg) | we withdrew it, and say why |

## Where to start

| If you want to... | Start here |
|---|---|
| replay a winding-number proof for an elliptic curve's heat-flowed L-function | [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve) (Python with gmpy2, mpmath, python-flint; about 5 minutes) |
| replay the count of unstable directions of the Page instanton | [certified-page-instanton](https://github.com/Hashirama1337s/certified-page-instanton) (Python with python-flint, sympy, numpy, mpmath; minutes per certificate) |
| replay exact ceilings of channels with memory | [exact-channel-ceilings](https://github.com/Hashirama1337s/exact-channel-ceilings) (Python with python-flint, mpmath; seconds per certificate) |
| re-check certified capacity windows | [certified-trapdoor-channel](https://github.com/Hashirama1337s/certified-trapdoor-channel) (ceiling in under a second, full floor about 25 minutes), [certified-memory-channels](https://github.com/Hashirama1337s/certified-memory-channels) (seconds to a minute) |
| check equations and exact conic counts of record quartic surfaces | [conic-records](https://github.com/Hashirama1337s/conic-records) (PARI/GP, Singular, msolve, python-flint) |
| check every line, conic and symmetry of the 56-line surface, or spin it in 3-D | [y56-atlas](https://github.com/Hashirama1337s/y56-atlas) (Python + sympy, about 2 minutes; Lean 4 + Mathlib for the 524 theorems) |
| re-check the three-qubit mirror-image theorem or its exact stray counts | [time-blind-twin](https://github.com/Hashirama1337s/time-blind-twin) (Python; Singular for the three-qubit charts; Lean 4 + Mathlib for six short identities) |
| re-run a certified computation in general relativity | [certified-evans-coleman](https://github.com/Hashirama1337s/certified-evans-coleman), [certified-bowen-york-spin](https://github.com/Hashirama1337s/certified-bowen-york-spin), [certified-dark-core](https://github.com/Hashirama1337s/certified-dark-core), [certified-quantum-ball](https://github.com/Hashirama1337s/certified-quantum-ball), [certified-page-time](https://github.com/Hashirama1337s/certified-page-time) (Python + python-flint; quick tiers in minutes, full replays up to about 7 hours) |
| check a certified Einstein or Calabi-Yau metric bound | [certified-chen-lebrun-weber](https://github.com/Hashirama1337s/certified-chen-lebrun-weber) (final check in seconds), [certified-kummer-k3](https://github.com/Hashirama1337s/certified-kummer-k3) (full chain about an hour) |
| check a certified proof of chaos or of a polyhedron theorem | [ueda-chaos](https://github.com/Hashirama1337s/ueda-chaos), [rikitake-chaos](https://github.com/Hashirama1337s/rikitake-chaos), [laser-chaos](https://github.com/Hashirama1337s/laser-chaos), [szilassi-12](https://github.com/Hashirama1337s/szilassi-12) |
| use record packings and their exact certificates | [moki-julio-circle-packing](https://github.com/Hashirama1337s/moki-julio-circle-packing) |
| compute a screening mass of the AdS black brane at your own d | [large-d-gregory-laflamme](https://github.com/Hashirama1337s/large-d-gregory-laflamme) (Python + mpmath, seconds) |
| test your own Kinect, or check its depth table without one | [kinect-v1-depth-levels](https://github.com/Hashirama1337s/kinect-v1-depth-levels) |
| read a structured index of every project (for search tools and AI assistants) | [llms.txt](llms.txt) |

Each repository lists its exact commands and expected outputs, and each carries a DOI so you can cite the version you
used.

## Words you will meet

- **Computer-assisted proof** - a proof in which a computer does an exhaustive search or rigorously bounded arithmetic
  that anyone can re-run.
- **Interval (ball) arithmetic** - arithmetic in which every number carries a guaranteed error radius and every rounding
  goes outward, so the outputs are proved bounds.
- **Certificate** - a file that lets a checker confirm a result without redoing the search.
- **Independent checker** - a second, separately written program that verifies the same proof or certificate.
- **Lean** - a proof assistant whose small kernel checks every step of a formal proof.
- **Sealed test** - a prediction and pass bar hashed before the data exist.
- **Blind seat** - a separately briefed computation that cannot see the prediction it is scoring.
- **Proof draft** - a written proof that has had internal referee rounds but is not yet settled.
- **Search floor** - the dated list of sources we searched before saying something looked new.
- **DOI** - a permanent link to an archived, citable version.

## All projects

Newest first. Text and data are CC BY 4.0 and code is MIT unless a repository says otherwise.

| Project | Door | Archive |
|---|---|---|
| [certified-grabbag-ladder](https://github.com/Hashirama1337s/certified-grabbag-ladder) | Information and codes | [doi:10.5281/zenodo.25467964](https://doi.org/10.5281/zenodo.25467964) |
| [debruijn-newman-delta-powers](https://github.com/Hashirama1337s/debruijn-newman-delta-powers) | Numbers and Ramanujan | [doi:10.5281/zenodo.25332220](https://doi.org/10.5281/zenodo.25332220) |
| [debruijn-newman-every-newform](https://github.com/Hashirama1337s/debruijn-newman-every-newform) | Numbers and Ramanujan | [doi:10.5281/zenodo.25314965](https://doi.org/10.5281/zenodo.25314965) |
| [kerr-proca-twin-tunnel](https://github.com/Hashirama1337s/kerr-proca-twin-tunnel) | Gravity and black holes | [doi:10.5281/zenodo.24983124](https://doi.org/10.5281/zenodo.24983124) |
| [time-blind-twin](https://github.com/Hashirama1337s/time-blind-twin) | Quantum systems and their parts | [doi:10.5281/zenodo.24868500](https://doi.org/10.5281/zenodo.24868500) |
| [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve) | Numbers and Ramanujan | [doi:10.5281/zenodo.24668062](https://doi.org/10.5281/zenodo.24668062) |
| [certified-page-instanton](https://github.com/Hashirama1337s/certified-page-instanton) | Gravity and black holes | [doi:10.5281/zenodo.24638248](https://doi.org/10.5281/zenodo.24638248) |
| [exact-channel-ceilings](https://github.com/Hashirama1337s/exact-channel-ceilings) | Information and codes | [doi:10.5281/zenodo.24619820](https://doi.org/10.5281/zenodo.24619820) |
| [certified-memory-channels](https://github.com/Hashirama1337s/certified-memory-channels) | Information and codes | [doi:10.5281/zenodo.24472620](https://doi.org/10.5281/zenodo.24472620) |
| [certified-trapdoor-channel](https://github.com/Hashirama1337s/certified-trapdoor-channel) | Information and codes | [doi:10.5281/zenodo.24443961](https://doi.org/10.5281/zenodo.24443961) |
| [conic-records](https://github.com/Hashirama1337s/conic-records) | Puzzles and shapes | [doi:10.5281/zenodo.24413371](https://doi.org/10.5281/zenodo.24413371) |
| [y56-atlas](https://github.com/Hashirama1337s/y56-atlas) | Puzzles and shapes | [doi:10.5281/zenodo.24406738](https://doi.org/10.5281/zenodo.24406738) |
| [certified-dark-core](https://github.com/Hashirama1337s/certified-dark-core) | Gravity and black holes | [doi:10.5281/zenodo.24359032](https://doi.org/10.5281/zenodo.24359032) |
| [certified-quantum-ball](https://github.com/Hashirama1337s/certified-quantum-ball) | Gravity and black holes | [doi:10.5281/zenodo.24341256](https://doi.org/10.5281/zenodo.24341256) |
| [certified-page-time](https://github.com/Hashirama1337s/certified-page-time) | Gravity and black holes | [doi:10.5281/zenodo.24327159](https://doi.org/10.5281/zenodo.24327159) |
| [certified-evans-coleman](https://github.com/Hashirama1337s/certified-evans-coleman) | Gravity and black holes | [doi:10.5281/zenodo.24303877](https://doi.org/10.5281/zenodo.24303877) |
| [certified-bowen-york-spin](https://github.com/Hashirama1337s/certified-bowen-york-spin) | Gravity and black holes | [doi:10.5281/zenodo.24233955](https://doi.org/10.5281/zenodo.24233955) |
| [certified-kummer-k3](https://github.com/Hashirama1337s/certified-kummer-k3) | Gravity and black holes | [doi:10.5281/zenodo.24216647](https://doi.org/10.5281/zenodo.24216647) |
| [certified-chen-lebrun-weber](https://github.com/Hashirama1337s/certified-chen-lebrun-weber) | Gravity and black holes | [doi:10.5281/zenodo.24188065](https://doi.org/10.5281/zenodo.24188065) |
| [airy-edge-hydrodynamics](https://github.com/Hashirama1337s/airy-edge-hydrodynamics) | Gravity and black holes | [doi:10.5281/zenodo.23942230](https://doi.org/10.5281/zenodo.23942230) |
| [large-d-gregory-laflamme](https://github.com/Hashirama1337s/large-d-gregory-laflamme) | Gravity and black holes | [doi:10.5281/zenodo.23940227](https://doi.org/10.5281/zenodo.23940227) |
| [debruijn-newman-degree-two](https://github.com/Hashirama1337s/debruijn-newman-degree-two) | Numbers and Ramanujan | [doi:10.5281/zenodo.23794431](https://doi.org/10.5281/zenodo.23794431) |
| [ramanujan-septic-galois](https://github.com/Hashirama1337s/ramanujan-septic-galois) | Numbers and Ramanujan | [doi:10.5281/zenodo.23790015](https://doi.org/10.5281/zenodo.23790015) |
| [laser-chaos](https://github.com/Hashirama1337s/laser-chaos) | Chaos you can prove | [doi:10.5281/zenodo.23422901](https://doi.org/10.5281/zenodo.23422901) |
| [certified-qubit-peel](https://github.com/Hashirama1337s/certified-qubit-peel) | Quantum systems and their parts | [doi:10.5281/zenodo.23293218](https://doi.org/10.5281/zenodo.23293218) |
| [moment-map-local-maxima](https://github.com/Hashirama1337s/moment-map-local-maxima) | Quantum systems and their parts | [doi:10.5281/zenodo.23275890](https://doi.org/10.5281/zenodo.23275890) |
| [ueda-chaos](https://github.com/Hashirama1337s/ueda-chaos) | Chaos you can prove | [doi:10.5281/zenodo.23172757](https://doi.org/10.5281/zenodo.23172757) |
| [moki-julio-wifi-ris-cell](https://github.com/Hashirama1337s/moki-julio-wifi-ris-cell) | Measuring real devices | [doi:10.5281/zenodo.23165406](https://doi.org/10.5281/zenodo.23165406) |
| [rikitake-chaos](https://github.com/Hashirama1337s/rikitake-chaos) | Chaos you can prove | [doi:10.5281/zenodo.23041182](https://doi.org/10.5281/zenodo.23041182) |
| [szilassi-12](https://github.com/Hashirama1337s/szilassi-12) | Puzzles and shapes | [doi:10.5281/zenodo.23003257](https://doi.org/10.5281/zenodo.23003257) |
| [moki-julio-circle-packing](https://github.com/Hashirama1337s/moki-julio-circle-packing) | Puzzles and shapes | [doi:10.5281/zenodo.22981305](https://doi.org/10.5281/zenodo.22981305) |
| [kinect-v1-depth-levels](https://github.com/Hashirama1337s/kinect-v1-depth-levels) | Measuring real devices | [doi:10.5281/zenodo.22984914](https://doi.org/10.5281/zenodo.22984914) |

---

*Prepared with AI assistance; what was checked, and by what, is stated above and in each repository.*
