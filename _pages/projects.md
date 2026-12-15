---
layout: page
title: Research
headline: How machines acquire, discover, and verify knowledge
permalink: /projects/
description:
nav: true
nav_order: 2
nav_title_zh: 研究方向
permalink_zh: /projects_zh/
lang: en
lang_alternate: /projects_zh/
---

<div class="research-columns">
  <div class="research-column">
    <p>In 2017, I asked a question at the end of an optimization run. We had a circuit that worked. How good was it, given how few designs we had tried?</p>
    <p>Today I ask a question about the beginning of that run. <strong>If a machine writes the optimizer itself, what would convince us that it has found a new idea?</strong></p>
    <p>I work on analog circuits and optimization algorithms. In both, a machine has to decide which differences matter. Two layouts can look quite different and preserve the same electrical relationship. Two algorithms can trace exactly the same path on a large family of problems and part ways on the next one.</p>

    <h2>Acquisition · What should a machine keep from an example?</h2>
    <p>Imagine a row of eight identical device units, split between two branches of an amplifier. Both branches have the same center. If a device property varies linearly across the row, their average values match. Now add a quadratic term. Some arrangements still match. Others do not.</p>
    <p>A machine could memorize all eight positions. I want it to extract a more useful statement. Equal centers cancel a linear gradient under equal weighting. That statement tells us which changes we can make, when the rule is useful, and what to measure on a new layout.</p>
    <p>In my work on analog design, I study how machines can extract such relationships from reference designs and reuse them when device dimensions or fabrication processes change. <a href="{{ '/assets/clay/index.html' | relative_url }}">Clay</a> gives design intent an executable form. A compiler turns declarations into a layout. We can then check each requirement against it.</p>
    <p>With collaborators, I have also studied <a href="{{ '/publications/#evdmarl' | relative_url }}">circuit adaptation under new operating conditions</a> and <a href="{{ '/publications/#APPLE' | relative_url }}">how processor configurations affect performance, power and area</a>. These problems share a practical test. Change one condition and ask which parts of the explanation still hold.</p>

    <h2>Discovery · Can a machine propose a better rule?</h2>
    <p>When simulating a circuit is expensive, the algorithm decides how to spend a scarce resource. My work on <a href="{{ '/publications/#zhao2024exploring' | relative_url }}">Voronoi graph traversal</a> explored search spaces with up to a</p>
  </div>

  <div class="research-column">
    <p>thousand dimensions. In <a href="{{ '/publications/#mario' | relative_url }}">MARIO</a>, several optimizers share observations and computational resources.</p>
    <p>Those projects gave us a choice among search strategies. I am now interested in making the update rule itself an object of search. A machine might change how it combines past iterates, where it queries a gradient, or how it uses the result.</p>
    <p>The hard part starts when it returns a formula. Renaming a variable can make an old algorithm look unfamiliar. Testing on too narrow a family can hide a real difference. In <a href="#two-step-example">this two-step example</a>, two updates produce identical iterates for every quadratic objective from the same initial state. A smooth, strongly convex example separates them on the second step.</p>
    <p id="two-step-example">Can AI use counterexamples to refine a candidate and produce a guarantee that a proof assistant can check? I study this question under explicit assumptions about the problem class, initial state and cost of information.</p>

    <h2>Verification · What exactly has been established?</h2>
    <p>I can measure the distance between two centroids, check fabrication rules and compare connectivity against a schematic. To check gain and bandwidth, I also need an electrical evaluation that accounts for layout parasitics.</p>
    <p>One counterexample can refute a universal claim about an algorithm. A convergence guarantee requires a theorem. A proof assistant can check the proof. We still have to ensure that the theorem captures the algorithm, costs and comparison we care about.</p>
    <p>This thread runs from my <a href="{{ '/publications/#bi2017optimization' | relative_url }}">early work on solution quality</a> to collaborative work on <a href="{{ '/publications/#li2024analoggym' | relative_url }}">AnalogGym</a>, a shared suite for evaluating circuit optimizers. It also shapes the question I ask about machine discovery today.</p>
    <p><strong>What could another researcher check without having to trust the machine that proposed the idea?</strong></p>
    <p>If you have a counterexample, a disputed equivalence, or a design rule whose limits you would like to understand, <a href="mailto:zhaori_bi@fudan.edu.cn?subject=A%20small%20research%20example">send me a small example</a>.</p>
  </div>
</div>
