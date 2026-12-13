---
title: "Making Defender for Endpoint enforce, not just watch"
date: 2026-12-04
draft: false
years: "2024-2026"
categories: ["defender-endpoint", "intune", "sccm"]
tags: ["endpoint", "security", "automation", "device-management"]
summary: "I moved attack-surface rules from log-only to blocking across the company's PCs, gave developers their own rule set so exceptions stopped weakening everyone else's, traced a stalled disk-encryption rollout to one policy setting, and replaced a false 'compliant' on Macs with a real test."
weight: 1
---

> **At a glance**
>
> - **Problem:** Defender was installed everywhere but mostly only logging, and every exception loosened the rules for the whole company.
> - **What I did:** Moved the key attack-surface rules from audit to block, gave developers their own rule set, and replaced a false "compliant" on Macs with a real test.
> - **Result:** Credential theft, web shells and unknown programs are now blocked on company PCs, and the shared exclusion list can finally shrink.

## The problem

Defender for Endpoint was installed almost everywhere, but a lot of it was only watching. An installed security tool that logs and never blocks looks fine on a dashboard and protects very little.

- **The best rules were in audit mode.** Attack surface reduction (ASR) rules are Microsoft's built-in "block the moves attackers make" rules: stealing credentials from memory, dropping web shells, running unknown programs. Ours only logged what they would have blocked.
- **Every exception widened the gap.** Once rules start blocking, legitimate software gets caught. Each fix was a company-wide exclusion, so one developer's build tool loosened the rules on every PC.
- **Disk encryption had stalled and nobody could say why.** A help desk ticket about one BitLocker recovery prompt turned out to be a symptom of a bigger question: why were so many workstations not encrypted?
- **Macs reported "compliant" without being tested.** There was no compliance policy for Macs at all, so Intune's default stamped every one of them as passing.

## What I built

**Measured before blocking.** I analyzed a month of audit data, more than 55,000 events, to see what each rule would actually break. I built per-rule exclusions for the real business software involved (monitoring tools, mail and SharePoint servers, manufacturing and engineering applications) and deliberately did not exclude core Windows processes, documenting that as an accepted trade-off.

**Turned the rules on.** The first five rules moved to blocking across the company's PCs in April. That one change moved our Microsoft Secure Score by more than 30 points in a day and put us well above the peer average. Later I caught Microsoft adding its own new controls to the score and refused to report that as our progress, because it wasn't.

**Kept it in blocking mode without breaking people.** I worked the exception queue myself, one counted change at a time through the Graph API. Some cases took real digging. One finding came from showing that the blocks on a tool came from our own inventory software scanning old copies on backup drives, so the right answer was no exception at all. In another, file exclusions could not work because the blocked file changed its name on every run, so I removed that one rule for two named devices and left everyone else untouched. Blocks on developer builds fell about 95% between June and September.

**Gave developers their own ring.** By November every developer block had been fixed with a company-wide exclusion, and the list had grown by about a dozen entries. I created a separate rule set for developers as an exact copy of the standard one, with a single difference: the "unknown program" rule runs in audit. I seeded it from 30 days of real block data (15 PCs), cut it over in an order that never leaves a PC without protection, and kept the rollback to one step. I also found that a second copy of the policy had fallen 13 exclusions behind the main one, so I rebuilt my exclusion script to update every copy and keep them in sync. The rule for the help desk is now simple: a developer's own build being blocked means add the PC to the ring, never a company-wide exclusion. The endpoint team handles day-to-day requests from a knowledge-base article I wrote for them.

**Found the real cause of the encryption gap.** The investigation started with proving a negative: I searched the full 30-day Defender history and showed nobody had turned encryption off on the reported machine. Then I went through the policy. It told Windows to encrypt silently but also said standard users may not start encryption, and per Microsoft's documentation that second setting means Windows will not try at all. The machines were waiting for an administrator to sign in, which never happens on a standard user's desktop. The policy had been left from an earlier setup. I also read the documentation closely enough to see the fix might behave differently on our join type, so I designed it as a 10-machine pilot first. Along the way I corrected three mistakes in my own analysis, including a briefing already sent to leadership, before anyone outside IT found them. I wrote up the remaining devices by blocker and handed the work to the support team as step-by-step tickets.

**Made Mac compliance real.** I built a Mac compliance policy through the Graph API (disk encryption, firewall, Gatekeeper, system integrity protection, password rules) and a Gatekeeper profile. Before turning it on I checked that no Conditional Access policy depended on device compliance, so there was no risk of locking Mac users out. I also noticed the API had accepted one setting and quietly thrown it away, so I read the policy back rather than trusting the success message, and fixed it.

## What changed

- **Blocking, not logging**, on the rules that stop credential theft, web shells and unknown programs, across the company's PCs.
- **Developer exceptions no longer widen the whole company's rules.** The shared exclusion list stopped growing and can now shrink.
- **The encryption investigation found one reversible cause** instead of an open-ended compliance problem, and turned it into a scheduled change with a small pilot first.
- **Mac compliance now reflects a real test** instead of a default.
- The team has a written process for exceptions, so day-to-day blocks do not wait on me.

## Skills

Defender for Endpoint (ASR, advanced hunting in KQL) · Intune policy design, cloning and assignment filters · Microsoft Graph automation with read-back verification · BitLocker policy internals · macOS compliance and Gatekeeper · risk-based exception handling · Secure Score analysis · pilot design with rollback · writing steps a support team can run
