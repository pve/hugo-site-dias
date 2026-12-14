---
date: '2025-05-13T09:39:02Z'
draft: true
title: 'The board pitch - draft'
weight: 736
notes: |
    From units-notes/unit-73.md, thinned 2026-12-12:
    Anchor: not the Solvency II scene (already "Why we signed the cloud deal", weight 190).
    Spine candidate: "how to talk to the board" recipe (sources/archive-pre2017-signature-speech-stack-and-board.md).
    - Boards are time- and attention-constrained, not stupid; build the relationship before an incident; no fear tactics.
    - Small/medium/large options with cost versus risk, "sign at the dots".
    - The three questions: "How vulnerable are we? How relevant is this to our business? How do we compare against our peers?"
    Numbers (sources/talk-why2025-zero-trust-bluff.md; second-hand, anonymized UK bank):
    - 95/5/80: "95 percent done plugging the attack surface, you are basically still at zero protection"; instead protect the one server holding ~80% of the value, for 5% of the effort.
      Other harvest used 10%/90% for the same claim: use one split, also in "Retrofitting Zero Trust on an existing application: an illustration" (726).
    - Firewall change took six weeks to six months, worst case GBP 750,000; ~2,000 rules per firewall, "beyond that scale nobody understands it".
    - TODO check, answered: sources/delivery-ccsk2023-online-cohort-patterns.md line 83 tells the same course-at-a-British-bank story as a one-off quote of GBP 700,000 vs "a tick in the box" in cloud.
      Almost certainly one story, two recollections: cite one figure ("about GBP 700,000 to 750,000, second-hand") and do not count it as two sources.
      Unit-37 notes (700,000) refer to the same anecdote.
    Techniques and lines:
    - Paper napkin architecture, "Bob the Builder problem": sketch the minimal secure solution and its residual risk before approving a narrow ask (sources/delivery-cczt1-2024.md).
    - Attacker economics: "he is willing to spend $1,000 ... you make it cost him $10,000" (same source).
    - Post-incident business-impact data "is great data to make the business case for" budget (sources/delivery-ccak2022-online-cohort-patterns.md).
    - Board decision quality, blunt: "scared shitless ... handed the information quite last minute [in] poorly drafted memos" (sources/delivery-ccak14-2024-governance-cohort-mj-interview.md).
    - Contract-penalty game: CISO sets certification penalty above the vendor's own compliance cost; "the penalty should be relevant in the game that we're playing" (same source; confirmed in sources/interview-patric-2024-dutch.md).
    - Procurement vs after signature: "that's gonna cost you another 100k" mock negotiation (same mj-interview source).
    - "Protect the upside": risk management ensures the benefits actually show up (sources/timeless-docker-sessions.md).
    - Gazelle: you only need to outrun the slowest (sources/delivery-aire4-2025-online-22-may.md).
    - MASH triage for which projects to help (sources/delivery-cczt2-2025-online-feb.md).
    Open: forward hint to AI ("What about AI risks?" 740, "Securing agents you don't fully control - draft" 750); backward tie to "Lean risk and economics" (735) and "Risk management at scale - draft" (734).
    Elsewhere: encryption/SDLC flapover diagrams to "Control promises" (720); OHDA logging to "Control through feedback loops" (360); "SLAs are awful" to a contracts unit (Act I/II).
    Reordered 2026 (Act V flow review): closes the opschalen cluster (lean-risk 68, risk-mgmt-at-scale 70 GAP, this unit), right before AI (74/75).
    Needs a backward tie to lean-risk/risk-mgmt-at-scale's economics (the numbers this pitch uses) and, at the close, a forward hint that the next threat (AI) will test this same funding/decision machinery again.
---

walk in with well spelled out risks, a clear connection to business impact, data, a mitigation plan, and measurable targets.

Providing third-party assurance enables the board to deliver on its risk management responsibilities.
