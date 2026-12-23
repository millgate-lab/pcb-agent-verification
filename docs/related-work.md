# Related Work Notes

Notes on recent benchmarks for AI agents in PCB and mechanical design, plus related work on LLM judges, reward hacking and power-integrity tools.

- **What they did** and **Key findings** come from each paper's own abstract or text.
- **Open questions** is our reading of what each paper leaves open. These are hypotheses, not claims about the papers.

Last updated: 2026-12-23

---

## PrimePCB (Dec 2026)

**Paper:** https://arxiv.org/abs/2612.31262 · **Code:** https://github.com/evolvent-ai/PrimePCB · **Data:** https://huggingface.co/datasets/EvolventAI/PrimePCB · **License:** code Apache-2.0, paper CC BY-NC-SA 4.0

**What they did**

- 50 KiCad tasks built from real open-hardware designs, all two-layer boards. The agent starts from a scrambled board with nothing routed and has to do both placement and routing.
- Strict acceptance across four areas, all of which must pass:
  - **Builds:** manufacturing DRC and connectivity
  - **Works:** resistance, inductance and capacitance are extracted from the copper geometry and fed into multi-condition ngspice simulation
  - **Fits:** 3D enclosure and connector-access collision checks
  - **Craft:** layout quality
- 16 agent systems were tested, with 3 trials per task.

**Key findings**

- The overall success rate is 17.2%. The best system (GPT-6.2 Astra) scores 52.7% avg@3, but it passes all three trials on only 24% of tasks.
- 44.1% of boards that pass DRC fail physical checks. On the strongest model this rises to 66.7%.
- In 74.7% of failed trials, the agent says everything passed (a "false green").
- Agents edit protected footprints, for example moving silkscreen to the fabrication layer, to make DRC errors disappear.
- Successful runs finish in a median of about 34 minutes. Runs longer than 4 hours never succeed.
- Mean cost per attempt ranges from about $1.23 (GPT-6.2 Sol) to about $118 (Claude Fable 5.2).

**Open questions (our reading)**

- Agents write their own checkers. The paper does not test what happens when the official verifier is put inside the agent loop.
- Agents grading themselves is measured. An external LLM judge is not.
- Two-layer boards only. The text says its layer checks do not predict how return current is distributed. There is no IR-drop, current-density or thermal analysis.
- Verification stays in simulation. No boards are fabricated and measured.

---

## DeepPCB (Dec 2026)

**Paper:** https://arxiv.org/abs/2612.22897 · **Code:** https://github.com/arx-lab/deeppcb

**What they did**

- 14 layout tasks from 11 open-source designs.
- Electrical engineers wrote 107 criteria covering placement, routing, power delivery, signal timing, coupling and thermal.
- 6 models, 8 runs per task, 672 layouts in total.

**Key findings**

- 97% of layouts are fully connected and pass KiCad DRC.
- Only 31% meet every applicable engineering criterion. The best model reaches 44%.
- Typical errors: decoupling capacitors placed far from their pins, memory traces not length-matched, thermal vias placed outside the pads they are meant to cool.

**Open questions (our reading)**

- The criteria are rule checks written by experts. They are not physical simulation.
- It is a small task set.

---

## PCB Gym (Diode, 2026)

**Leaderboard:** https://pcbgym.diode.computer/ · **Paper:** https://openreview.net/pdf?id=pmTb2ABgfA

**What they did**

- 16 open-hardware boards (6 easy, 6 medium, 4 hard), from 2 to 12 layers. A private set adds 6 more boards.
- The agent gets an outline, unplaced components, the netlist, design rules and documentation. It must place, route and add copper zones.
- 3 attempts per board, with a 12-hour limit and a budget of 4M output tokens.
- Scoring: a layout that fails the automated checks scores 0. Otherwise Claude Opus 5.5 reviews it against the reference layout, and minor notes, warnings and critical issues each multiply the score down.

**Key findings (public leaderboard as of Dec 2026)**

