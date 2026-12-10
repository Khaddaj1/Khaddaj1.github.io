---
title: "Microstrip RF Network and Balanced Amplifier Front End"
order: 5
excerpt: "Designing microstrip RF circuits on FR4 in Keysight ADS: a one-input, four-output network with set phase relationships and band-splitting filters, and a balanced amplifier with a down-conversion stage.<br/><img src='/images/rf/amp-layout.png' width='420' alt='Balanced amplifier microstrip layout'>"
collection: portfolio
---

**EECE 482 (Applied RF Engineering), AUB · Fall 2025 · Instructor:** Dr. Youssef Tawk

Problem
======

Two-part course project on FR4 microstrip (ε_r = 4.2, tan δ = 0.02, h = 1.58 mm), designed and optimized in Keysight ADS, with layouts limited to 10 × 10 cm.

- **Part 1, "magic" network:** one input, four outputs. Outputs 1–2 must differ by 90° and outputs 3–4 by 180°, with insertion loss no worse than −8 dB and reflection at every port below −15 dB. Two outputs pass, and two reject, the lower or upper half of the operating band.
- **Part 2, "Smarty RF":** a broadband **balanced amplifier** (two 90° hybrids around a pair of transistor stages) with ≥ 12 dB gain over a 10% bandwidth and ≤ −10 dB input/output reflection, followed by a block that amplifies and translates the RF signal to IF or baseband with a clean output spectrum.

Approach
======

- Part 1: Wilkinson power division with hybrid couplers for the phase relationships, and coupled-line band-pass filters for the band split. We compared first- and second-order designs (maximally flat, Chebyshev, binomial) over 2.175–2.825 GHz and used ADS optimization on the filter blocks.
- Part 2: biased an RF transistor from the ADS library, matched it, and placed two identical stages between 90° hybrids so that reflections from the two stages cancel at the input and output.

Results
======

![Power-division network: S-parameters and output phases](/images/rf/network-results.png)
*Part 1, power-division network: return loss and transmission to each output (top), output phases (bottom).*

![Balanced amplifier layout](/images/rf/amp-layout.png)
*Part 2: balanced amplifier microstrip layout.*

![Balanced amplifier gain S21](/images/rf/amp-gain.png){: style="width:49%"} ![Balanced amplifier S11 and S22](/images/rf/amp-match.png){: style="width:49%"}
*Balanced amplifier. Across 1.9–2.1 GHz (10% around 2 GHz) the simulated gain is about 12–12.5 dB, with input and output reflection below −10 dB.*

{: .notice--warning}
**Please add:** your teammates, your part of the design, the final numbers you reported (center frequency, gain, IF), and the one-slide summaries if you want them linked.

Reflection
======

{: .notice--warning}
**Draft reflection: edit in your own words.**

RF design made trade-offs visible in a way control rarely does: every requirement is a curve, and improving one, such as filter selectivity, visibly costs another, such as insertion loss. ADS optimization helped only once the topology was right; when it wasn't, no amount of optimization met the spec. The balanced amplifier was also a clean example of designing *around* an imperfection instead of eliminating it: the hybrids don't make each stage better matched, they make the mismatches cancel.
