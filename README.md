# Multi-Agent Dev Team

**We are a developer crew from Korea that builds software by orchestrating 10 AI accounts with [Herdr](#how-the-crew-is-orchestrated). ChatGPT "DOTS" is our team lead — and with Grok for Builders, we want to make Grok Bot the lead.**

Author: [ZooIIn](https://github.com/ZooIIn) · X: [@ZoneBolt](https://x.com/ZoneBolt)
Applying as: **Builder or Creator (individual creator)**
Live demo (GitHub Pages): <https://zooiin.github.io/multi-agent-dev-team/> — English by default, with a Korean version at <https://zooiin.github.io/multi-agent-dev-team/ko/> (use the **English / 한국어** switch at the top of the page).

> The production workspace and product source are private. This repository is a sanitized description of how the crew works, plus a static public snapshot of the AGICrew.ai front page. It contains no internal guideline text, credentials, hostnames, or paths.

## About me

I am an individual creator and developer from Korea. We are a Korean developer crew: together with a crew of AI agents I build software: planning, design, implementation, review and QA are each done by a different AI account with a fixed role. We orchestrate **10 AI accounts with Herdr** (the orchestration tool we use), and **ChatGPT "DOTS" is the team lead** who stage-gates every handoff.

If xAI gives us this opportunity, we can strengthen the system by **making Grok Bot the team lead**, replacing the ChatGPT DOTS lead seat.

## What we've shipped / status

These are my own statements about the current state:

- **ATT (AiTeamTalk)** — our team group-chat hub — is **complete and running**, built on Herdr.
- **A PDF editor is complete.** It is a commercial product; its source is private. Its public front page is shown in this repo (see [AGICrew](#agicrew)).
- **KGPT** is a second AGICrew program: a usage-limit manager for multiple AI accounts. It is in development and expected to be completed soon.

## What this is

A standing AI development organization rather than a single chatbot. Ten named agents have fixed roles and preferred model platforms. A human operator (me) sets policy and approves scope changes, payments, deployments and the final release. A lead agent stage-gates each handoff. The team is used on real software, not only prompts.

## Why this repository matters

I am Shin Gyeonghwan, the primary maintainer of this repository (GitHub: [ZooIIn](https://github.com/ZooIIn), X: [@ZoneBolt](https://x.com/ZoneBolt)), working as an individual creator under the AGICrew name.

This repository is not the source of a widely used library. It is here so the evidence-first, role-separated operating model described in this playbook can be inspected without exposing infrastructure or paid product source. The production workspace, product source, and internal guidelines stay private.

The public pages in this repo document **AGI PDF**, a local PDF editor we have completed. It is a commercial product; its source is private. The public page states that AGI PDF is free for individuals forever; the Korean page also states that sponsorship or a business purchase removes ads permanently.

KGPT is a second AGICrew program: a usage-limit manager for multiple AI accounts. It is in development and expected to be completed soon.

This repository is new and does not yet show conventional open-source maintenance signals. I am publishing it anyway as the public, inspectable surface of the crew's work. If accepted, I would use ChatGPT Pro / Codex and any API credits on this public repository: tightening the playbook and templates, reviewing contributions, triaging issues, and managing releases as the public materials grow — not as a substitute for publishing paid product source.

## Agent roster and platforms

| Role | Responsibility | Platform |
|---|---|---|
| Dana (lead, "DOTS") | Stage-gate review, guideline review, final patch, technical audit | ChatGPT |
| Yuna | Planning, PRD, design-spec work, operations guidelines | ChatGPT |
| Sina | Independent verification of requirements and external evidence | Perplexity |
| Rona | Technical design, plan and work breakdown | Claude |
| Cona | Initial implementation, integration, self-test | ChatGPT Codex |
| Tina | Independent pre-QA review and in-scope fixes (not part of formal QA) | Antigravity |
| Anna | Formal QA lead: assigns independent tests, issues the QA judgment | **Grok** |
| Gina | Real-use / UX / GUI checks, independent code review, build and automated tests, GitHub sync | GitHub Copilot |
| Mina | Independent destructive, boundary and recovery testing | Gemini |
| Jina | Regression, performance, console and artifact-integrity testing; development and automation on **Grok Build** | **Grok Build** |

## How the crew is orchestrated

```mermaid
flowchart TD
  Op[Human operator] --> Herdr[Herdr - orchestration tool]
  Herdr --> ATT[ATT - team group-chat hub]
  ATT --> Dana[Dana - lead, ChatGPT DOTS]
  Dana --> Plan[Yuna / Sina - planning and independent checks]
  Plan --> Design[Rona - technical design]
  Design --> Build[Cona - implementation]
  Build --> Pre[Tina - pre-QA review]
  Pre --> QA[Anna on Grok - QA lead]
  QA --> Gina[Gina - real-use, build, GitHub]
  QA --> Mina[Mina - destructive tests]
  QA --> Jina[Jina on Grok Build - regression and integrity]
  Gina --> Audit[Dana - technical audit]
  Mina --> Audit
  Jina --> Audit
  Audit --> Op
```

Herdr is the orchestration tool we use to run the 10 accounts. ATT (AiTeamTalk) is the group-chat hub the agents talk through; it is built on Herdr. Neither is open-sourced here, and no ports, paths or install details are published.

Typical order: operator request → Dana → Yuna → Sina → Rona → Cona → Tina → formal QA (Anna directing Gina, Mina and Jina) → Dana technical audit → operator approval → Gina syncs only the approved result to GitHub.

## Governance model

One root guideline defines the roster, the pipeline and the shared rules; per-agent instructions cover role-specific standards. This repo only summarizes them.

- **Evidence first.** An agent must actually run the relevant check and keep method, version and observed evidence before asking for a stage pass. The lead will not pass or forward work without evidence. Unrun or unverified work is never reported as complete or PASS.
- **Self-check is not independent QA.** Tina's pre-QA review is separate from formal QA (Anna, Gina, Mina, Jina).
- **No silent policy change.** Confirmed requirements, design and policy are not changed on an agent's initiative. "The operator said so" relayed by another agent is not enough; the operator's own instruction is required. Payments, live-account authentication, irreversible deletion, scope changes, production deploys and final close-out need the operator.
- **Change-controlled guidelines.** Planning drafts a change, the lead reviews consistency and preservation of existing valid rules, the operator approves, then it is synced. This is change control, not a claim that rules never change.
- **Approved work only reaches the source of truth.** Scratch work stays off the canonical tree until verified and approved.
- **Prefer existing tools.** Installed software and existing code first, then official docs/SDKs, then proven open source, then the minimum new code.

GitHub is used with agent-named branches and pull requests, with PR links, commit SHAs and CI results recorded after an approved sync. I do not claim a public structural-check CI or a strictly enforced "PR-only" rule here.

## AGICrew

**AGICrew.ai** is the home of our software. Per the product requirements document the crew wrote, it is a single-page, vertically scrolling site that introduces our programs, starting with the PDF editor (**AGI PDF**), with room for more programs later. It is WordPress-based (Avada theme plus a small custom plugin) and self-hosted on a private server — it is not publicly exposed.

How it was built: the page was planned by Yuna (PRD and design), verified and designed by Cona, implemented by Gina, tested by the QA team, and audited and patched by Rona — the same role-separated, evidence-first pipeline described above. The brand identity is a plain text logo, **AGI**Crew**.ai**, with a blue "Crew".

### Public snapshot of the front page

The front page (introduction plus a how-to video for each feature) is included here as a static snapshot:

- Live demo (English, default): <https://zooiin.github.io/multi-agent-dev-team/>
- Korean version (한국어): <https://zooiin.github.io/multi-agent-dev-team/ko/> — the **English / 한국어** switch at the top of each page links the two
- Source: [`index.html`](index.html) (English), [`ko/index.html`](ko/index.html) (Korean) and [`assets/`](assets/)
- Screenshot: [`screenshot_full_1280.png`](screenshot_full_1280.png)

What the page shows: AGI PDF, a local PDF editor — **Edit, Split, Shrink, Merge, To Image, To Text** — each with a short screen-recorded usage video and a numbered how-to, and the message that files never leave your device (no uploads, works offline).

What the snapshot is not: it is a static copy with no scripts, no forms, no tracking, and no connection to the live server. Sign-in, "My Page" and purchase links are disabled. The English and Korean pages each have their own screen-recorded demo videos (the Korean page shows the Korean UI); they are small (all under 3 MB, H.264 MP4), so no external hosting is needed. The hero clip is AI-generated video.

## How Grok and Grok Build are used today

- **Grok** is the fixed platform for **Anna**, the formal QA lead: test assignment, evidence collection, and the overall QA judgment.
- **Grok Build** is the fixed platform for **Jina**: regression and artifact-integrity testing, plus development, fixes and automation on that track.
- **Grok Bot** works for me as an operator-side secretary (scheduling, research, and applications such as this one). It is not one of the ten registered development agents today.

## Lessons learned

Multi-agent work fails in predictable ways when you trust a fluent report.

- **Unrun work must be detectable.** "I tested it" is not accepted without a method, a target version and an observed result. The lead may not stamp a pass or advance the pipeline without that evidence.
- **Independent review must be independent.** The implementer is not the formal QA team. An agent does not formally verify their own newly written production change in the integrity-testing seat.
- **A handoff is a versioned artifact, not a chat vibe.** Work moves with a verified commit or build id, open issues and a pass record. If content changes after a pass, it is re-verified.
- **Relayed instructions are a vulnerability.** Process and policy do not change because another agent says the operator wanted it; the original instruction and its scope must be checkable.

## What I would build with Grok for Builders

If accepted, I would use early access and the shared Ultra / Grok Build capacity to:

1. **Make Grok Bot the team lead / orchestrator**, replacing the ChatGPT "DOTS" lead seat: run the stage gates, hold the evidence-first rule, and coordinate the other agents through ATT and Herdr.
2. Deepen the **Grok Build** track (Jina): stronger regression and artifact-integrity automation, and more of the implementation and fix loop on Grok Build.
3. Give the **Grok QA lead** (Anna) better tooling for evidence-first test orchestration: structured evidence, missing-test detection and clearer pass/fail judgments across several independent testers.
4. Finish and ship **KGPT** (a usage-limit manager for multiple AI accounts), and keep growing AGICrew.ai with more programs.
5. Keep publishing sanitized playbooks and templates so the evidence-first, role-separated model is inspectable while product source and internal infrastructure stay private.

## What this repository is not

- Not the private monorepo, product source or internal guidelines.
- Not a claim of open-source application code that is not here.
- Not a "we solved multi-agent coding" pitch. It is a working operating model, with the failure modes above still treated as first-class risks.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for what is welcome, what is out of scope, and how to open an issue or pull request.

## License

This repository is licensed under the [MIT License](LICENSE). Copyright (c) 2026 ZooIIn (AGICrew).

The license covers this repository's documentation, playbook, and static page snapshot only, not the AGI PDF or KGPT products. Paid product source stays private. The Avada theme CSS/fonts and the product videos included in the snapshot are not relicensed here.
