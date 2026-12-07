---
date: '2026-12-07T00:00:00Z'
draft: false
title: 'Read the architecture before you sign'
weight: 555
aliases:
    - /book/act5-risk/lawyers-need-understand-tech/
    - /book/act5-risk/new-skills-needed/
notes: |
    Loose end (shuffle 2026-12-07): still opens with "Cloud is too important to leave to technical people"; put the no-one-to-escalate-to thought up front.
    Loose end (shuffle 2026-12-07): "Cloud computing ... not that much new technology" follows the paragraph on students without a lead-in.
    Merged on 2026-12-07 from lawyers-need-understand-tech and new-skills-needed, moved from Act V to Act IV.
    Texts are placed one after the other, not yet edited into one; the section "What is technology architecture?" was dropped, except three points restored before "Beyond the company boundary" (little new technology, APIs and identity make the supply chain, hundreds of suppliers).
    Bridge: buck-stops builds the escalation ladder and governance-example shows it working inside one company; here the ladder ends: between companies there is no one to escalate to, only a contract arranged in advance.

    Older notes, lawyers-need-understand-tech:
    Besluit 2026-12-02 (sessie "shuffle", balans Act V): niet verplaatsen, maar samenvoegen met new-skills-needed.md (weight 733) tot één unit van ~600-700 woorden.
    Reden: beide hebben dezelfde stelling (niet-technische professionals moeten cloud begrijpen), dezelfde supply-chain/contractgrens-redenering en dezelfde "te belangrijk om aan technici over te laten"-slotgedachte.
    Verhuizing naar Act III (profession-changes) is bekeken en afgewezen: die unit gaat over AI-coding (coder vs engineer), een ander onderwerp.
    Behoud hier: de shared-responsibility-vraag ("wie patcht het OS bij IaaS?") en het citaat van de juridische cursist.
    Reordered 2026 (Act V flow review): pulled out of the old 72/72a/72b/72c controls-cluster, now paired with 78 (new-skills-needed) as a skills sub-cluster, right after DaRiCo (69) and before the opschalen cluster (68/70/73).
    Reason: this unit's real thesis is lawyer/procurement skills, not "contracts as controls" — it never needed to sit immediately next to Controls (72).
    Open: rewrite the opening so it bridges from DaRiCo/skills rather than implicitly assuming the reader just came from 72's control-as-promise framing.
    Order vs. 78 — opgelost 2026-11-12: weights bevestigen de kandidaat-volgorde (dit unit 732, new-skills-needed.md 733 — lawyer-specific staat al vóór general cloud-skills).

    Older notes, new-skills-needed:
    Besluit 2026-12-02 (sessie "shuffle", balans Act V): samenvoegen met lawyers-need-understand-tech.md (weight 732) tot één unit van ~600-700 woorden.
    Schrappen: sectie "What is technology architecture?" (resource pooling, virtualization, APIs). Dat staat al in act1-foundations/cloudcomputing.md en is dubbel.
    Behoud: "Beyond the company boundary" (problemen worden tussen bedrijven opgelost, niet bij de eigen CTO) en de CCSK/CCSP-context.
    Verhuizing naar Act III (profession-changes) is bekeken en afgewezen: die unit gaat over AI-coding, een ander onderwerp.
    Let op bij het samenvoegen: de bestaande notes hieronder (retitel naar cloud-general, forward-pointer naar AI-units 74/75) blijven open.
    Reordered 2026 (Act V flow review): paired with 72c (lawyers-need-understand-tech) as a skills sub-cluster, right after DaRiCo (69), before the opschalen cluster (68/70/73) and before AI (74/75).
    Scope is mostly cloud-general skills, not AI-specific — consider retitling to make that explicit, since AI (74/75) now reads as a later, deeper-dive application of the same skills gap, not a restatement.
    Add a forward-pointer to 74/75 (AI) at the close, naming it as the next, sharper instance of this gap.
    Order vs. 72c — opgelost 2026-11-12: weights bevestigen de kandidaat-volgorde (72c = lawyers-need-understand-tech.md, weight 732, staat al vóór dit unit, weight 733).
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

Understanding the technical architecture of digital infrastructures is critically important, in particular for *non-technical* professionals.

I have spent more than a decade educating people on cloud security, for example through certifications such as the [Certificate of Cloud Security Knowledge (CCSK)](<https://www.clubcloudcomputing.com/ccsk/>), organized by the Cloud Security Alliance (CSA), and the [Certified Cloud Security Professional (CCSP)](<https://www.clubcloudcomputing.com/ccsp/>), as organized by (ISC)2.
These bodies of knowledge cover a lot of ground, and most of it is related to digital infrastructures at scale.

My students come from many different backgrounds, each bringing with them a unique set of experiences that color their understanding of the way the cloud is managed and controlled.
This is the reality in practice, because secure cloud adoption is a team sport where diverse backgrounds count in order to reduce the risk to organizations.

Cloud computing, in my opinion, does not have that much new technology. Most of the technology we have today was already in existence before the advent of cloud computing.

Technologies such as APIs and federated identity management allow the cloud to be made up of a lot of collaborating independent companies. This helps create an IT supply chain.
Your average company has hundreds of SaaS suppliers who in turn use hundreds of other cloud companies to help them deliver their services.

### Beyond the company boundary

The new thing that cloud computing brings is sharing between independent companies, interconnecting different, independent providers and automating that. The whole technology architecture now spans the IT supply chain.
This has big governance and security implications. For example, when that collaboration or isolation fails, we cannot escalate these problems to our own CTO or CIO to resolve them. These problems are not confined to a single company anymore. They have to be resolved *between* companies.

The technical collaboration between companies will only work with proper contracts and management processes. This has to be set up in advance, instead of figuring out how it works later, as is so common inside an enterprise. And the people whose competence is to review these contracts and set up the service management processes therefore must understand how the technology enables that collaboration.
That is why technology architecture is so important for less technical people. And that is also why it can be hard.
The CCSK body of knowledge focuses specifically on how cloud technology architecture has an impact on cloud management, in particular on cloud risk management, and that makes it a great tool for building effective cloud adoption teams.

Even those who are not involved in day to day technology decisions should still have an understanding of it, because in today's world, it does matter to them.
This always reminds me of a World War 1 quote from the french Prime Minister Georges Clemenceau.

> War is too important a matter to be left to the military.
>
>(La guerre! C’est une chose trop grave pour la confier à des militaires.)
