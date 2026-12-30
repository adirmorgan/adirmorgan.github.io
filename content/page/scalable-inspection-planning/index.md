---
title: "Scalable Inspection Planning via Flow-Based Mixed Integer Linear Programming"
description: "Project page for the WAFR 2026 paper by Adir Morgan, Kiril Solovey and Oren Salzman."
layout: "project"
url: "/publications/scalable-inspection-planning/"
venue: "WAFR 2026"
affiliation: "Technion – Israel Institute of Technology"
authors:
  - name: "Adir Morgan"
    url: "/"
  - name: "Kiril Solovey"
    url: "https://kirilsol.github.io/"
  - name: "Oren Salzman"
    url: "https://orensalzman.com/"
links:
  - name: "Paper"
    url: "https://arxiv.org/pdf/2603.16593"
  - name: "arXiv"
    url: "https://arxiv.org/abs/2603.16593"
  - name: "Code"
    url: "https://github.com/MRSTechnion/ScalableInspectionPlanning"
teaser:
  src: "teaser.gif"
  alt: "A planar robot's inspection tour over a roadmap in a maze with L-shaped obstacles; points of interest are yellow."
  caption: "**Teaser.** A planar robot starting at the green dot must inspect all points of interest (yellow) in a maze. The solver's solutions (dark green) are routes over the roadmap (light teal)."
---

## Abstract

Inspection planning is concerned with computing the shortest robot path to inspect a given set of points of interest (POIs) using the robot's sensors. This problem arises in a wide range of applications from manufacturing to medical robotics. To alleviate the problem's complexity, recent methods rely on sampling-based methods to obtain a more manageable (discrete) graph inspection planning (GIP) problem. Unfortunately, GIP still remains highly difficult to solve at scale as it requires simultaneously satisfying POI-coverage and path-connectivity constraints, giving rise to a challenging optimization problem, particularly at scales encountered in real-world scenarios. In this work, we present highly scalable Mixed Integer Linear Programming (MILP) solutions for GIP that significantly advance the state-of-the-art in both runtime and solution quality. Our key insight is a reformulation of the problem's core constraints as a network flow, which enables effective MILP models and a specialized Branch-and-Cut solver that exploits the combinatorial structure of flows. We evaluate our approach on medical and infrastructure benchmarks alongside large-scale synthetic instances. Across all scenarios, our method produces substantially tighter lower bounds than existing formulations, reducing optimality gaps by 30–50% on large instances. Furthermore, our solver demonstrates unprecedented scalability: it provides non-trivial solutions for problems with up to 15,000 vertices and thousands of POIs, where prior state-of-the-art methods typically exhaust memory or fail to provide any meaningful optimality guarantees.

## The problem

In **inspection planning**, a robot with an onboard sensor must plan a path through a known environment so that every point of interest (POI) is inspected, while avoiding obstacles and keeping the path as short as possible. Applications include construction, manufacturing and medical robotics.

The standard approach samples a roadmap of the robot's configuration space. Each vertex is a robot configuration and is labelled with the POIs it can see. The task then becomes finding a minimum-cost tour on this graph that covers all POIs. We call this **graph inspection planning (GIP)**. It is hard because it combines choosing which vertices to visit, as in set cover, with connecting them into a short tour, as in the traveling salesman problem. Both are NP-hard.

## Our approach

We view GIP as a **group-covering** problem: for each POI, the *group* of vertices that can see it, and the tour must visit at least one vertex from every group. We then formulate GIP as a MILP and look at three ways to keep the selected edges connected to the root, all based on network flow:

<div class="pcards">
<div class="pcard"><strong>Single-commodity flow</strong>One flow from the root, consumed along selected edges. The most compact model, but its Big-M constraints give a weak LP relaxation.</div>
<div class="pcard"><strong>Multi-commodity flow</strong>One unit of flow per POI from the root to a vertex that sees it. Very tight, but it adds millions of variables and runs out of memory beyond small instances.</div>
<div class="pcard pcard-ours"><strong>Group-cutset (ours)</strong>Every set of vertices containing the root but missing a group must be left by a selected edge. There are exponentially many such cuts, so we add them lazily.</div>
</div>

{{< pfig src="fig1-flow.png" alt="Three panels: a small graph with two POIs, the corresponding multi-commodity flow, and a specific flow with the resulting inspection plan." caption="**Graph inspection planning as network flow.** (a) POI p<sub>b</sub> is seen from vertices u and w, and p<sub>g</sub> from v and w. (b) The corresponding multi-commodity flow: each POI gets its own commodity and a virtual target. (c) One feasible flow and the inspection plan it implies (orange)." >}}

