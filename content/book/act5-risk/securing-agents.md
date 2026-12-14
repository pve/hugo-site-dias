---
date: '2026-07-23T00:00:00Z'
draft: true
title: "Securing agents you don't fully control - draft"
weight: 750
notes: |
    From units-notes/unit-75.md, thinned 2026-12-12:
    Hand-off line to "Retrofitting Zero Trust on an existing application: an illustration" (726): "Zero Trust for AI. Don't trust AI. Assume that a malicious AI has tricked and phished a user. Least privilege to the rescue" (sources/aire-material-client-questions-and-workshop-notes.md).
    Worked example candidates, instead of or next to vibe-deploy:
    - posts/open-escape.md (draft): "model escaped its sandbox" reframed as jump-host exfiltration through a restricted harness; mobster with a smuggled cellphone.
      A real trifecta case without MCP detail, so it also eases the dating risk.
    - Own practice: "my Claude Code accesses my GitHub only through `gh`, and cannot access the credentials that `gh` uses"; "Never trust an LLM with any credentials" (sources/talk-why2025-zero-trust-bluff.md).
    Quotes and framings:
    - Chatbot or agent: "Does the chatbot have an 'agent' role or permissions to take autonomous actions? ... how are credentials for those roles handled?" (sources/aire-material-llm-chatbot-risk-questionnaire.md).
    - RAG: "every new document you add ... is a potential security risk. Every prompt is an attack vector. Every response needs to be screened" (sources/aire-material-rag-build-vs-buy-external.md).
    - Zuria talk (sources/talk-zuria-genai-risk-olra-2025.md; one source, do not over-cite):
      the "inner completion machine" is stateless; tool calls are "another exfiltration vector".
      Securosis breach triangle for LLMs: sensitive data in, uncontrolled data in, data out; "the LLM model is also an execution environment, and any data entering it is potentially malicious code".
      Use it to tie the trifecta to "Execution environments" (70).
    - Context window cannot protect secrets: "90% of the time it will work, but there's always a way to escape" (sources/talk-why2025-deployment-diagrams.md, citing a CSA paper).
    - Credential leaks (VCS, build servers, dotfiles) as the mundane exfiltration leg (sources/archive-2019-ernw-outage-case-studies.md).
    - Honest opener on MCP: "it is new, it's dangerous, it is powerful ... this is real stuff for hackers" / "maybe also for defenders" (sources/delivery-ccsk159-2025-online-may.md).
    Open: Angry Birds surveillance story, Act IV sidebar or here (still undecided).
    Minor: non-human identity question ("the automation script in fact has an identity and permissions", sources/delivery-cczt2-2025-online-feb.md).
---

<!-- NOTES DRAFT — unit 75 in book-sequence.md. From posts travel-mail-bot + mcp-risk + idea olra (OWASP LLM risk allocation) + wicked-2026 (agentic-security half). Not prose yet. -->

## Thesis

An agent you don't fully control is a provider you can't fully trust — and the book has spent four acts building the controls logic for exactly that situation: bound the promises, allocate the responsibilities, verify the outcomes, contain the blast radius.
AI agents don't need a new security theory; they need the existing one applied without sentimentality.

## Position in the arc

After querying-AI-risk (74): assets and threats are named; this unit is the controls counterpart for the agentic case.
Before retrofitting zero trust (72b): the ZT mindset ("assumed trust is a risk", unit 67) is the natural closer for both.

## What goes in

- Why agents change the stakes (from wicked-2026): AI that *acts* rather than answers turns every wrong output into a wrong action; the uncanny-valley note from AR-dec-nr-6 (people project human judgment onto a simulation) explains why oversight erodes.
- The lethal trifecta (Simon Willison, link in snippets.txt) as the unit's organizing risk pattern: private data + exposure to untrusted content + an exfiltration channel; any agent with all three is a breach waiting for a prompt.
  Show it on the reference diagram: which of the three can we remove per boundary?
- MCP as the concrete risk surface (mcp-risk post): tools as promises, tool poisoning, the confused deputy; "look at MCP now to be ahead of AI risk" — the early-warning framing still holds.
- Risk allocation across the supply chain (olra): OWASP LLM Top 10 mapped to the AICM roles from unit 42 — the same shared-responsibility move that cloud security made; who controls which risk is a contract question as much as a technical one (link 77, lawyers).
- The worked example: the travel mail bot (post) — least privilege, constrained outputs, human-in-the-loop where actions are irreversible, and what remained uncomfortable anyway.
  Second, briefer example: the sandboxing lessons from vibe-deploy (a contained environment as the promise boundary for a coding agent).
- Controls checklist shape (feeds toolbox 86a): name the principal; enumerate the tools and their promises; strip one leg of the trifecta per boundary; log and review the agent's actions (feedback loop, unit 36 — the kill switch is a feedback mechanism); decide in advance which promises the agent may never make.

## Persona check

- Neil: this is the unit his board will ask about in the coming years; give him the trifecta as the explainable model.
- Maria: runs the trifecta test on her own diagram's newest AI arrow.

## Sources

- `[post]` travel-mail-bot, mcp-risk, wicked-2026; `[idea]` olra (OWASP LLM risk allocation), AR-dec-nr-6 fragment.
- snippets.txt: lethal trifecta link; Securosis "data, exploit, egress" report (same triad in older clothes — nice continuity point).
- Intro-AI-and-security training logs once collected.

## Open questions

- Version risk: MCP specifics date fast; keep protocol details in examples, principles in prose.
- Does the Bert Hubert Angry Birds surveillance story (snippets) open this unit or stay an Act IV sidebar? Currently assigned to IV/V sidebar — decide at write time.