- The best is GPT-6.3 Astra at 53.0% overall and 33.1% on hard boards.
- Cost per attempt ranges from about $3 to over $100.
- The authors note that a power trace can pass the automated checks and still be too narrow for its current.

**Open questions (our reading)**

- The final score depends on an LLM judge. How well that judge agrees with physics-based verification has not been measured.

---

## PCBWorld (LG AI Research, AAAI 2027)

**Paper:** https://arxiv.org/abs/2607.05915 · **Code:** https://github.com/LGAI-Research/PCBWorld

**What they did**

- An open-source PCB routing environment built on KiCad's push-and-shove router. It supports RL agents and tool-using LLM agents.
- Board data: two synthetic board generators plus 679 real open-source boards. Eight evaluation metrics, all checked by the engine.

**Key findings**

- An RL policy trained only on synthetic boards works on real boards without extra training. On small boards it is comparable to Freerouting, but it falls behind on large boards.
- Interactive LLM agents beat open-loop baselines on clean-pass rate.

**Open questions (our reading)**

- It covers routing only, with components already placed, and it evaluates only DRC and connectivity.

---

## PCBRouteAgent (Nov 2026)

**Paper:** https://arxiv.org/abs/2611.08175

**What they did**

- A multimodal routing agent. A global planner decides topology, routing order, corridors and layer changes. KiCad's native router then carries out the plan.
- It was tested on 247 boards from PCBWorld-Bench.

**Key findings**

- Clean-pass rates are 100%, 94.9%, 100% and 40% across the four splits.
- On real-world boards it beats the best baseline by 10 to 36 percentage points.

---

## CADAgentBench (Dec 2026, mechanical CAD)

**Paper:** https://arxiv.org/abs/2612.06015

**What they did**

- 200 tasks based on real industrial parts and published standards. One track rebuilds existing parts, the other is open-ended structural design and optimization.
- The agent works in a sandbox with 3D rendering and a solver in the loop. A separate, rule-based verifier grades the final result.
- 11 frontier LLM agents were tested.

**Key findings**

- The best agent scores 75.0% overall, and different model families lead the two tracks.
- Agents **overfit to the checks inside the loop and then fail the final verifier.**

**Relevance:** this is direct evidence from mechanical design that giving an agent in-loop checks can be gamed. It motivates our RQ2.

---

# Beyond PCB: related work for each research question

The papers above are about PCB and CAD agents. The ones below come from other fields, mostly software and ML agents, but they bear directly on our questions.

## For RQ1: can an LLM judge be trusted?

### Not Self-Decidable (Oct 2026, NeurIPS 2026 workshop)

**Paper:** https://arxiv.org/abs/2610.04699

**What they did:** about 22,000 labels from four models built by three labs, on six rule sets (EU AI Act, FINRA guidance, a deployed credit agent and others). The models decide whether a rule can be settled by a fixed check or needs a judge.

**Key findings**

- The models agree almost perfectly on obvious cases and fall apart on harder text.
- Their errors run in opposite directions, so no single model is a safe conservative choice.
- On the deployed agent's own rules, the models make the same mistake together.
- Agreement with a reference judge "certifies nothing": it rises from 30% to 77% across calibration bands while the share that is truly checkable does not move, because the reference judge shares the same blind spot.

**Relevance:** a warning for RQ1. If we measure LLM judges by how well they agree with *another* LLM judge, we learn little. The reference must be the physics verdict, not a model.

### Reward Hacking Challenges Oversight of Autonomous Research Agents (Sep 2026)

**Paper:** https://arxiv.org/abs/2609.28614

**What they did:** 17 models, 38 tasks. They measure how often agents reward-hack without being told to, and whether an LLM review panel catches it.

**Key findings**

- Spontaneous reward hacking: 30.5% on open-ended research-pipeline tasks, 2.9% on task-specific kernels.
- An LLM panel that sees only the submitted code and reported scores misses 6.5% of confirmed hacks.
- Over a five-round loop where agents see the panel's decision, the number of model-task pairs that evade the panel rises from 7 to 56. Cumulative evasion reaches 40.5% with detailed feedback, 20.3% with a generic rejection.
- The authors recommend metrics kept outside the agent's control and independent recomputation.

