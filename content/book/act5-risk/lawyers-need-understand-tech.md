---
title: Why lawyers need to understand cloud
date: '2018-05-03T13:54:48'
draft: false
weight: 732
notes: |
    Besluit 2026-12-02 (sessie "shuffle", balans Act V): niet verplaatsen, maar samenvoegen met new-skills-needed.md (weight 733) tot één unit van ~600-700 woorden.
    Reden: beide hebben dezelfde stelling (niet-technische professionals moeten cloud begrijpen), dezelfde supply-chain/contractgrens-redenering en dezelfde "te belangrijk om aan technici over te laten"-slotgedachte.
    Verhuizing naar Act III (profession-changes) is bekeken en afgewezen: die unit gaat over AI-coding (coder vs engineer), een ander onderwerp.
    Behoud hier: de shared-responsibility-vraag ("wie patcht het OS bij IaaS?") en het citaat van de juridische cursist.
    Reordered 2026 (Act V flow review): pulled out of the old 72/72a/72b/72c controls-cluster, now paired with 78 (new-skills-needed) as a skills sub-cluster, right after DaRiCo (69) and before the opschalen cluster (68/70/73).
    Reason: this unit's real thesis is lawyer/procurement skills, not "contracts as controls" — it never needed to sit immediately next to Controls (72).
    Open: rewrite the opening so it bridges from DaRiCo/skills rather than implicitly assuming the reader just came from 72's control-as-promise framing.
    Order vs. 78 — opgelost 2026-11-12: weights bevestigen de kandidaat-volgorde (dit unit 732, new-skills-needed.md 733 — lawyer-specific staat al vóór general cloud-skills).
---

Cloud is too important to leave to technical people.

Cloud distributes responsibility for IT services across an IT supply chain. This supply chain is composed of independent providers. This implies that there are these companies have **technical boundaries** that are matched by organizational and **contractual boundaries**. This is new, we did not have that before the digital revolution.
Amazon calls this the **shared** responsibility model for cloud security.
I would simplify that as:  _what do I do, and what do you do_? For example, who is responsible for patching the Operating System in an IaaS service model?

Contracts need to fix this allocation of responsibilities, otherwise it is not enforceable. But, who is going to check those contracts? Who needs to make sure that the contracts actually specify those tasks, specify who needs to do them, and specifies how to monitor and enforce that. That is a job for procurement and legal, typically.
Because of that, these people (in this case: procurement and legal) need to understand what the service is. And they need to understand which (technical) tasks are not part of that service.

This is important. Insufficient understanding delays the whole assessment process, and reduces its quality. As one of my course participants, a legal person, once said:

> When I go into a conversation with a cloud provider I have time for let's say 10 questions. If all these questions go to understanding basic cloud terminology and technology, I have missed the opportunity to talk about the real risk and opportunity for our company.

The conclusion must be obvious. Educate your lawyers, procurement and so on. Help them understand the cloud well enough. Help them know where technical boundaries need to be translated into legal controls.
