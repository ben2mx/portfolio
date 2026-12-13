---
title: "Single sign-on and automatic accounts for ChatGPT Enterprise and GitHub, built in-house"
date: 2026-12-04
draft: false
years: "2026"
categories: ["entra-id", "azure"]
tags: ["identity", "sso", "scim", "automation", "saas"]
summary: "Two business teams needed sign-in and account provisioning for new enterprise SaaS platforms. I built both on our existing Entra ID tenant without vendor services, so access now starts and stops with a group membership."
weight: 3
---

> **At a glance**
>
> - **Problem:** GitHub Enterprise was stalled for weeks waiting on a consultant, and ChatGPT Enterprise seats were created by hand and never removed.
> - **What I did:** Built single sign-on and automatic provisioning for both on our existing Entra ID tenant, driven by group membership.
> - **Result:** About 45 minutes of work instead of a 2–4 hour consultant session; access now starts and stops with a group.

## The problem

Two teams were waiting on enterprise software accounts.

- **GitHub Enterprise.** Engineering's cloud build evaluation had been stalled for weeks. They could sign in to nothing and could not create an organization, and the plan was to book a few hours with an outside consultant to sort it out.
- **ChatGPT Enterprise.** Seats were created by hand in the vendor's console, and nobody ever took them away. That is the same orphaned-access pattern I keep finding in other systems.

In both cases the fix lived in our identity system, Microsoft Entra ID.

## What I built

**Found what the stall was really about.** The screenshots in the ticket told a different story than its text. GitHub's "Managed Users" model creates no account until Entra provisions it, and only a provisioned enterprise owner can create an organization. Single sign-on had been switched on, which made it look finished, but provisioning had never started, so GitHub correctly refused every action.

**Checked each assumption before changing anything.** I tested the provisioning token directly against GitHub's API before wiring it into Entra: right scope, right endpoint, and confirmation that no owner existed yet. That avoided a series of cryptic failures in the middle of the working session.

**Built the GitHub integration in one session.** Single sign-on plus automatic provisioning, with two Entra groups: one for regular users and one for enterprise owners, because a group can carry only one application role. Engineering can add their own people through group ownership, without a tenant-wide admin role, and they can only ever grant the standard role. Least privilege is enforced by how it is built, not by a policy someone has to remember. I also set the app so only assigned people can sign in at all.

**Kept the audit trail honest.** I ran the tenant changes as a named, elevated admin instead of through our automation identity, because an automation token can't be gated the same way and the record would not show a person approving a change that grants owner rights over an outside service. I also skipped giving IT a standing seat: if the one owner leaves, adding anyone to the owners group makes a new owner.

**Built the ChatGPT Enterprise integration the same way.** Single sign-on over SAML plus SCIM provisioning (the standard for creating and removing accounts automatically), driven by one Entra group. I read the configuration back out of Microsoft Graph instead of trusting the portal screens: claims, certificate dates, job health, the provisioning log and the group's members. When the login handoff returned an error, I checked the vendor's status page before touching our config and found a live vendor incident, so nothing changed chasing someone else's outage. When one sync cycle showed zero exports, which looks like a broken job, the provisioning log showed the creates and updates had succeeded and the skipped records were people correctly out of scope.

**Wrote down what breaks later.** For both platforms I recorded the certificate and token expiry dates and what each failure looks like. An expired certificate locks everyone out at once. An expired provisioning token fails silently and new users just stop getting accounts. Neither is in the vendors' setup guides, and neither had an owner or a date before. Both integrations have a runbook in our knowledge base, with a troubleshooting table keyed to the exact errors I hit.

## What changed

- **Access is now "add to a group."** A new person gets a ChatGPT account within about 40 minutes of joining the group. Removing them deactivates it on the next cycle, and GitHub offboarding suspends the account and frees the license.
- **No consultant session needed.** The identity work took about 45 minutes against an estimate of two to four hours with an outside resource, and the planned meeting can now be about the evaluation itself.
- **Engineering manages its own membership** without a ticket per person, while IT keeps the admin tier and the recovery path.
- **Two enterprise platforms now sit under the same identity controls** as everything else, and the second one reused the first one's pattern.

Credit: the endpoint and engineering teams ran the tests and were the reason this mattered.

## Skills

SAML single sign-on and SCIM provisioning design · Entra enterprise applications and app roles · group-based access with delegated ownership · Microsoft Graph as a verification tool · telling a vendor outage from a configuration fault · privileged-change discipline and audit trails · documenting expiry dates and silent failure modes
