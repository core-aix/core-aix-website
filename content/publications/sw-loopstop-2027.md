---
title: "Quality-Blind Detection of Settling in Agentic AI Loops"
slug: "sw-loopstop-2027"
url: "/papers/sw_loopstop2026.html"
date: 2027-04-26
publishDate: 2026-12-20
authors:
  - "Shiqiang Wang"
  - "Herbert Woisetschläger"
venue: "International Conference on Learning Representations (ICLR)"
venue_type: "conference"
pdf: "/papers/SW_LoopStop2026.pdf"
abstract: "In an agentic AI loop, a generator proposes a change, an evaluator accepts or rejects it, the accepted change is applied, and the cycle repeats. The loop usually cannot see the true quality of what it produces, so practitioners often give it a fixed budget of rounds. With this practice, the loop may continue running even after it has stopped improving, which wastes compute and may also end up with a worse quality than stopping earlier. In this paper, we propose a stopping algorithm that detects whether a loop has settled based on a quality-blind detector, which sees only the artifact and the evaluator’s accept or reject decision. We first show that no quality-blind detector can tell whether the quality is increasing or decreasing. It can at most tell how much the quality could still change. To measure that change, we hash any artifact into a sketch whose update is a round’s edit. On the path of sketches, a coherence metric measures the share of the recent updates’ magnitude that carries a net edit distance in the artifact. Once a loop has settled, its successive edits no longer change the artifact in a common direction. We approximate the value that the coherence takes at that point by a closed-form function. Our algorithm, named LoopStop, scores each change by its coherence relative to that value and accumulates the scores over the rounds that changed the artifact. A rejected round enters the sum as a change of magnitude zero, so that a loop whose evaluator has stopped accepting is covered by the same accumulation. Across multiple families of loops, we find that on average LoopStop achieves higher quality at fewer rounds than adaptive baselines and running to the budget."
---
