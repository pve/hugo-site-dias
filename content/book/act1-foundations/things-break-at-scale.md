---
date: '2025-04-16T21:16:12Z'
draft: false
title: 'Things break at scale'
weight: 51
notes-closed:
    - "[ ] P1? (risico) — Vier benoemde post-mortems met menselijke oorzaak in één zin: 2011 AWS EBS (netwerkwijziging → re-mirroring-storm), 2012 Azure schrikkeljaar (certificaten 'geldig tot 29 feb'), 2017 GitLab (productie-DB gewist, alle vijf backupstrategieën bleken stuk), 2017 AWS S3 (routinecommando nam te veel capaciteit weg) — grootste gat in de unit (sources/archive-2019-ernw-outage-case-studies.md)"
    - "[ ] P1? (organisatie) — Het ontbrekende verhaal over schaal die organisaties breekt: incident-bridge-calls van dagen met 15-20 mensen, 'seagull management'; kies de versie van Donal Hanley (dag-lange call, incident van vier weken) en stapel niet (sources/delivery-ccsk155-2024-online-sept.md, -ccsk157-2025-online-jan.md, -ccsk159-2025-online-may.md)"
    - "[ ] P2? (risico) — GitLab-les: niet het wissen was de fout, maar pas bij nood ontdekken dat het vangnet niet bestond ('test the restore methods')"
    - "[ ] P2? (haak) — 4 oktober 2021, wereldwijde Facebook/WhatsApp/Instagram-BGP-storing, als haak voor de afhankelijkheidsketen eigen apparatuur → ISP → DNS → routering → provider (sources/delivery-pvib-2022-cloud-dependency-evening.md)"
    - "[ ] P2? — Netflix: gemiddelde levensduur van een server ~30 uur, bij de bestaande Cockcroft-regel (sources/delivery-ccsk155-2024-online-sept.md)"
    - "[ ] P2? (organisatie, governance) — '10X or 100X the size, but not 10X the auditors': schaal dwingt ook automatisering van governance af; verlengt de slotalinea (sources/oudemeuk-ccak-scale-problem.md)"
    - "[ ] P2? (persoonlijk) — Eigen incident: capture-the-flag met 120-130 deelnemers, connection pool van de database liep over, live opgelost met één configwijziging en een Argo CD-rollout (sources/delivery-ccak12-2024-brian-session-content.md)"
    - "[ ] P2? (risico) — Gmail 2009: throttling die het systeem moest beschermen veroorzaakte de congestie zelf (sources/oudemeuk-gmail-outage-engineering-scale.md)"
    - "[ ] P3? (risico, isolatie) — Geautoriseerde pentest (klant A naar klant B) bereikte per ongeluk een live klant C buiten scope; versterkt het grensthema van unit 7"
    - "[ ] P3? (beeld) — Foto treinongeluk Gare Montparnasse 1895 als opener of pull-quote (sources/image-catalog-train-wreck-montparnasse.md)"
    - "[ ] P3? (infrastructuur) — DNS Made Easy DDoS augustus 2010: ook 300+ niet-betrokken sites werden trager; nevenschade van gedeelde infrastructuur (sources/oudemeuk-dns-attack-collateral-damage.md)"
    - "[ ] P3? (risico) — Uptime stroomnet (99,996%) tegenover bankwebsites (99,8-99,967%): misplaatste risico-investering; getallen gedateerd (sources/oudemeuk-dual-power-uptime.md)"
    - "[ ] P3? (waarde) — Jim Gray / Terraserver: ~350 microdollar per pagina (2004) tegenover ~64 op Google-schaal, schaalvoordeel ~factor 100 (sources/oudemeuk-cost-of-a-web-page.md)"
