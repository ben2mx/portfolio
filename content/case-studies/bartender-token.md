---
title: "Ending a nine-month manual task: keeping label printing alive without anyone rotating tokens"
date: 2026-12-04
draft: false
years: "2025-2026"
categories: ["azure", "entra-id"]
tags: ["automation", "integration", "oauth", "key-vault", "erp"]
summary: "Our ERP's warehouse label printing depended on someone pasting a fresh cloud token in every 10 days. I proved why the first automation attempt could never work, then built a small Azure service that keeps the token current on its own, with no stored passwords."
---

> **At a glance**
>
> - **Problem:** Warehouse label printing stopped unless someone pasted a fresh cloud token into the ERP every 10 days.
> - **What I did:** Proved why the first automation attempt could never work, then built a small Azure service that renews the token on its own.
> - **Result:** The 10-day manual job is gone, with no stored passwords: credentials live in Key Vault behind a managed identity.

## The problem

Our warehouse label printing runs from the ERP (Dynamics 365 Finance and Supply Chain Management) through BarTender Cloud. BarTender's API token expires every 10 days, and the ERP stores that token as a plain, static string. So every 10 days someone had to paste in a fresh one, or label printing stopped. It was one person's job to remember, and nothing covered them when they were out.

The ticket to automate it had been open for months.

## What I built

**Started with a Logic App, and learned why it stalled.** My first design was an Azure Logic App that would fetch a token and push it into the ERP on a schedule, with every credential in Key Vault so no human ever sees a password. It stopped at the sign-in step. The service account is a federated Microsoft account, so BarTender has no password of its own to check. I tested all four OAuth sign-in methods one by one to confirm it. The fix was a one-time authorization-code sign-in (with PKCE, the extra proof step BarTender requires) that hands back a refresh token to keep renewing from.

**Proved the old design could never have worked.** The scheduled step that wrote the new token into the ERP returned "not found" on every run, because the ERP simply doesn't expose that setting to outside callers. Retrying would never have helped. I also checked the vendors' own documentation on the idea that longer-lived tokens exist: they don't. The token lasts 10 days, and the integration guide says a person must enter a new one.

**Changed the shape of the problem.** Instead of pushing a new token into the ERP, I put a small Azure Function between the two. The ERP calls the function instead of BarTender. The function holds the BarTender credentials, keeps its token fresh, and forwards print requests unchanged. The only secret the ERP stores is now a key of ours that never expires.

**Built it with nothing stored in the open.**
- The function uses a managed identity (no passwords to leak), scoped to read and write secrets in one Key Vault only.
- BarTender rotates its refresh token every time it is used. The function writes the new one to Key Vault *before* it uses the access token, so a crash in between leaves a valid credential instead of a spent one.
- It only refreshes in the last day of a 10-day token, so it runs about daily, not on every print.

**Tested before claiming it worked.** No key was rejected, a wrong key was rejected, and the real key printed a job. I disabled the old Logic App rather than deleting it, with the workflow exported and a written note on why it never worked, so it can be rebuilt.

**Ran the working session that unblocked it.** I went into the call with the ERP administrator having already established everything I could alone, and asked for the few things only they could provide. We left with the exact request format the ERP sends, which made the build a day's work. I wrote the two field changes they needed to make in the ERP into the handover, so nothing else was needed from me.

## What changed

- **A recurring manual job with a hard 10-day deadline is gone.** Label printing no longer depends on one person remembering.
- **No stored passwords.** Credentials live in Key Vault, reached through a managed identity.
- **The next person can pick it up.** The design, the reasons the first attempt failed, and the old workflow are all written down.

## Skills

Azure Functions · managed identity and role scoping · Key Vault and Key Vault references · OAuth 2.0 authorization code flow with PKCE · refresh-token rotation design · Azure Logic Apps · reading vendor documentation to test a claim instead of trusting it · running a working session that ends in a decision
