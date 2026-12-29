# Founder Skills for ChatGPT & Codex

An open-source toolkit of eleven reusable agent skills for startup founders — from testing an idea to building a launch-ready business plan.

**Maintainer:** Ananthajeeth D. ([@ananthajeethd4-ux](https://github.com/ananthajeethd4-ux))  
**Upstream:** [Jake Schincariol's founder-skill](https://github.com/Jakeschincariol/founder-skill)

## Skills

| Skill | What it helps with |
|---|---|
| [founder-board](skills/founder-board/) | Pressure-test an idea with three business perspectives |
| [founder-competitors](skills/founder-competitors/) | Research competitors and positioning gaps |
| [founder-consumer](skills/founder-consumer/) | Simulate buyer objections and demand hypotheses |
| [founder-pricing](skills/founder-pricing/) | Explore price sensitivity and unit economics |
| [founder-offer](skills/founder-offer/) | Design a compelling offer |
| [founder-cfo](skills/founder-cfo/) | Model costs, revenue and profitability |
| [founder-marketing](skills/founder-marketing/) | Plan channels and marketing campaigns |
| [founder-brand](skills/founder-brand/) | Define naming, identity and voice |
| [founder-ops](skills/founder-ops/) | Design day-to-day operations |
| [founder-launch](skills/founder-launch/) | Plan a launch and real-world validation |
| [founder-plan](skills/founder-plan/) | Compile the outputs into a business plan |

## Getting started

Clone the repository:

```bash
git clone https://github.com/ananthajeethd4-ux/founder-skills-chatgpt.git
cd founder-skills-chatgpt
```

Each directory under `skills/` is a self-contained skill with a `SKILL.md` and its supporting files.

- **ChatGPT:** If your workspace supports custom skills, package a skill folder as a ZIP and import it through the skills interface. Keep the supporting files alongside `SKILL.md`.
- **Codex:** Install or copy the skill directories into a skills location supported by your Codex installation, then select the relevant skill using its name.
- **Manual use:** Read the relevant `SKILL.md` and provide it to an assistant with the required supporting files and capabilities.

Example: ask the founder-board skill to pressure-test your startup idea, then run competitors, consumer, pricing, offer, CFO, marketing, brand, operations, launch and plan as needed.

Some skills require Python 3, file access, web research and/or sub-agent support. Available features and agent limits vary by product and account. Simulated buyers are not real customer research; validate assumptions with real customers before committing money. This port is not an official OpenAI product.

## Attribution and license

The original founder-skill project was created by **Jake Schincariol**. This repository is a ChatGPT/Codex-compatible adaptation, not the original work. The upstream MIT license and copyright notices are preserved; see [LICENSE](LICENSE).
