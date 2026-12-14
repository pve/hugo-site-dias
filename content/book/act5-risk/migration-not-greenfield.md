---
date: '2026-07-23T00:00:00Z'
draft: true
title: 'Migration, not greenfield - draft'
weight: 820
notes: |
    From units-notes/unit-82.md, thinned 2026-12-12:
    Quote: "Application migration is basically just disaster recovery in slow motion... even if it's in slow motion, it's still a disaster. Who's witnessed an application migration that worked completely according to plan?" Recurs in three deliveries (sources/delivery-ccsk2021-online-cohort-patterns.md, CCAK6/CCAK9). Fits migration mechanics and parallel running.
    Quote: "If there is no business reason to move your application to the cloud, then don't do it" and "never seen a positive business case for moving an application unchanged to a new platform" (sources/oudemeuk-omkatten-why-not-move-your-application-to-the-cloud.md, sources/oudemeuk-why-not-move-to-cloud.md).
    Use as the general rule next to the DiNum worked numbers in "The board pitch - draft" (736); minimum driver is a forced platform/version upgrade.
    Migration task checklist: partner, contracts (feasible above a couple of dozen seats), identity/SSO across AD/LDAP and several clouds, app-store policy, migrate, decommission old fileservers, retrain users (sources/oudemeuk-move-to-google-apps-o365.md).
    Change drivers checklist: severe functionality shortage, user-base growth, broader/mobile access, risky or absent disaster recovery (same omkatten source).
    Contrast only: "cloud-native" apps (analytics on data already there, Xerox CloudPrint); primary home "Multiple ways to go cloud" (280).
    Still open: DiNum cost/saving figures live in TODO.md; the 2.5M-workplaces figure needs a source.
---

<!-- NOTES DRAFT — unit 82 in book-sequence.md; chapter already specified in TODO.md ("chapter on change — migration, not greenfield"). Not prose yet. Renumbered 2026-08-02 from unit 83 (Act V flow review — swapped with organising-markets, now unit 83). -->

## Thesis

The autonomy controls (81) describe the destination; almost nobody starts from an empty field.
This chapter covers the transition *out of an existing dependency* — which is a change-management problem first, an economics problem second, and a technology problem third, in that order.

## Position in the arc

Directly after the existence proofs (81a): the individual actor's exit from dependency, before organizing markets (83) — the collective lever — follows.
Feeds unit 73 (the board pitch): the business-case numbers below are the worked example that unit needs.

## Anchor case (from TODO.md): the French sovereign-IT / DiNum migration

2.5 million civil-servant workplaces moving Windows → Linux.
Structure the chapter along its lessons:

- **Political mandate at the top**: cabinet-level decision and sustained support; without it, the first budget cycle kills the migration.
- **The business case**: licence cost vs migration cost vs annual saving — run the honest numbers, including the years where the migration costs more than it saves; this is the unit-73 material.
- **The human factor is the biggest obstacle**: resistance to behavioral change outweighs technical difficulty; countermeasures that worked — training, hotlines, in-office workshops, product champions.
- **Migration mechanics**: legacy and non-cloud-native applications; containerize vs rewrite as the recurring engineering decision (pros and cons, per the book's style rule).
- **An internal mandate with a deadline** — "no exceptions" — because every exception becomes a precedent and a permanent parallel system.
- **Parallel running** to protect critical services during the transition; time-boxed, or it becomes the new steady state.
- **The exemplary role of government**: lead by example; the credibility of asking others to move rests on having moved yourself.

## Further content notes

- Generalize beyond the case: the same seven beats apply to a SaaS exit, a cloud-provider switch, or a database migration — show the mapping in one table or list.
- Campbell note: this is the reader-as-hero's road of trials in miniature; write the beats as the order in which pain arrives, not as a checklist of virtues.
- Cross-references into digital-autonomy-controls (81): the intro framing sentence is already placed there ("I write about that in this book's chapters on change"); the deep-link at the end of *Building expertise* is still TODO — resolve both when this chapter lands.
- Deterrence closing (callback 32a/81): a rehearsed, costed migration you *don't* execute is still valuable — it is the credible exit that changes your provider's behavior.

## Persona check

- Neil: gets the seven beats as the skeleton for a migration proposal that survives a board.
- Maria: gets the mechanics section — containerize vs rewrite decided per application on her own diagram.

## Sources

- TODO.md chapter spec (authoritative; keep in sync); the French DiNum case details as gathered there.
- Cloud-adoption training logs once collected: real migration debates per the harvest map.
- Fact-check before publishing: verify the DiNum case numbers and current status; the 2.5M-workplaces figure needs a source.

## Open questions

- Title check: "Migration, not greenfield" states the constraint; alternative "The way out is through" states the promise — decide in the title pass.
