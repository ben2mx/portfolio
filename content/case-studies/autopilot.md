---
title: "Restoring a broken Apple federation after 16 months, and getting Autopilot back into use"
date: 2026-12-04
draft: false
years: "2025-2026"
categories: ["intune", "entra-id"]
tags: ["endpoint", "apple", "autopilot", "monitoring", "automation"]
summary: "I reconnected Apple Business Manager to Entra ID after it sat broken for 16 months, built monitoring so Apple's expiring certificates can't go quiet again, and fixed the Autopilot settings that had pushed the team back to manual builds."
---

> **At a glance**
>
> - **Problem:** Apple sign-in had been broken for 16 months, and slow Autopilot enrollment had pushed the team back to building PCs by hand.
> - **What I did:** Reconnected Apple Business Manager to Entra ID, added certificate expiry alerts, and fixed the Autopilot settings.
> - **Result:** Apple sign-in works again, with 30 days' warning before expiry, and enrollment targets 30–60 minutes instead of 3–4 hours.

## The problem

Two endpoint systems had quietly degraded. Both belong to the endpoint team, and I helped from the identity and cloud side.

- **Apple Business Manager federation had been expired for 16 months.** The link that lets people sign in to managed Apple accounts with their work identity had lapsed, and nobody noticed.
- **The team had stopped using Windows Autopilot.** Autopilot is Microsoft's way of getting a new PC from the box to a ready user with no hands-on build. Enrollment had been taking three to four hours and often timed out, so the team went back to building PCs by hand, just as a large new manufacturing buildout was coming.

## What I built

**Fixed the Apple federation, which only looked like an infinite loop.** The reconnect kept dead-ending on "Approval required". That turned out to be an account problem: I was using a normal daily account, which Entra routes into a request workflow that can never approve itself. I redid it as the cloud admin account and granted organization-wide consent. Apple then refused the sign-in for a missing first and last name, because admin-only accounts often have a display name but blank name fields. I patched those two attributes through Microsoft Graph and the federation reconnected.

**Made sure it can't expire silently again.** I wrote a monitor, run on a schedule, that reads the two Apple enrollment artifacts, the push certificate and the device enrollment token, through Graph and alerts 30 days before either expires. When those lapse, device enrollment, policy delivery and remote wipe stop. I also set up an API client for Apple's business API for future device reconciliation, and wrote a short runbook covering the three gotchas, so the next renewal is a 10-minute job.

**Found why Autopilot had been abandoned.** I pulled the live Autopilot setup from Graph and documented the whole enrollment flow. Then I asked the team why it wasn't being used, and their answers gave two causes: Windows quality updates were running during the first-boot setup screen, and two team members had hit their per-user device registration limit.

**Fixed the setup settings through the API.** The portal wouldn't save the change, so I patched the Enrollment Status Page through Graph. I turned off quality updates during first boot and removed a PDF reader as a blocking app. Both still install right after hand-off, so no feature was lost. I also wrote the knowledge-base article on diagnosing enrollment problems so the team can self-serve next time.

## What changed

- **Apple sign-in for managed accounts works again** after the 16-month gap.
- **Apple enrollment certificates now have an alert** with 30 days of warning, where there was none before.
- **Autopilot enrollment targets 30 to 60 minutes instead of three to four hours**, with no loss of features, so the team has a reason to use it again before the large buildout.
- **The team can troubleshoot enrollment themselves**, with a diagnostic script and a written guide.
- **I told the endpoint owner early about 400 personal Apple IDs on company email addresses** that Apple would move into a migration window, before it became a help desk surge.

Credit: the endpoint team owns these systems and asked for the renewal. I handled the identity and Graph side.

## Skills

Entra admin consent and federated sign-in · privileged account elevation and tiered admin discipline · Microsoft Graph automation · expiry monitoring · Windows Autopilot and Enrollment Status Page design · root-causing from a misleading symptom · turning a one-off fix into monitoring and documentation
