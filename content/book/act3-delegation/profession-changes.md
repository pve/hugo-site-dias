---
date: '2026-07-23T00:00:00Z'
draft: true
title: 'The profession changes - draft'
weight: 450
notes: |
    From units-notes/unit-45.md, thinned 2026-12-12:
    Opening/centerpiece: 92-year-old retired engineer builds church-reservation app via AI coding agent in 1-2 days, three-layer role-based access; "successful because he was an engineer and applied solid engineering principles". Source: sources/delivery-ccsk160-2025-online-jul.md
    Engine-room example: Google Jules (plan, approve, 10-20 min autonomous); "dat klinkt scary. Dat is ook scary"; productivity claims 10-40% vs "20% of my time is coding"; "I wouldn't have started without it" = doing what you could not before, not same things faster. Source: sources/delivery-thenewdigital-2025.md
    Hook question: "What will security guys have to do with AI in 10 years when they can do a year's work in 10 minutes..." Source: sources/delivery-ccsk2024-online-cohort-patterns.md
    Analogy: travel agents eliminated by self-booking, same for IT layer. Own story: 2015 near-quitting (EUR 30,000 advisory vs EUR 10,000 budget, pivot to training). Role-by-role skill audit (mail admin, ERP, DBA, storage, developer, PM) for Maria's exercise. Source: sources/archive-pre2017-career-obsolescence-essays.md
    Closing frame: know the nuts and bolts / control risks / control vendors / know where you fit. Also fits "Read the architecture before you sign" (555). Source: sources/misc-signature-speech-2016-2017.md
    Maybe: DevSecOps matured from novelty to standard in one hype cycle (sources/timeless-orientation-ccsk-v5.md); deliberate practice, link with "Control through feedback loops" (360) (sources/misc-independent-units-ohda-method.md); digital natives' unconscious competence, aside on training next generation (sources/archive-2021-22-exec-briefing-strategic-issues.md).
    Open: DevOps-failure-pitfalls question belongs in "The automation business case" (370), source sources/misc-ccsk-overview-webinars-chat.md.
---

<!-- NOTES DRAFT — unit 45 in book-sequence.md. Condenses posts ai-coding-age + ai-code-software + vibe-coding-real; supporting sources ai-nocode, monkey-coding, real-app-with-ai. Not prose yet. -->

## Thesis

In fifty-plus years of watching software development, nothing has changed the profession deeper or faster than AI coding (harvest the opening claim of ai-coding-age — it is strong, keep it).
But what changes is *which* work is delegated: AI replaces coders, not software engineers — the mechanical translation of intent into code goes first; owning the intent, the architecture, and the promises to users does not.

## Position in the arc

The act has shown machines taking over ever more (DHCP → feedback loops → AI systems → agents).
This unit brings it home: the delegation now reaches the reader's own profession — including the professions of Neil and Maria, not just programmers.

## What goes in

- The coder vs software engineer distinction (ai-code-software): a coder translates specifications into code; an engineer decides what to build, verifies it works, and answers for it.
  Delegation takes the first, sharpens the need for the second.
- The reality check (vibe-coding-real): the experienced SaaS-founder friend's account — what vibe coding actually does well, where it fails, what discipline it takes.
  Keep his practitioner voice; it inoculates against both hype and dismissal.
- The author's own experiment arc, compressed to a paragraph each (full versions feed unit 46):
  tic-tac-toe without looking at a line of code (ai-nocode, "Look Ma, no hands"); the rabbit-holes experiment (monkey-coding); the first real production app (real-app-with-ai).
  The lesson curve: it works → it works only with discipline → the discipline *is* the job.
- What the discipline consists of (bridge to promise language): specifying intent, bounding the agent (sandboxes, constraints — vibe-deploy), verifying outcomes, keeping the feedback loop (unit 36, OHDA) closed.
- "Orchestrator instead of minion" — deliberately echo unit 34's phrase; the emotional payoff of delegation done right.
- Widen beyond coding in the close: risk assessments, compliance checks, architecture documents are next (link ai-risk-classification / risk-value material in unit 74); every knowledge profession gets its own version of this unit's story.

## Persona check

- Neil: what to ask of teams that adopt AI coding (verification practices, not tool choices); what it does to hiring and to the risk register.
- Maria: her own daily workflow is the case — which of her tasks are coder-tasks and which are engineer-tasks?

## Sources

- `[post]` ai-coding-age, ai-code-software, vibe-coding-real (primary); ai-nocode, monkey-coding, real-app-with-ai (supporting).
- Snippets line ~172: "software isn't dug in mines... can we use machines to produce better software?" — candidate epigraph.
- Intro-AI training logs once collected: objections voiced by professionals fearing replacement.

## Open questions

- How much of the tooling detail survives?
  Rule: anything naming a specific tool version goes to unit 46 or the blog; this unit keeps the profession-level story, which ages slowly.
- Tone guard: avoid both triumphalism and reassurance; the honest position is "the job moves up a level, and not everyone will enjoy the new level".
