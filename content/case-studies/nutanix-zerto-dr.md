---
title: "Stopping an unneeded cluster expansion and closing a hidden disaster-recovery gap"
date: 2026-12-04
draft: false
years: "2023-2026"
categories: ["nutanix", "zerto", "rubrik", "vmware-vsphere"]
tags: ["backup-dr", "virtualization", "capacity", "cost"]
summary: "I stopped a planned expansion of our main server cluster by checking what it was meant to house (an empty backup VM), then reversed my own deployment. Separately, I found 15 production servers that could not fail over to our disaster-recovery site and designed the fix."
weight: 2
---

> **At a glance**
>
> - **Problem:** A cluster expansion was about to be bought to house an empty VM, and 15 production servers could not fail over to the DR site.
> - **What I did:** Checked what the expansion was for, reversed my own deployment, and designed replication for the unprotected servers.
> - **Result:** No hardware purchase, 15 TB and 48 GB of memory back to production, and all 15 servers now replicate to the recovery site.

## The problem

Our main site runs on a three-node Nutanix cluster. Disaster recovery is Zerto, which copies selected servers to a provider's data center in another state so they can be started there if the site is lost. Two things were wrong at the same time.

- **The cluster was about to be expanded to house an empty backup VM.** A Rubrik backup cluster had been under space pressure in the spring. To help, I had deployed a small Rubrik "Edge" VM on the Nutanix cluster in May and June. By July a purchase to add a node to the cluster, justified by that VM, was queued up.
- **A three-node cluster has almost no spare memory to lose.** It has to survive a node failing, which means memory use must stay under about two thirds of the total. We were over that line, so a node could not be emptied for firmware updates or patching, and a failure would have had nowhere to put its servers.
- **Disaster-recovery coverage had never been measured.** Nobody could say which servers would actually come back at the recovery site.

## What I did

**Checked the premise instead of the paperwork.** Every document in our repo quoted the backup cluster at 85-94% full, the spring figure. I queried it live: 68%, and falling for months as cleanup took effect. Then I looked inside the Edge VM: about 0.2 TB used out of 16 TB. It had never taken a production backup. The expansion would have bought room for an empty VM on production hardware to relieve a problem that had already solved itself.

**Found where the space really went.** The Edge's data disk is thick-provisioned, meaning it claims its full 15 TB the moment it is created, whatever it holds. Nutanix stores two copies of everything, so that one empty VM was taking about 30 TB of cluster space and pushing the main datastore past 80%.

**Reversed my own deployment.** The Edge was my May and June project. It was the right call then and the wrong one by July, so I wrote the removal plan myself: a runbook with a stop-and-escalate condition on every verification step, split so the read-only checks could start right away and the destructive steps stayed gated until the vendor confirmed in writing that the Edge's software license could be reused. Deregistering the cluster and releasing that license are the same vendor transaction, so doing them in the wrong order would have stranded the license. A teammate carried out the runbook. After the VM was deleted in September, the datastore dropped from about 82% to about 43% used, returning 15 TB and 48 GB of memory to production without buying anything.

**Let the evidence beat the vendor pressure.** The vendor confirmed that the certified drives for this cluster generation were no longer sold, which left the large node purchase as the only expansion path. I held the position anyway, and the reseller's own engineer separately advised keeping backups off the Nutanix cluster.

**Fixed a stale number in our own tooling.** The shared tool description our assistants use still hardcoded "backup cluster at ~91% (critical)". That was feeding the spring panic figure to every person and tool that asked. I changed it to tell the reader to trust the data it returns.

**Found the disaster-recovery gap by joining three data sources.** During a review I reconciled vCenter, the Zerto API and our server inventory spreadsheet. Of 122 production VMs, 57 were protected, and none of the 29 newest-built VMs were among them. The reason: those servers had been created with a newer virtual hardware version than the recovery provider's platform accepts, so Zerto silently could not replicate them. That left 15 powered-on production workloads, including plant-floor systems, a database service and a domain controller, with no site-loss failover. A backup can bring a server back eventually. A failover brings it back in minutes. These had only the first.

**Designed the fix and wrote it down.** I wrote a knowledge-base article on setting a VM back to a hardware version the provider supports (VMware has no screen for it, so it is an edit with a supported fallback), grouped the servers into a plan, and wrote the business case separating "we have backups" from "we can fail over". A teammate carried out the conversions. On the first ones, DHCP stopped working: rebuilding a VM gives it a new virtual network adapter, and the Windows DHCP service stays bound to the old one. I diagnosed that, and the two domain controllers that ran DHCP went last, after the network was changed so DHCP no longer depended on them.

## What changed

- **A large hardware purchase did not happen.** The expansion was replaced by deleting an empty VM, at no cost.
- **15 TB of storage and 48 GB of memory came back** to production, and the main datastore went from over 80% used to about 43%.
- **The 15 unprotected production servers now replicate** to the recovery site. The protected count and the reason for each exclusion are in a live inventory, instead of in one person's head.
- **The cluster can now be emptied one node at a time** for firmware and patching, which had been blocked, and a reusable four-step memory test (set the survivor target, measure, subtract pinned VMs, decide) is written down for the next capacity question.
- **A high-value software license was protected** from being stranded during the teardown, because the destructive steps waited for written vendor confirmation.

## Skills

Nutanix cluster capacity and N+1 memory math · Zerto VPG design and recovery-site constraints · vSphere hardware-version compatibility · multi-source data reconciliation (vCenter API, Zerto API, Microsoft Graph) · thick vs thin provisioning · challenging a business case with live data · vendor negotiation under pressure · gated runbooks with stop conditions · delegation · business-case writing for non-technical leaders
