---
title: "Reviewing three firewall pairs end to end and hardening them in one evening"
date: 2026-12-04
draft: false
years: "2023-2026"
categories: ["palo-alto", "certificates", "windows-server", "cisco"]
tags: ["firewalls", "security", "reliability", "change-control", "automation"]
summary: "I reviewed all three Palo Alto firewall pairs against the vendor's own guidance, turned 50+ findings into one ranked change, and applied it site by site in a single evening with no downtime. Earlier I locked domain controllers off the open internet and fixed a firewall certificate nobody else could crack."
---

> **At a glance**
>
> - **Problem:** Six Palo Alto firewalls in three pairs had been built piece by piece and never reviewed as a whole.
> - **What I did:** Reviewed all three pairs against vendor guidance and turned 50+ findings into one ranked change.
> - **Result:** All three pairs hardened in one evening with no downtime, and domain controllers moved off open internet access.

## The problem

Six Palo Alto firewalls, in three high-availability pairs, protect our main sites. They had been built and adjusted piece by piece, and nobody had looked at them as a whole. Three kinds of gap had built up.

- **Who could reach and manage the firewalls.** The management side had grown without a single standard across all six units.
- **Whether anyone would hear when something broke.** Failover, disk, license and tunnel events weren't reaching anyone by email.
- **Whether the backup internet line really took over.** At the main site, if the primary ISP failed upstream, the office would have stayed offline until someone stepped in.

Before that, domain controllers could reach the entire internet. Any process on them, including malware, could call out freely.

## What I built

**Reviewed everything, then checked the headline findings by hand.** I pulled the full configuration and live status of all three pairs with secrets stripped. Four parallel reviews covered the management plane, the data plane, failover and VPN, and monitoring, each against Palo Alto's own guidance. They produced 50+ findings, which I ranked into 12 fixes. I verified the headline findings live before acting. That caught two errors in the review itself: one setting was already on, and the main site's ISP problem was worse than first written.

**One change instead of a dozen tickets.** I bundled the fixes into a single zero-downtime change and wrote a guarded script for it. It does a dry run by default, saves the prior state, reverts automatically if any validate or commit fails, respects HA sync, and commits one item at a time. I applied it in ring order, the least critical site first and the main site last, the same evening.

**What changed on the firewalls.**
- Tighter control over who can reach and sign in to the management side, on all six units.
- Email alerts for failover, disk, license and tunnel events.
- DNS sinkholing for malware, command-and-control and phishing lookups.
- Web filtering at one office that had none.
- ISP health checks, so the main site fails over to its backup line by itself and a second site no longer drops both lines on one upstream hiccup.
- Outbound NAT rules pinned to their own ISP, so departments keep the right public address during an outage.

**Read the after-state live and fixed the side effects within the hour.** I checked traffic, URL blocks, sinkhole hits, alerts and path monitoring at each site. Two side effects came up: an engineering test domain that Palo Alto had miscategorised as phishing (allowed at all three sites, recategorisation requested) and an alert flood from a known harmless monitor error, which I filtered out.

**Earlier: domain controllers off the open internet.** I designed an allow-list for outbound traffic from domain controllers, with default deny, on all three firewalls in one day. Tuning from the deny logs found a trap. The firewall resolved Microsoft's hostnames to different addresses than the controllers did, so some allowed traffic was silently blocked. I replaced those hostnames with published address ranges and service tags.

**Earlier: a "Not Secure" admin certificate.** My team kept reissuing the certificate on a firewall's admin page and the browser kept rejecting it. I inspected what was actually being served and found two separate causes: the internal certificate had no Subject Alternative Name, which modern browsers require, and Firefox keeps its own trust store. I staged a fix through the API for my teammate to review and commit. Each firewall has since had its own certificate instead of sharing one.

## What changed

- **All three pairs reviewed and hardened in one evening, with no downtime** and no user-visible change beyond the new web filtering at one office.
- **The main site now fails over to its backup internet line automatically**, and departments keep the right public address.
- **Someone hears when a firewall fails over, runs short of disk or loses a license.**
- **Domain controllers moved from open internet access to an allow-list** at all three sites.
- **The admin-certificate warning is gone**, and the cause is written down so nobody repeats the search.

## Skills

Palo Alto PAN-OS (HA, NAT, path monitoring, URL filtering, DNS security) · reviewing against vendor guidance · default-deny egress design · certificate and SAN troubleshooting · change scripts with dry run and automatic revert · verifying with live reads · staging changes for a teammate to commit
