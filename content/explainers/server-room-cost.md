---
title: "Why a server room gets more expensive the more you depend on it"
date: 2026-11-24
draft: false
tags: ["infrastructure", "disaster-recovery", "backups", "cloud", "explainer"]
summary: "Buying a server is the cheap part. Every step up in how much the business depends on it adds another layer: a second server, batteries, cooling, backups, a copy in another city, and people. Here is how that chain works, and when the cloud starts to make sense."
translationKey: "server-room-cost"
---

## The short version

A server room is like a house you build for your data. The first room is cheap. But the more of your business you move in, the more you need a backup generator, a second roof, insurance and someone on call. **The cost doesn't grow with the amount of data. It grows with how much it hurts when the data is unavailable.**

## The chain: one thing leads to another

Here is how a typical small server room grows as a business comes to rely on it.

1. **One server.** You buy one good server and run several virtual machines on it: the ERP, file shares, the login servers. It works, and it looks cheap.
2. **A second server.** One day a power supply fails and everything stops. Now you want two, so one can carry the load while the other is down.
3. **Three or four servers.** Servers need firmware and security updates, and each update means a restart. To patch one without stopping the business, the others must have room to carry all the work. That is why production clusters usually have three or four servers, not two.
4. **Batteries and power.** A power cut that hits a server mid-write can corrupt data. So you add a UPS (battery backup) and, if outages are long where you are, a generator.
5. **Cooling.** Servers and network switches turn electricity into heat. One mini-split might be enough for a closet. A real room needs proper cooling, plus a plan for when that unit fails too.
6. **Network gear.** Every server and every store connects through switches and a firewall. If those fail, the servers are fine and nobody can reach them, so they need spares or redundancy too.
7. **Backups.** Copies of the data, kept away from the main systems, and **tested by actually restoring them**. A backup nobody has restored is a hope, not a backup.
8. **Disaster recovery.** Backups bring the data back. Disaster recovery brings the *business* back. If the building floods or burns, you need the whole environment ready to start somewhere else, in another city, within hours. That means a second site or a service that keeps a running copy.
9. **Fire and environment.** Smoke detection, a fire system that won't destroy the equipment, temperature alerts, access control.
10. **People.** Someone has to patch it, watch it, answer the 2 a.m. alarm and know how all of it fits together. One person is a single point of failure too.
11. **Support contracts.** Enterprise hardware and software cost more mostly because the vendor fixes security flaws fast and picks up the phone during a crisis. You are paying for someone to share the problem with.

Each step is reasonable on its own. Together they are why "we'll just buy a server" turns into a permanent line in the budget.

## The question that decides how far to go

> What does one hour of downtime cost us?

If a store that can't sell or invoice for a day loses more than a year of a support contract costs, the contract is cheap insurance. If the system is a nice-to-have, a single server with good tested backups may be all you need. **Match the spending to the cost of the outage, not to what the vendor recommends.**

## Where the cloud fits

In the cloud you stop owning steps 1 through 9. Someone else runs the building, the power, the cooling, the spare hardware and the network, and backups or a copy in another region are often a setting rather than a project.

It isn't automatically cheaper:

- **Renting a whole virtual server in the cloud is usually the expensive way.** You pay every month for a machine you still have to patch and manage.
- **The savings come from "platform" services**, where you rent only the piece you need (a database, a website host, file storage) and the provider runs the server underneath. That is usually where the cloud makes financial sense.
- **Some systems can't move easily**: old software, equipment on the shop or warehouse floor, slow internet at a site. Those may be better kept local.

The rule I use: **move what can run as a managed platform service, keep local what has to be local, and make sure both have backups you have actually restored.**

## Questions to ask before you spend

- What are our three most important systems, and what does an hour of each one being down cost?
- When did we last restore a backup, and how long did it take?
- If this building were gone tomorrow, where would we be running by the afternoon?
- Who besides one person knows how this all connects?
- Which of our servers could be a managed service instead?