notes:
    - "Verplaatst vanuit units-notes/unit-13.md (2026-10-27); omgezet naar checklist 2026-11-29. De oude notes noemden weight 130; de unit staat nu op 51"
    - "Stand: stevige unit (Google-clusterfaalcijfers, Backblaze 2024, Cockcroft 'Size breaks hardware', Dean over goedkope hardware, slot over schaal die organisaties breekt); de harvest levert benoemde incidenten, scherpere getallen en het ontbrekende organisatieverhaal"
    - "Prioriteiten zijn een voorstel van Claude: de oude triage zette vrijwel alles op 'highly relevant'; P1? volgt de twee gaten die die triage zelf aanwees"
    - "Redundantie: de Cockcroft-regel en 'not your daddy's datacenter' zijn bevestigd en geland, niet opnieuw toevoegen; van de vier bridge-call-verhalen er één kiezen"
    - "Overige harvest, nog niet als item (sources in units-notes/unit-13.md en candidate-edits): beeld 'tipping points' (hond op wip); open vraag 'Can anyone think of a way to beta test systems of this size?'; 'Google solved the hard part: duplication over a large distance'; YouTube/Velocity 2011 'honest about the mistakes'; 'Joe R. SME running secure IT in his closet?' (ook unit 68); Zero Trust 'breaking things at the DIA, and that's good' (ook unit 68); Netflix doodt VMs in 'bad neighborhoods' (voorloper chaos engineering); open vraag hoe AWS/Azure capaciteit vooruit plannen"
    - "Maybe relevant (niet als item): cloud-supply-chain-getallen en '10X data/threats in 5 years' (ook unit 74); compliance-workload-schaal (unit 71); fastfoodketen 2.500 restaurants/~10.000 machines; Fashiolista-loadtest; Boekarest-OpenStack-logvolume en Spotify-routers; vendor-ontkenning tijdens incident; container-schaal- en deploy-tijdlijndiagram (unit 10); schaalgetallen SaaS/Git (unit 56); IPv4-uitputting; consolidatie-risicolijst (unit 12); serverless-misvatting (unit 72); AWS ELB-screenshot (unit 63); containerschip-rampfoto's (unit 71)"
    - "Afgewezen in oude triage: Kubernetes storage classes, 'this does not scale'/schedulers, 'not your daddy's datacenter' (unit 7), hybrid-cloud-terminologie (unit 10), 'invisible hardware churn' (unit 6)"
---

Computers are terribly reliable, in general. Today's computer systems execute millions, even trillions, of instructions each second, with an error rate that is inconceivable in other technologies. Yet, if you have hundreds of thousands of machines, you do need to take care of failures.

In the early days of Google growth I read an [article about their error numbers](https://www.cnet.com/culture/google-spotlights-data-center-inner-workings/)
(a Google cluster has several thousands of machines):

> In each cluster's first year, it's typical that 1,000 individual machine failures will occur; thousands of hard drive failures will occur; one power distribution unit will fail, bringing down 500 to 1,000 machines for about 6 hours; 20 racks will fail, each time causing 40 to 80 machines to vanish from the network; 5 racks will "go wonky," with half their network packets missing in action; and the cluster will have to be rewired once, affecting 5 percent of the machines at any given moment over a 2-day span, Dean said. And there's about a 50 percent chance that the cluster will overheat, taking down most of the servers in less than 5 minutes and taking 1 to 2 days to recover.

A [2024 report](https://www.storagereview.com/news/backblaze-2024-drive-stats-hard-drive-failures-drop-as-high-capacity-models-take-over) puts storage drive failure rates at about 1.35% per year.
With thousands of drives, failure is not an option, but a certainty.

These look like interesting considerations for both hardware and software planners.

Adrian Cockcroft, while he was CTO of Netflix around 2010, summed it up as:

>Size breaks hardware

No matter how good your hardware is, if it becomes big enough, it breaks. In his view you therefore need to solve reliability problems in software, not in building better hardware.

As Google say:

> Our view is it's better to have twice as much hardware that's not as reliable than half as much that's more reliable, Dean said. You have to provide reliability on a software level. If you're running 10,000 machines, something is going to die every day.

The business case for this is that you will have to invest in software for reliability.
Once you have done that, the hardware reliability no longer matter, within certain bounds, and you are financially better off with cheaper hardware.

The next thread of thought then becomes on which software level you can best provide that reliability. At Google a core technology for that was Map/Reduce, which is a "middleware" software layer on which resilient applications can be build.
We'll cover that in another unit.

Finally, scale does not only break hardware, but also organizations.
For example, a task that takes half a day every week can be done by a single person. When the volume increases tenfold, this becomes a fulltime job.
When the volume increases a hundredfold, you need a small department to do it, and with that comes a whole range of coordination and management tasks.
That introduces a lot of communication overhead.
Without being compensated with economies of scale, this can make the task too expensive to do.
