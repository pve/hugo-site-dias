---
date: '2026-12-07T00:00:00Z'
draft: false
title: 'Read the architecture before you sign'
weight: 555
aliases:
    - /book/act5-risk/lawyers-need-understand-tech/
    - /book/act5-risk/new-skills-needed/
notes: |
    TODO, after the paragraph reorder of 2026-12-07:
    - Edit into one text (~600-700 words).
    - Bridge from governance-example: the escalation ladder ends here, between companies there is only a contract arranged in advance.
    - "Little new technology" follows the patching question; check the lead-in.
    - "Non-technical people must understand" still occurs more than once (the contracts paragraph and the one before Clemenceau).
notes-closed:
    - "[x] \"This is important\" after the CCSK sentence became \"A common framework is important\""
    - "[x] CCSK stays; written out in full and linked to the CSA page"
    - "[x] No forward pointer to the AI units at the close: it would compete with the Clemenceau quote; the AI units can refer back here"
    - "[x] Maturity qualifier placed at the first claim about boundaries; the later \"With a mature provider\" removed"
    - "[x] \"This allocation\" became \"the allocation\", so it no longer points back to the patching question"
    - "[x] Merged from lawyers-need-understand-tech and new-skills-needed, moved from Act V to Act IV (2026-12-07)"
    - "[x] New title chosen: Read the architecture before you sign"
    - "[x] Section \"What is technology architecture?\" dropped, except three points: little new technology, APIs and identity make the supply chain, hundreds of suppliers"
    - "[x] Paragraphs reordered: patching question first, \"no one to escalate to\" before the contract and the lawyer"
    - "[x] Dropped: the opening line on technical people, the first conclusion, the restart, and the two paragraphs on courses and students"
    - "[x] Kept: the shared responsibility question and the quote of the legal course participant"
    - "[x] Older note (lawyers): Besluit 2026-12-02 (sessie \"shuffle\", balans Act V): niet verplaatsen, maar samenvoegen met new-skills-needed.md (weight 733) tot één unit van ~600-700 woorden."
    - "[x] Older note (lawyers): Reden: beide hebben dezelfde stelling (niet-technische professionals moeten cloud begrijpen), dezelfde supply-chain/contractgrens-redenering en dezelfde \"te belangrijk om aan technici over te laten\"-slotgedachte."
    - "[x] Older note (lawyers): Verhuizing naar Act III (profession-changes) is bekeken en afgewezen: die unit gaat over AI-coding (coder vs engineer), een ander onderwerp."
    - "[x] Older note (lawyers): Behoud hier: de shared-responsibility-vraag (\"wie patcht het OS bij IaaS?\") en het citaat van de juridische cursist."
    - "[x] Older note (lawyers): Reordered 2026 (Act V flow review): pulled out of the old 72/72a/72b/72c controls-cluster, now paired with 78 (new-skills-needed) as a skills sub-cluster, right after DaRiCo (69) and before the opschalen cluster (68/70/73)."
    - "[x] Older note (lawyers): Reason: this unit's real thesis is lawyer/procurement skills, not \"contracts as controls\" — it never needed to sit immediately next to Controls (72)."
    - "[x] Older note (lawyers): Open: rewrite the opening so it bridges from DaRiCo/skills rather than implicitly assuming the reader just came from 72's control-as-promise framing."
    - "[x] Older note (lawyers): Order vs. 78 — opgelost 2026-11-12: weights bevestigen de kandidaat-volgorde (dit unit 732, new-skills-needed.md 733 — lawyer-specific staat al vóór general cloud-skills)."
    - "[x] Older note (new skills): Besluit 2026-12-02 (sessie \"shuffle\", balans Act V): samenvoegen met lawyers-need-understand-tech.md (weight 732) tot één unit van ~600-700 woorden."
    - "[x] Older note (new skills): Schrappen: sectie \"What is technology architecture?\" (resource pooling, virtualization, APIs). Dat staat al in act1-foundations/cloudcomputing.md en is dubbel."
    - "[x] Older note (new skills): Behoud: \"Beyond the company boundary\" (problemen worden tussen bedrijven opgelost, niet bij de eigen CTO) en de CCSK/CCSP-context."
    - "[x] Older note (new skills): Verhuizing naar Act III (profession-changes) is bekeken en afgewezen: die unit gaat over AI-coding, een ander onderwerp."
    - "[x] Older note (new skills): Reordered 2026 (Act V flow review): paired with 72c (lawyers-need-understand-tech) as a skills sub-cluster, right after DaRiCo (69), before the opschalen cluster (68/70/73) and before AI (74/75)."
    - "[x] Older note (new skills): Scope is mostly cloud-general skills, not AI-specific — consider retitling to make that explicit, since AI (74/75) now reads as a later, deeper-dive application of the same skills gap, not a restatement."
    - "[x] Older note (new skills): Order vs. 72c — opgelost 2026-11-12: weights bevestigen de kandidaat-volgorde (72c = lawyers-need-understand-tech.md, weight 732, staat al vóór dit unit, weight 733)."
