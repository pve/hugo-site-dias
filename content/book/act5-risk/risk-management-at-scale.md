---
date: '2026-07-23T00:00:00Z'
draft: true
title: 'Risk management at scale - draft'
weight: 734
notes: |
    From units-notes/unit-70.md, thinned 2026-12-12:
    Decision scene found (completes the half-remembered AR-dec-22 story; label what is verbatim and what is reconstructed):
    - Company becoming a cloud provider for municipal software; risk consultant rattles off abstract rules, technical person "like a deer in the headlights".
    - Trainer translates: "your asset is a hard disk ... the threat is that it fills up ... the program fails, the system fails ... that is the risk", then controls (do not log there / rotate / compress).
    - Payoff: "then the IT guy goes, ah, now I understand what you mean with the control. In that case, I have a few more. And then ... the conversation went smoothly."
    - Source: sources/delivery-ccak2021-online-cohort-patterns.md.
    - Author question: disk-full example recurs in units 64, 68, 70, 72 (see TODO.md); one escalating thread or too much?
    Second scene (the two failure modes, policy-execution gap):
    - Participant built real governance around COVID, became "the unofficial governance", lead said "don't say that word"; later coined GINO (governance in name only).
    - Source: sources/delivery-ccsk155-2024-online-sept.md.
    Compact alternative: Tina, IT flagged a threat, risk manager said the affected data is "worthless", no real availability issue (sources/delivery-ccsk158-2025-online-mar.md).
    Scale hook: "say you have 9,000 SaaS applications, how in the world do you do that?" Assessment costs more than the product (sources/archive-2024-cff-transcript-peter-h2-sovereignty.md).
    Never-built triage tool for ~200 shadow-IT SaaS apps (sources/archive-pre2017-grc-training-improvement-notes.md).
    Aside, maybe: "skilled people" on the bank's risk register unlocked training budget (sources/delivery-ccak14-2024-governance-cohort-mj-interview.md).
    Elsewhere: zorgportaal questionnaire case (sources/archive-pre2017-zorgportaal-compliance-case.md) belongs in "Compliance is a risk" (weight 729); migration-trigger checklist in "Migration, not greenfield - draft" (820).
---

<!-- NOTES DRAFT — unit 70 in book-sequence.md. From ideas AR-dec-20 (treatment vs management) + AR-dec-22 (policy–execution gap). Write as a decision scene. Not prose yet. -->

## Thesis

Risk *treatment* is deciding what to do about one risk; risk *management* is organizing how thousands of potential risks get identified, distributed, consolidated, and reviewed.
Confusing the two is the profession's standard failure: the paperwork gets done, the real work does not.
And the one risk to treat best is an inadequate risk management system itself.

## Position in the arc

After DaRiCo (69) — the reader has the assessment vocabulary; before compliance (71) — which is what risk management calcifies into when this unit's lesson is missed.

## The decision scene (structural spine of the unit)

AR-dec-22 stops exactly at the good part: "I remember being in a meeting with a risk manager and an IT architect…" — finish that story as the unit's opening and closing frame.
Beats to reconstruct (from memory or the original session):
what each side brought, the language mismatch, the moment a shared artifact (a diagram? a concrete risk with a name and an owner?) made the connection, what changed after.
If the real ending is missing, reconstruct honestly and say so — the composite is allowed, the fabrication is not.

## What goes in

- The scale problem, concretely: every device, every configuration setting (MS Teams has over 2000 of them), every line of code is a potential risk; you cannot treat your way through that list one by one.
- The two failure modes from AR-dec-22, symmetrical:
  policy makers translate policy into ever more paper in a language executors don't speak (Parkinson's law: processes to manage processes);
  technologists drown in everything that can go wrong and can't see the forest for the trees.
  Neither side understands what the other is trying to accomplish; waste, not risk reduction, results.
- The subtle trap (AR-dec-20): many control frameworks mix technology controls with controls *on the risk management process*; you can score progress on the latter while systems get no safer — "you have done the paperwork, but not the real work."
- What working at scale actually requires: distribution of identification work to teams, guidelines those teams can execute, a consolidation path back up, and a feedback loop that closes (link unit 36).
- Who suffers / buck-stops callbacks (65, 54): risk management at scale is the machinery that connects the suffering to the deciding.

## Persona check

- Neil lives this unit: he is usually the person sent into that meeting; give him the bridge-language.
- Maria: her boundary-annotated diagram is precisely the shared artifact that makes the meeting work — say so explicitly, connect to the reference-diagram thread.

## Sources

- `[idea]` AR-dec-20 and AR-dec-22 (aged as newsletters, still the right skeleton — rewrite fully in book voice).
- Cloud-security training logs once collected: the risk-management-vs-treatment confusion appears in every cohort per the harvest map.
- Alternative per book-sequence: fold into 69 if it stays under a page — current judgment: it carries a full unit because the decision scene needs room.

## Open questions

- Does the ISO 27001 / compliance-trigger material from darico overlap too much?
  Division of labor: 69 = how to start; 70 = how to run at scale; 71 = what compliance does to it.