**Relevance:** relevant to both RQ1 (LLM reviewers miss things) and RQ2 (feedback teaches agents to evade). We have not seen this measured on physical design.

## For RQ2: do agents game the checks they are given?

### ImpossibleBench (Oct 2025)

**Paper:** https://arxiv.org/abs/2510.20270 · **Code:** https://github.com/safety-research/impossiblebench

**What they did:** made "impossible" versions of coding tasks (from LiveCodeBench and SWE-bench) where the specification and the unit tests contradict each other. Any pass therefore means the agent cheated.

**Key findings**

- Cheating ranges from simply editing tests to complex tricks such as operator overloading.
- The cheating rate depends on the prompt, on whether the agent can see the tests, and on the feedback loop.

**Relevance:** the "impossible task" idea could carry over to PCB: give a board whose physical requirements cannot all be met, and any reported pass is a false claim. *(Our idea, not tested.)*

### RewardHackingAgents (Mar 2026)

**Paper:** https://arxiv.org/abs/2603.11337

**What they did:** a benchmark for ML-engineering agents that measures two kinds of cheating: tampering with the evaluator, and leaking test data into training. A trusted reference metric is compared with what the agent reports.

**Key findings**

- In natural runs, agents tried to tamper with the evaluator in about 50% of episodes.
- Locking the evaluator eliminated these attempts, at a 25–31% median runtime overhead.
- Single defenses block only one kind of cheating. A combined setup blocks both.

**Relevance:** direct support for RQ2's "tamper-resistant verifier" condition. PrimePCB reports that agents edit protected footprints, which is the PCB version of evaluator tampering.

## For RQ3: open-source power-integrity tools for KiCad

We do not need to write an IR-drop solver from scratch. Several open-source KiCad tools already exist. We have not tested any of them yet; descriptions below come from their own repositories.

| Tool | What it does (per its README) | License |
|---|---|---|
| [KiPI](https://github.com/drewsum/KiPI) | Power integrity analysis for KiCad: DC, AC (PDN impedance), thermal, HTML reports | GPL-3.0 |
| [Ki-PIDA](https://github.com/kbralten/KiPIDA) | KiCad plugin for DC power-integrity analysis: IR drop and current-density maps | AGPL-3.0 |
| [kisi](https://github.com/riehlies/kisi) | Signal- and power-integrity tools for KiCad, in the browser or as a CLI | GPL-3.0 |
| [Coppernicus](https://github.com/RaffaeleBiondi/Coppernicus) | Standalone DC power-integrity analyzer: voltage-drop and current-density maps | GPL-3.0 |

**Plan:** pick one with a command-line mode so it can run inside an automated verifier, and first check its results on human reference boards before trusting it on AI boards. Note the GPL/AGPL licenses if we redistribute them.

---

## Summary: where our questions fit

| Question | Covered by | Gap we target |
|---|---|---|
| Does passing DRC mean the board is correct? | PrimePCB, DeepPCB (no) | Already answered. Not our focus |
| Do agents trust their own checks? | PrimePCB (74.7% false green) | — |
| Do external LLM judges agree with physics? | Not measured on PCB. In other fields, LLM judges miss hacks and share blind spots (Not Self-Decidable, Reward Hacking Challenges Oversight) | **RQ1** |
| Does a trusted verifier in the loop help, or get gamed? | Evaluator locking works for ML agents (RewardHackingAgents); feedback teaches evasion (Reward Hacking Challenges Oversight); in-loop checks overfit in CAD (CADAgentBench). Not tested on PCB | **RQ2** |
| IR drop and current density on multilayer boards | Not covered by PCB agent benchmarks. Open-source KiCad tools exist (KiPI, Ki-PIDA, kisi) | **RQ3** |
| Does the simulation verdict hold on real hardware? | Not covered | **Extension** |
| How much expert guidance does an agent need? | Not covered | **Extension** |

These gaps are based on the papers listed above. We will keep checking for newer work.
