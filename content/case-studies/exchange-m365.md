---
title: "Keeping hybrid Exchange and Microsoft 365 supported, routable and tidy"
date: 2026-12-04
draft: false
years: "2024-2026"
categories: ["exchange-m365", "defender-office", "mimecast"]
tags: ["email", "microsoft-365", "migration", "cleanup"]
summary: "I put the on-premises mail server back in vendor support, fixed application mail that was silently being rejected for about 240 people, traced an executive's full mailbox to a keep-forever retention setting, and finished retiring the old mail-filtering service's leftovers."
---

> **At a glance**
>
> - **Problem:** The last on-premises Exchange server was out of support, certificates were near expiry, and app mail was silently rejected for about 240 people.
> - **What I did:** Brought the server back into support, renewed certificates, fixed the mail routing, and traced an executive's full mailbox to a retention setting.
> - **Result:** Supported and patched again, about 240 people get application mail, and the old filtering leftovers are gone.

## The problem

Our mail lives in Exchange Online, but one on-premises Exchange server remains. It holds no mailboxes. It manages the hybrid setup and relays mail for applications, scanners and copiers. Because nothing visible depended on it, several things had quietly gone wrong at once.

- **The server had fallen out of vendor support.**
- **Its certificates were close to expiring.** A missed one would have broken the trust between the server and Microsoft 365.
- **Application mail to about 240 people was being rejected.** Normal Outlook mail was fine, which is why nobody noticed. Anything relayed through the server to those accounts, such as scan-to-email or system alerts, bounced with "recipient not found."
- **A VP's mailbox kept filling up.** The ticket had been diagnosed as mailbox corruption.
- **Leftovers from the old filtering service.** We had moved mail protection to Microsoft Defender for Office 365, but old policies from the previous mail-filtering service were still in the tenant.

## What I built

**Brought the server back into support.** I wrote the upgrade change to the current supported version of Exchange, including the security update for an actively exploited flaw. My team carried it out in a planned window with a snapshot taken first. Readiness checks caught two missing prerequisites ahead of time, so the window itself was uneventful. The leftover internet-facing rule that nothing legitimate used was removed in a separate change.

**Renewed the certificates in time, and avoided a mistake.** I replaced the certificate Exchange uses to prove itself to Microsoft 365 with hours to spare. The documented next step was to rerun the Hybrid Configuration Wizard. I tested that step first, found it would have broken hybrid authentication, and cancelled it.

**Found why application mail was bouncing.** The 240 accounts were missing the routing attributes that tell the on-premises server the mailbox lives in the cloud. I explained it to the team with a mail-room analogy: the server was looking for a mailbox in the building when it had moved across town, with no forwarding address. I fixed all 240 in one evening with no failures and kept a before-and-after list. The rest were deliberate leftovers. Then I fixed the root cause: new hires were being created without that step, so I wrote the ask and the endpoint team changed their process.

**Traced the full mailbox to its real cause.** A VP had mailbox-full warnings for weeks. I proved the cause from the mailbox's own numbers: an organization-wide retention policy was keeping a copy of every email forever, including deleted mail, in a hidden area users cannot empty. I applied Microsoft's documented fix the same night with no downtime, and connected five earlier tickets from other people to the same cause. Then I checked the mechanics before recommending anything. The obvious fix, deleting the policy, would have purged held mail 30 days later. I recommended "keep for a set number of years, then do nothing" instead, with the legal inputs assembled for General Counsel, and I turned it into the first phase of a Microsoft Purview rollout plan.

**Finished retiring the old filtering service.** I deleted eight leftover anti-spam policies and retagged the default policy so it no longer lets users release their own quarantined phishing. Deleting the old quarantine tag failed its own safety check, which exposed a reference nobody had found. A wider sweep across every policy type found two more, and I repointed all of them before the final delete. The tenant now runs only on Microsoft's own settings, and the configuration matches the documentation.

**Licensing housekeeping.** I moved direct license assignments onto the group, so licenses follow group membership, and designed the reclaim of paid licenses from leavers, which the support team carried out.

## What changed

- **The mail server is supported and patched again**, and its certificates are renewed for years.
- **About 240 people can now receive mail from applications and scanners**, and new hires no longer start out broken.
- **The VP's mailbox is fixed** with no downtime, and the cause became one decision for leadership and Legal instead of six separate tickets.
- **No leftover filtering configuration** remains from the old service.
- Licenses are cleaner and easier to audit.

## Skills

Exchange hybrid architecture (routing attributes, connectors, authentication certificates) · Exchange Online and Defender for Office 365 policy · Microsoft Purview retention and archiving · mail-flow tracing · certificate lifecycle · licensing analysis · change planning with rollback · delegating with clear steps
