---
date: '2026-12-15T00:00:00Z'
draft: false
title: "By the time you notice"
weight: 365
notes: |
    Facts checked 2026-12-30 (author satisfied). Left as is by the author: "finally somebody noticed" (AWS acted within hours, per the post-mortem), AWS/LLMs not expanded, "unreleased OpenAI model" (it was two models).
    Thesis candidate (to be confirmed): the people who see the problem are rarely the people who can act. First to notice is often an outsider: fits Horizon (subpostmasters) and Hugging Face (noticed before OpenAI did), not AWS. Not proven.
    Tone and flow checks pull against each other (signposts and bridges vs. exploration). Flow won on: "Here are three cases", the AWS-to-AI bridge, the noticing sentences in the opening. Tone points still open: Horizon has no human in it; AWS middle is technical; "harness" and "zero-day" unexplained; closing questions generic, last one is a new thought; "At some point humans need to intervene" reads as a lesson. No bridge to Act IV yet ("when you do notice, who can stop it?", TODO step 14).
    Open: first-hand story from the author; persona check.

    Sources checked by the author 2026-12-30, good enough. Remaining doubts, if ever needed (secondary reports differ on dates):
    - OpenAI, 21 July 2026: https://openai.com/index/hugging-face-model-evaluation-security-incident/ (read 2026-12-30: no direct internet in the evaluation; zero-day in Artifactory, a package registry cache proxy; two models, GPT-5.6 Sol and a pre-release model).
    - Hugging Face, "Security incident disclosure" (16 July) and "Anatomy of a Frontier Lab Agent Intrusion" (27 July): https://huggingface.co/blog/security-incident-july-2026 , https://huggingface.co/blog/agent-intrusion-technical-timeline . Timeline unverified: OpenAI first signals late May, intrusion 11-13 July, OpenAI aware about 18-21 July.
    - AWS post-mortem, 29 April 2011 (read in full): https://aws.amazon.com/message/65648/
    - Horizon: Post Office Horizon IT Inquiry, report July 2025 (at least 13 suspected suicides; about 900 to 1,000 prosecuted). Not read first-hand.
    - Published post posts/open-escape.md says "jump host"; OpenAI describes an exploited proxy. Author decides whether to correct.
    - The 2.5 hours in older notes belong to another incident (OpenAI training agent via DNS), not this one.

    Reserve cases, not used (check each against the source):
    - Atlassian, April 2022: deletion script fed site IDs instead of app IDs; 883 sites, 775 customers, up to 14 days. "Our internal monitoring did not detect an issue because the sites were deleted via a standard workflow." https://www.atlassian.com/engineering/post-incident-review-april-2022-outage
    - GitLab, 31 January 2017: backups failing silently, "The S3 bucket was empty." About 18 hours down. https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
    - Commonwealth Bank 2012-2015: a new transaction code never reached the automated report; 53,506 reports missing; the regulator noticed. https://www.asx.com.au/asxpdf/20180604/pdf/43vj4wf1w0fym0.pdf
    - Washington State prisons 2002-2015: sentence software released people early; a victim's father phoned in December 2012. https://governor.wa.gov/sites/default/files/2022-11/2016-02-25_DOC_Report.pdf
    - UK Police National Computer 2021: weeding code deleted 112,697 person records. https://data.parliament.uk/DepositedPapers/Files/DEP2021-0433/PNC_Independent_Review_Summary_of_Lessons_Learned_Report.pdf
    - Google CDN diskerase (SRE book): empty machine list read as "everything". https://sre.google/sre-book/automation-at-google/
    - The checker itself failed: Knight Capital 2012 (97 unread error mails; SEC order https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf), Citigroup 1999-2014 (SEC order https://www.sec.gov/files/litigation/admin/2016/34-78291.pdf), CrowdStrike 2024, Equifax 2017 (disputed), 2003 blackout.
    - Automation amplifies itself: AWS DynamoDB DNS October 2025 (https://aws.amazon.com/message/101925/), Azure leap day 2012, Cloudflare November 2025, Google network June 2019.
    - The script does what it was told: Kyoto University 2021 (77 TB), Azure DevOps Brazil 2023, Google Cloud and UniSuper 2024, Salesforce Pardot 2019, GitHub 2010, Steam for Linux 2015.
    - Believed over people: Robodebt, Michigan MiDAS.
    - AI agents (second-hand or vendor reports): OpenClaw inbox deletion while stop commands failed; Replit agent deleted a production database; Cursor agent deleted PocketOS database and backups.
    - First-hand, small: Claude made up Raspberry Pis (post vibe-opsing); test agent said it could not read its API keys but could (post agent-self-aware); course chatbot defined "CDR" as "Cloud Data Retention". Wiki: Digital Infrastructures/2026/CSA EMEA Zurich okt/AgenticSecCourse/wiki/incidents/.
    - Do not use as told: NHS breast screening 2018 (the review rejects "algorithm silently skipped women"); AWS Kiro outage as an agent failure (disputed by Amazon).
    - Act IV, not here: The Sorcerer's Apprentice (failure to stop, a question of power): Goethe, "Der Zauberlehrling" (1797); Dukas (1897); Disney, Fantasia (1940). See TODO step 14.
---

Automation promises us power, for better or worse.
It can do in minutes what teams take weeks or months to do.
It can create unforeseen and undesired results much quicker, too.

To prevent unwanted results, feedback loops are the tool of choice.
But to control a system that moves fast, and at scale, the feedback loops have to match that speed and scale.
Noticing problems becomes much harder.

What happens if we don't notice, and we are left with just the automation?

Here are three cases where automation went wrong.

### The Post Office fraud accusation

In 1999 the British Post Office started using a bookkeeping and cash management system called Horizon.
It had its share of bugs and execution errors, manifesting themselves as shortfalls in the accounts of subpostmasters, resulting in them being accused of fraud.
Hundreds of subpostmasters were prosecuted for fraud, leading to bankruptcies, imprisonment, and even suicides.

The incidents were noticed quickly, the underlying problem wasn't, and it took 15 years to resolve.
Nobody noticed the pattern across the scale that the automation worked on. 
A bit more oversight would have helped, but too many people trusted the automation.

### The AWS meltdown

In 2011 an update to a network in an AWS Availability Zone was meant to add capacity, but in the process it routed the traffic to a slower secondary network.
As a result some of the storage nodes that serve running machine instances got stuck.
Think of that as the hard disks of your servers, except they are connected over a network.
That storage needs to be replicated over the network.
The network got overloaded, and as a result, the replicas were believed to be out of sync, and a process kicked in to create new replicas.
Unfortunately, that quickly exhausted the available resources, which caused even more replicas to fail.
AWS called this a "re-mirroring storm".
From being a bit overloaded, the Availability Zone became seriously overloaded.

Now virtual machines got stuck, and finally somebody noticed.
Lots of websites went offline.
It took many days for AWS to recover, and a few clients permanently lost some data.

So the system to recover from a problem automatically turned around and became a problem itself.
At some point humans need to intervene.

Once AI came on the scene, it brought automation to the next level as our third case illustrates.

### The alleged AI escape

In 2026, an unreleased OpenAI model allegedly 'broke out' and 'escaped into the wild' from its 'highly isolated sandbox' and then hacked Hugging Face.
The story was all over the internet warning about the power of current day LLMs.
But the suggestion that the model started to run in another data center is wrong.

What happened is that the model told its harness how to use tools to gain access beyond a sandbox within which
it was supposed to be confined.
It used those tools to exploit a zero-day vulnerability and gain access to the internet.

That sandbox's isolation failed, and it took a few days for people to notice.

### Noticing in time

How do you know when the automation goes wrong?
Will you know in time?
Is the human feedback loop working?

And even if the human is involved, do they know what to do?
