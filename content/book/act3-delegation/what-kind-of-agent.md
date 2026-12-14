---
date: '2026-07-23T00:00:00Z'
draft: true
title: 'What kind of agent is this? draft'
weight: 440
notes: |
    From units-notes/unit-44.md, thinned 2026-12-12:
    Centerpiece quote (the loop bounds autonomy): "no independent intelligence outside human intelligence... always controlled by some user... intelligence amplification... a thousand times zero is still zero"; closing hook "you won't be replaced by an AI, but by somebody who knows how to use an AI". Source: sources/delivery-ccsk155-2024-online-sept.md
    Attention analogy (for the attention section): LLM is "a statistical engine... limited attention span... almost like humans". Source: sources/delivery-aire1-2025-online-march.md
    One worked agent scene, pick one only: home-network MCP (UniFi lookup, then Nmap port scan of the raspberries) or user -> orchestrator -> LLM walkthrough where risk rises once tools can read/change Gmail. Sources: sources/delivery-ccsk159-2025-online-may.md, sources/delivery-thenewdigital-2025.md
    Metaphor for the practical test: "an additional consultant to offload work to". Source: sources/delivery-ccsk159-2025-online-may.md
    Scoping rule: separate what is new about agents from what was always true of delegated actors. Source: sources/timeless-orientation-ccsk-v5.md
    Maybe: Terraform AI-review exercise (model hedges on line numbers), better in "What about AI risks?" (740). Source: sources/misc-csw-cloud-security-workshop-modules.md
    Maybe: arXiv:2412.04984 "Scheming Agentic AI", read before engaging with scheming claims. Source: sources/casa-teachable-comments-2025.md
    Maybe: LaMDA "AI requested a lawyer" as one-line opener on the confusion. Source: sources/delivery-ccsk157-2025-online-jan.md
---

<!-- NOTES DRAFT — unit 44 in book-sequence.md. Condenses posts what-is-an-agent + agent-self-aware; candidate to absorb the intell-is-attention idea stub. Not prose yet. -->

## Thesis

"Agent" is the most overloaded word of the AI wave.
The book already has a precise definition available: an agent is anything that can make and keep promises — human, organization, software, or AI.
Use that definition to sort the hype, and to see what is genuinely new about AI agents: their promises are broad, their self-knowledge is poor, and their autonomy is bounded by whoever runs their loop.

## Position in the arc

After the AI infrastructure units (41–43): the reader knows what the machinery is; now define what kind of actor it is.
Update 2026-11-10: unit 41 (`digital-inf-ai`) now sits in Act I (weight 105), so the machinery picture is a backward reference to Act I, which is fine; only `ai-roles` (420) and `ai-voice` (430) are still in Act III before this unit.
This unit is the hinge from AI as machinery (Act I) to AI as actor that makes promises: one sentence pointing back to `digital-inf-ai` is enough here or at the top of `ai-roles`, pick one place so it is not said twice (TODO.md item 17).
Before "the profession changes" (45) and the LLM tool wave (46), which assume this vocabulary.
Feeds forward to securing agents (75).

## What goes in

- The confusion, briefly: "agentic AI", "AI agents run your business" — half the world talks about it, definitions differ per vendor (harvest opening from the what-is-an-agent post).
- The spectrum of delegation, recapping the act so far: script (fixed instructions) → service (defined promises, unit 16) → agent (an intent, a loop, tools, and discretion in how to fulfil the promise).
- Promise-theory framing: what distinguishes an agent is not intelligence but the ability to voluntarily make promises about its own behavior; autonomy means promises can only be made about oneself.
- The self-awareness problem — the agent-self-aware anecdote as the centerpiece: the agent answered questions about its own configuration with confidence, but had no way to know; agents make assertions beyond their knowledge, fluently.
  Consequence: an agent's promises about itself deserve the least trust (link: identity is asserted, unit 11a; trickster figure per the Campbell review).
- The loop matters more than the model: observe/act cycles, tool access (MCP as the promise interface between agent and tools), and who is the principal — every agent acts on someone's behalf; name the principal and much confusion disappears.
- Attention as the scarce resource (the intell-is-attention idea stub, if it earns its place): intelligence directed by attention; delegation is buying attention.
- The practical test to give the reader: for any "agent" you meet, name (1) the promise, (2) the boundary it operates in, (3) the principal, (4) how the promise is verified.
  If you can't, you don't have an agent — you have a liability.

## Persona check

- Neil: gets a vendor-meeting filter — four questions that deflate any "agentic" pitch.
- Maria: classifies the agents already in her diagram (service accounts, bots, pipelines) before adding AI ones.

## Sources

- `[post]` what-is-an-agent (structure, definitional survey), `[post]` agent-self-aware (anecdote, verbatim where possible).
- `[idea]` intell-is-attention (empty stub — attention framing only if it carries weight).
- Intro-AI-and-security training logs once collected: how agents were explained to novices is exactly the condensation needed here.

## Open questions

- Include a short taxonomy table (script/service/agent × promise/verification) or keep it prose?
- Does the four-question test belong here or in the toolbox appendix (86a)? Probably both — introduced here, repeated there.
