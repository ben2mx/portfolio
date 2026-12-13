---
title: "Updating three remote servers' firmware in one evening, without leaving my desk"
date: 2026-12-04
draft: false
years: "2024-2026"
categories: ["windows-server", "vmware-vsphere", "ad-ds"]
tags: ["firmware", "automation", "remote", "availability", "servers"]
summary: "I brought the BIOS, remote-management firmware and full service pack on our three IT-owned HPE servers to current in one evening, fully remote, with outages of about 5 and 20 minutes. Alongside it, smaller fixes to admin sessions, drive sizing and log sizes on the Windows server estate."
---

> **At a glance**
>
> - **Problem:** Three critical HPE servers, including a domain controller, had fallen up to two years behind on firmware.
> - **What I did:** Updated BIOS, management firmware and the full service pack in one evening, fully remote.
> - **Result:** All three on current, vendor-supported firmware, with outages of about 5 and 20 minutes and no site visits.

## The problem

Three physical HPE servers run things the business notices immediately. One is a domain controller that holds the key directory roles. The other two are each the only VMware host at their site. They carry authentication, file shares and network sign-in for three sites, one of them in another country.

Their firmware had fallen behind. The BIOS was two releases behind on one generation and about two years behind on the older one, and the management processors, RAID controllers and network cards lagged too. That left known security and stability fixes uninstalled, and HPE support won't work a hardware case on firmware that old. The usual way to fix it is a trip to each site, or asking someone on site to mount ISOs.

## What I built

**A fully remote method.** Nobody was on site at any location. I drove everything through each server's management interface (the iLO Redfish API) and vCenter:
- I pulled firmware straight from HPE and checksum-verified the service pack ISOs.
- I served the ISOs from an internal host, so each server saw them as a virtual DVD.
- I scripted a clean restart for the VMware hosts: guest shutdown, maintenance mode, and virtual machines back up in order, domain controller first.
- I built an inventory of firmware per component, so I could show before and after.

**Planned around availability.** The domain controller's peers kept serving directory, DNS and DHCP during its work, so users never lost sign-in. Each site got its own evening window.

**Everything else on the estate, in smaller pieces.**
- **Admin sessions.** The shared admin jump server allowed only two simultaneous remote sessions for five admins. I documented how it was licensed and which services made a reboot risky, then designed a group policy to cap disconnected sessions. My first plan was 8 hours. When engineering told me overnight build jobs run in disconnected sessions, I changed it to 24 hours and linked it to member servers only.
- **Undersized drives.** A SharePoint server's system drive blocked four security updates. I set a drive size standard and my team resized nine undersized servers.
- **Event logs.** I raised the log size on every domain controller and server so evidence survives long enough to use, designed by me and applied by my team.
- **In-place upgrade.** An FTP server went to a current supported operating system in place, designed by me and carried out by a teammate.

**Planning ahead.** Part of the server estate reaches end of support early next year. I inventoried it, found which servers had no clear business owner, assigned each to a named person with a target date, and worked out a paid-extension fallback if we run late. That work is still in progress, so there is no result to report yet.

## What changed

- **All three servers now run current firmware**, about 15 components each, and are back under vendor-supported firmware.
- **Outages stayed short:** about 5 minutes for the BIOS reboot and about 20 minutes for the full service pack on the domain controller, with no loss of sign-in.
- **No site visits.** Three trips became one evening.
- **The next firmware cycle is repeatable.** The restart script, the inventory and the virtual-DVD method are written down and reusable.
- **Admins no longer fight over sessions**, and the policy doesn't break overnight jobs.

## Skills

HPE iLO Redfish and Service Pack for ProLiant · vSphere automation (pyVmomi) · availability planning for domain controllers · remote change execution · Group Policy design · capacity standards · delegating with a ticket format