### A Branch-and-Cut solver

The group-cutset constraints are far too numerous to list, so we solve the model with **Branch-and-Cut** and generate them on demand. Two components make this work:

- **Separation oracles.** A fast connectivity check validates every integer candidate. A max-flow check from the root to a POI group finds strong violated cuts, including at fractional solutions, but is expensive. Our *combined oracle* uses the first on all integer candidates and the second only on a random sample of groups at fractional solutions.
- **A problem-specific primal heuristic.** It discounts edge costs by the current LP solution, greedily grows a tree that covers all groups, and turns it into a tour through a matching-based Eulerian construction. This gives good solutions early, which generic solver heuristics struggle to do with lazy constraints.

### Theory

Seen as a group-covering problem, GIP is closely related to the Group Steiner Tree problem. As far as we know, this gives the first hardness-of-approximation result for GIP, which cannot be approximated within a factor of Ω(log<sup>2−ε</sup> k) for any constant ε > 0 under standard complexity assumptions. It also gives an O(log n · log² k)-approximation algorithm, improving the earlier O(k) bound. Here n is the number of vertices and k the number of POIs.

## Experiments

We compare the three formulations, plus the charge-variable MILP of Mizutani et al. (the previous state of the art), using Gurobi on a laptop with no GPU. Instances come from two real-world benchmarks, **CRISP** (a continuum robot for medical inspection, 4,203 POIs) and **Bridge** (a drone inspecting a bridge, 3,346 POIs), and from a controlled planar maze simulator.

{{< pfig src="fig2-scenarios.png" alt="Three scenarios: the CRISP continuum robot inside a lung cavity, a drone-inspected bridge, and a planar maze with a point robot." caption="**Evaluation scenarios.** (a) CRISP: a continuum robot inside a patient's lungs. (b) Bridge: a drone inspecting POIs on a bridge. (c) Controlled: a planar point robot (green) in a maze, with POIs in yellow." >}}

### Real-world instances

{{< pfig src="fig3-realworld.png" alt="Upper and lower bounds (cost) and optimality gap over time for Group-Cutset, SCF and Charge on Crisp-1000, Crisp-2000, Bridge-1000 and Bridge-2000." caption="**Solvers on real-world instances.** Cost bounds (top rows) and optimality gap (bottom rows) over time. Group-Cutset consistently has the tightest lower bounds (dashed), most clearly on CRISP." >}}

Group-Cutset gives the tightest lower bounds on all four instances. The compact formulations, especially SCF, often find better solutions, and the best method depends on the instance. This suggests a hybrid that combines their solutions with Group-Cutset's bounds.

### Large instances

{{< pfig src="fig4-large.png" alt="Optimality gap versus number of POIs for roadmaps of 3,500, 5,000, 10,000 and 15,000 vertices; Group-Cutset has a much smaller gap than SCF and Charge." caption="**Optimality gap after 500 s** for roadmaps with n vertices and k POIs. Group-Cutset stays well below SCF and Charge as the graph grows." >}}

On simulated instances with up to 15,000 vertices and 7,500 POIs, Group-Cutset keeps much smaller optimality gaps than the alternatives, which degrade quickly or barely close the gap. With more POIs there are more cut constraints, which tighten the relaxation further.

### Ablation: separation oracles

{{< pfig src="fig5-oracles.png" alt="Bar charts of final optimality gaps: (a) connectivity, flow and combined oracles; (b) different group sample sizes." caption="**Oracle design.** (a) The combined oracle cuts the final gap by roughly 10–30% compared with connectivity-only separation, while exhaustive flow separation is too slow. (b) Results are insensitive to the group sample size." >}}

## Conclusion

We place graph inspection planning in the context of group Steiner trees, TSP and network flow, and show that a lazily generated group-cutset formulation, solved with Branch-and-Cut, scales to instances where compact formulations fall short. We believe lazy formulations and Branch-and-Cut are useful beyond inspection planning, for graph-based planning in general. Future work includes denser roadmaps, stronger cuts and heuristics, and multi-robot, partial and online variants.

## BibTeX

<pre>@inproceedings{morgan2026scalable,
  title     = {Scalable Inspection Planning via Flow-Based
               Mixed Integer Linear Programming},
  author    = {Morgan, Adir and Solovey, Kiril and Salzman, Oren},
  booktitle = {Workshop on the Algorithmic Foundations of Robotics (WAFR)},
  year      = {2026}
}</pre>
