---
title: "Taking Active Directory from a risk score of 100 to 71, and keeping it tiered"
date: 2026-12-04
draft: false
years: "2024-2026"
categories: ["ad-ds"]
tags: ["identity", "security", "kerberos", "least-privilege"]
summary: "I cut our Active Directory health-scan score from 100 to 71 (lower is better) with a tiered admin model and a krbtgt double rotation, then kept going: everyday accounts lost their write rights, and 39 misplaced computers went back to the right site."
---

> **At a glance**
>
> - **Problem:** An Active Directory health scan scored us 100 out of 100 (critical), with admins doing daily work on all-powerful accounts.
> - **What I did:** Built a tiered admin model, rotated the domain's master Kerberos key twice, and stripped write rights from everyday accounts.
> - **Result:** Score down from 100 to 71, each point traced to a fix, and recurring SharePoint authentication outages stopped.

## The problem

In early 2026 a PingCastle scan, a free tool that grades Active Directory health from 0 to 100 where lower is better, scored us **100 out of 100, critical.** The worst category was privileged accounts.

- **IT admins used all-powerful accounts for everyday work.** One phished login would have meant the whole domain.
- **The domain's master Kerberos key had not been rotated in over a year.** The krbtgt account signs every Kerberos ticket. A stale key means any ticket an attacker ever stole keeps working.
- **Kerberos settings had aged.** Older service accounts had no modern encryption set, which collided with a Windows hardening update and caused recurring SharePoint outages.
- **Privilege had built up in small ways.** Everyday accounts with rights they did not need, and computers sitting in the wrong organizational unit (OU) so site policies missed them.

## What I built

**A tiered admin model.** I split each IT person into separate accounts by what they touch: one for the cloud, one for the domain controllers, one for member servers, and one for daily work like email. A compromised daily account can no longer reach the domain. I piloted it on my own accounts first, then validated the rollout and found it incomplete: a couple of accounts were still in groups they should have left. I fixed those the same day and set the domain accounts so they cannot be delegated to other services.

**A krbtgt double rotation.** The krbtgt password has to be reset twice, with a wait longer than the maximum ticket lifetime in between, so existing tickets keep working during the switch. I set the account's encryption types first, reset it on all ten domain controllers, waited 32 hours, and reset again. All controllers agreed within seconds and nothing went down. It also fixed the SharePoint Kerberos errors at the root, so they stopped without further reboots. One backup tool needed a manual service restart afterwards, which I had planned for. We have since put the rotation on a six-month schedule, and my team carried out part of the latest one.

**Proof of what moved the score.** I compared the embedded data in the February and May scan reports to show exactly which work cleared which rule: the key rotation, the delegation setting on the admin accounts, and removing two admin accounts from groups they did not belong in. I also reported what got worse and what did not move, in a briefing for leadership. Privileged groups dropped 29 points, taking the overall score from 100 to 71 by late May.

**Took write rights off everyday accounts.** On the first day of our rule against using the domain-admin account for routine work, a teammate said they would fall back to it when their normal admin account failed to move a computer out of the inactive OU. I traced the gap, delegated just the rights needed to the right admin group (no full control, after a security review flagged shadow-credential and delegation risks), and proved it with a real move. Then I found that a group gave four people's everyday accounts the ability to reset any user's password in the OUs holding every user account. I confirmed the admin accounts already covered every one of those rights and removed the old entries the same evening, with backups and a tested rollback. A phished everyday login can no longer reset other people's passwords or take over computer objects.

**Put 39 computers back in their real site OUs.** When a power cut took out one office, I found its OU held 6 of the roughly 35 PCs actually used there, so any policy for that site would miss most of them. I built a repeatable finder: every enabled computer in AD joined to 30 days of Defender network data, matched against a subnet-to-site map. Sign-in addresses were useless because every site exits through shared addresses, so the subnet data was the reliable signal. It flagged 42 PCs. I moved 39 that night, testing one per batch and reading every move back, and held the rest for a design decision. The finder is saved, so drift can be checked on demand instead of discovered in an outage.

## What changed

- **The scan score went from 100 to 71**, with each point traced to a specific fix.
- **Every domain controller's krbtgt key is fresh**, with a recurring six-month rotation.
- **Daily accounts hold no domain privilege**, and Tier 2 accounts can no longer change user accounts or computers across the company.
- **Recurring SharePoint authentication outages stopped.**
- **Site policies now reach the machines at each site**, because the computers are where the network says they are.

## Skills

Active Directory security design (tiering, delegation, ACLs, protected users) · Kerberos internals (krbtgt, key versions, encryption types) · PingCastle interpretation · AD delegation with SDDL backups and rollback · KQL across Defender tables · joining data from AD, Sentinel and a network inventory · safe bulk changes (test first, read back, rollback list) · briefing leadership with evidence
