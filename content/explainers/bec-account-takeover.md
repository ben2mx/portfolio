---
title: "When the attacker doesn't want your servers, just your invoices: spotting a business email compromise"
date: 2026-12-03
draft: false
tags: ["security", "identity", "email", "incident-response", "explainer"]
summary: "Not every account takeover ends in ransomware. Often the attacker just wants to sit in one mailbox, hide one vendor's emails and change where a payment goes. Here is what that looks like from the inside, the signs to look for, and how we shut one down in an afternoon."
---

## The short version

Picture a thief who copies your office key, walks in for two minutes, and doesn't touch the safe. Instead they put a sticky note on the mail tray: "anything from our biggest supplier goes in the back drawer." Then they leave. Next week a letter "from that supplier" arrives saying their bank account changed. Nobody sees the real supplier asking why they haven't been paid, because those letters are in the back drawer.

That is a **business email compromise (BEC)**. The attacker isn't after your servers. They want one trusted mailbox and one payment. It is quiet, quick and, in dollar terms, one of the costliest kinds of attack.

## How it got in: a real conversation, a fake sign-in page

This one started outside our company. A vendor we really work with had one of their mailboxes taken over. The attacker used it to reply inside an existing bid conversation with one of our salespeople, with a "proposal" link. Nothing looked off: right sender, right thread, right topic.

The link led to a **fake Microsoft sign-in page that sits in the middle** (an "adversary in the middle" phishing kit). It forwards everything to the real Microsoft page, so the password works and the multi-factor prompt arrives on the person's real phone. They approve it, as they do every day. But the kit keeps a copy of the signed-in session, so the attacker now has a session that has *already passed* multi-factor.

## What the attacker did, and why each step matters

Within about two minutes of using that stolen session, the attacker:

1. **Added their own phone as a second sign-in method.** So a password reset alone would not lock them out. They could approve their own sign-ins.
2. **Read a handful of emails.** To learn who the vendor contacts are, what is being bid and what invoices are in flight.
3. **Created a hidden inbox rule.** Any email from the vendor's domain went straight to an obscure folder, marked as read, with no other rules allowed to run. The real vendor could no longer reach our salesperson.

No malware, no lateral movement, no encryption. Just the setup for a "please update our bank details" email that nobody would question.

## The signs to look for

If you run Microsoft 365, these are the checks that caught or confirmed it, roughly in order:

- **A sign-in from a new place minutes after a click.** Compare the time the user clicked the link with sign-ins that follow. A sign-in from another state or a hosting provider, right after the click, is the tell.
- **A new authentication method the user didn't add.** Look at the user's sign-in methods for anything registered in the last hour, especially a phone model they don't own.
- **A new inbox rule with a bland name.** Names like ".", "..", or "DoNotReply". Watch for rules that match a vendor or a customer, move mail to RSS Feeds, Archive or Conversation History, mark it read, and stop other rules.
- **Forwarding to outside addresses,** at the mailbox level or in a rule. (This time there was none, but it is the first thing to rule out.)
- **Who else got it, and who else clicked.** Same sender, same link, same hour. A click alone is not a compromise, but every clicker gets a sign-in check.
- **Messages "from" the user that they didn't write.** And any thread that mentions invoices, payments or bank details. Tell accounting the same day if there is one.

## How we shut it down

Our managed security team's tooling cut the attacker's session within minutes and they called my cell phone directly. From there:

- **Locked the account where it lives.** Our identities sync from on-premises Active Directory to the cloud. A cloud-only disable got quietly reversed by the next sync. So we disabled the account and reset the password on-premises, where the change sticks.
- **Removed the attacker's phone and deleted the rule.** Then confirmed no forwarding and no delegate access.
- **Deleted the phishing email from every mailbox it reached,** and blocked the fake sites and the single hijacked sender address. We didn't block the vendor's whole domain, because they are a real partner.
- **Proved the scope with logs.** The attacker's addresses touched only the one account, for about two minutes. There were no payment or bank-detail emails in the thread.
- **Gave the person a clean restart,** on the phone with our helpdesk, with a fresh password and only their own phone as a sign-in method.

## What I'd tell any small IT team

- **Multi-factor is necessary but not enough.** Session-stealing kits walk around it. Phishing-resistant sign-in (passkeys, security keys) and blocking sign-ins from unmanaged devices are what close this door.
- **In a hybrid setup, contain on-premises.** If accounts sync from Active Directory, a cloud-only disable may not hold.
- **Look for the rule, not the malware.** In a BEC, the inbox rule is the weapon.
- **Write the runbook for a person, not a script.** We rewrote ours that evening with portal click-paths and screenshots, so the helpdesk can run it at 2 a.m. without any special tools.
- **Call the vendor on a number you already have.** Never reply on the thread that was hijacked.