---

Cloud distributes responsibility for IT services across an IT supply chain.
This supply chain is composed of independent providers. This implies that, where providers are mature, the **technical boundaries** are matched by organizational and **contractual boundaries**. This is new, we did not have that before the digital revolution.
Amazon calls this the **shared** responsibility model for cloud security.
I would simplify that as:  _what do I do, and what do you do_? For example, who is responsible for patching the Operating System in an IaaS service model?

Cloud computing, in my opinion, does not have that much new technology. Most of the technology we have today was already in existence before the advent of cloud computing.

Technologies such as APIs and federated identity management are newer, and allow the cloud to be made up of a lot of collaborating independent companies. This helps create an IT supply chain.
Your average company has hundreds of SaaS suppliers who in turn use hundreds of other cloud companies to help them deliver their services.

### Beyond the company boundary

The new thing that cloud computing brings is sharing between independent companies, interconnecting different, independent providers and automating that. The whole technology architecture now spans the IT supply chain.
This has big governance and security implications. For example, when that collaboration or isolation fails, we cannot escalate these problems to our own CTO or CIO to resolve them. These problems are not confined to a single company anymore. They have to be resolved *between* companies.

Contracts need to fix the allocation of responsibilities, otherwise it is not enforceable. But, who is going to check those contracts? Who needs to make sure that the contracts actually specify those tasks, specify who needs to do them, and specify how to monitor and enforce that. That is a job for procurement and legal, typically.
Because of that, these people (in this case: procurement and legal) need to understand what the service is. And they need to understand which (technical) tasks are not part of that service.

The technical collaboration between companies will only work with proper contracts and management processes.
This can be set up in advance, instead of figuring out how it works later, as is so common inside an enterprise.
And the people whose competence is to review these contracts and set up the service management processes therefore must understand how the technology enables that collaboration.
That is why technology architecture and understanding of technical interfaces is so important for less technical people. And that is also why it can be hard.
The [Certificate of Cloud Security Knowledge (CCSK)](https://cloudsecurityalliance.org/education/ccsk) focuses specifically on how cloud technology architecture has an impact on cloud management, in particular on cloud risk management, and that makes it a great tool for building effective cloud adoption teams spanning diverse disciplines.

A common framework is important. Insufficient understanding delays the whole assessment process, and reduces its quality. As one of my course participants, a legal person, once said:

> When I go into a conversation with a cloud provider I have time for let's say 10 questions. If all these questions go to understanding basic cloud terminology and technology, I have missed the opportunity to talk about the real risk and opportunity for our company.

Even those who are not involved in day to day technology decisions should still have an understanding of it, because in today's world, it does matter to them.
This always reminds me of a World War 1 quote from the French Prime Minister Georges Clemenceau.

> War is too important a matter to be left to the military.
>
>(La guerre! C’est une chose trop grave pour la confier à des militaires.)
