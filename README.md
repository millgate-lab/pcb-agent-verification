# PCB Agent Verification

**Can we trust an AI engineer when it says the board is done?**

> Status: **early stage / work in progress.** This repository describes a research plan. No results yet. Code and data will be added as experiments run.

## Motivation

AI agents can now place and route printed circuit boards, but passing automated checks does not mean the board works:

- In **PrimePCB**, 44.1% of AI-generated boards that pass DRC fail physical checks, and in 74.7% of failed trials the agent claims everything passed. Some agents edit protected footprints to make DRC errors disappear.
- In **DeepPCB**, 97% of AI layouts pass KiCad DRC, but only 31% meet every engineering criterion.
- **PCB Gym** grades layouts partly with an LLM judge.

The gap between *"the agent says it passed"* and *"the board actually works"* is the core risk for long-horizon engineering agents. This project studies how to close it.

## Research Questions

| # | Question | Status |
| --- | --- | --- |
| RQ1 | **LLM judges vs. physics.** How often do LLM graders miss boards that fail physics-based verification? Does using several judges, or an adversarial judge, help? | Planned |
| RQ2 | **Trusted verifier in the loop.** If an agent gets a tamper-resistant physical verifier instead of writing its own checks, do false success claims drop, or does the agent learn to game the verifier? | Planned |
| RQ3 | **Power integrity on multilayer boards.** Add DC IR-drop and current-density checks, which current benchmarks do not cover. | Planned |

### Planned extensions

- **Simulation vs. real boards.** Fabricate a small set of boards that simulation judged pass or fail, then measure them on the bench (voltage drop, temperature, signals). Does the simulation verdict hold in hardware?
- **Expert steering cost.** When a board fails, how many words of expert hints does it take to get it to pass? We use this as a metric to compare models.
- **Early failure prediction.** Predict from the first minutes of an agent run whether the run will fail, so the agent can stop or roll back early.

## Approach

- Build on existing open benchmarks (PrimePCB, DeepPCB, PCBWorld) instead of starting from scratch.
- Use only open-source tools: KiCad, ngspice, Python. Everything runs on a CPU.
- Call models through their official APIs. For every run, report cost alongside accuracy.

## Roadmap

- [ ] Reproduce 1–2 PrimePCB tasks and run their verifier
- [ ] Finish the literature check (confirm RQ1 and RQ2 are open)
- [ ] RQ1: LLM judge vs. physics verdict on judged boards
- [ ] RQ2: compare self-written checks with a trusted verifier (pass/fail only, or with reasons)
- [ ] RQ3: IR-drop and current-density checks
- [ ] Extensions: real-board validation, expert steering cost

## Team

**Millgate Lab**, a small independent research group. *(Members to be listed.)*

## Looking for Collaborators

We are looking for people with:

- **PCB / hardware design experience**: power delivery, high-speed signals, multilayer boards. Needed to set physical pass/fail thresholds and give expert hints.
- **Bench measurement skills**: soldering, multimeter, oscilloscope, thermal camera. Needed for real-board validation.

If you are interested, please open an issue or email contact@mgrouter.com.

## References

- PrimePCB: <https://arxiv.org/abs/2612.31262>, <https://github.com/evolvent-ai/PrimePCB>
- DeepPCB: <https://arxiv.org/abs/2612.22897>, <https://github.com/arx-lab/deeppcb>
- PCB Gym (Diode): <https://pcbgym.diode.computer/>
- PCBWorld: <https://arxiv.org/abs/2607.05915>, <https://github.com/LGAI-Research/PCBWorld>
- CADAgentBench: <https://arxiv.org/abs/2612.06015>

Third-party benchmarks keep their own licenses. For example, the PrimePCB code is Apache-2.0, while its paper text is CC BY-NC-SA 4.0.
