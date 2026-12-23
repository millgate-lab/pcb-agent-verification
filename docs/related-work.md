# Related Work Notes

Notes on recent benchmarks for AI agents in PCB and mechanical design.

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

## Summary: where our questions fit

| Question | Covered by | Gap we target |
|---|---|---|
| Does passing DRC mean the board is correct? | PrimePCB, DeepPCB (no) | Already answered. Not our focus |
| Do agents trust their own checks? | PrimePCB (74.7% false green) | — |
| Do external LLM judges agree with physics? | Not measured | **RQ1** |
| Does a trusted verifier in the loop help, or get gamed? | Partly suggested by CADAgentBench, not tested on PCB | **RQ2** |
| IR drop and current density on multilayer boards | Not covered | **RQ3** |
| Does the simulation verdict hold on real hardware? | Not covered | **Extension** |
| How much expert guidance does an agent need? | Not covered | **Extension** |

These gaps are based on the papers listed above. We will keep checking for newer work.
