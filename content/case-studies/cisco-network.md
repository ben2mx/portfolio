---
title: "Keeping a multi-site Cisco and Meraki network current, quiet and measurable"
date: 2026-12-04
draft: false
years: "2023-2026"
categories: ["cisco", "meraki", "radius-wifi", "palo-alto"]
tags: ["networking", "performance", "wireless", "change-control", "automation"]
summary: "I moved the Cisco switch fleet onto recommended software, cut a busy switch stack's CPU from 68% to 10% with one uplink setting and a self-reverting script, and fixed the clocks, logs, buffers and sign-in rules that were quietly causing trouble."
---

> **At a glance**
>
> - **Problem:** About 20 sites of switches on aging software, with no tracking of clocks or logs, and a main-office stack running near 70% CPU.
> - **What I did:** Moved the fleet to recommended software and fixed the busy stack with one uplink setting plus a self-reverting script.
> - **Result:** Stack CPU fell from 68% to 10%, and wired 802.1X rejections went from up to 353 a day to zero.

## The problem

The network spans about 20 sites: Cisco switches and wireless controllers, a Meraki wireless estate, and Windows RADIUS servers that handle Wi-Fi and 802.1X sign-in. It grew over many years, and nothing tracked the basics: which software each switch ran, whether its clock was right, where its logs went, or why a stack was slow.

- **Aging software.** Many switches were on whatever release they shipped with, including models Cisco no longer supports.
- **A busy switch stack.** The two stacks serving the main office's desks ran at about 70% CPU all day with spikes to 99%. Users saw packet loss and the switches answered management requests slowly.
- **Quiet misconfigurations.** Two switches kept a 2007 clock because they never had a time source. Others sent logs to servers that threw them away. Contact details pointed at people who had left.
- **Laptops denied at the door.** Domain laptops that sign in to the wired network before a user logs on were rejected by the access rule, hundreds of times a day.

## What I built

**Brought the switch fleet onto Cisco's recommended software (2023).** I upgraded the fleet to the release Cisco recommended at the time, across 13 sites. Models already past end of support went to the last release Cisco ever shipped for them, so out-of-support hardware ran on the best code it can.

**Found why the stack was slow, then fixed it with one setting.** SISF (Cisco's device tracking) switches itself on whenever DHCP snooping is on. On the uplink to the core it was learning every address in the building: about 4,900 entries against roughly 25 real ones. I applied Cisco's documented fix, marking the uplink as a trusted switch port. Because this was a production uplink, I wrapped the change in a script with checks before it started, a 10-minute automatic revert, a saved copy of the old config and a 30-minute CPU watch that rolls back on its own. The uplink never dropped.

**Measured before touching the second stack.** I re-read the neighboring stack two days later with the office full. Its CPU had settled to 15-19% with no change at all, so I left it alone and changed one switch instead of two. I also found that SolarWinds showed these stacks at a flat 12-14% while the command line showed 65-75%, so it can't be used as the CPU baseline for this kind of load.

**Tuned the buffers.** One global queue setting on the two stacks, designed by me and applied by my team, cut transmit discards by about 90-95%.

**Fixed clocks, logs and contacts across the estate.** I read every switch through the SolarWinds config archive and a live sweep. Ten switches that had no working time source now sync to the core, with a domain controller as fallback. Five of them couldn't reach the core, so I added one narrow firewall rule for time traffic. Switch logs now go to SolarWinds instead of servers that discard them, and alert contacts point to current staff. I also built short SSH names for every switch, so reaching one is a single command.

**Fixed the 802.1X rejections.** The wired access policy only allowed users, not computers, so domain laptops signing in before login hit the catch-all deny. I added domain computers to the policy.

**Made stacks genuinely redundant.** A half-connected StackWise ring keeps forwarding and looks healthy in monitoring, but has no redundancy. I found three stacks in that state at two sites, fixed the missing power supplies and a phantom member, and set the master election so it is predictable. My teammates did the on-site cabling.

**Wireless and mapping.** I moved the corporate Wi-Fi network to WPA3-Enterprise, which unlocked the 6 GHz band on 39 access points, and labeled every access point port at the San Diego site with its AP name.

## What changed

- **CPU on the changed stack fell from 68% to 10%**, and SISF's share from about 51% to 0.6%. The table of tracked addresses went from 4,899 to 31, with no outage.
- **Transmit discards on the two stacks dropped about 90-95%.**
- **Wired 802.1X rejections went from 150-353 a day (3,690 in one month) to zero.**
- **Ten switches now keep correct time**, so logs line up during an investigation.
- **Every switch logs to one place** that someone actually reads.

## Skills

Cisco IOS-XE (device tracking, DHCP snooping, StackWise, QoS buffers, NTP) · change scripts with automatic rollback · measuring before changing · estate-wide read-only sweeps · Windows NPS and 802.1X · Meraki and WPA3-Enterprise · SolarWinds NCM · delegating changes with clear steps
