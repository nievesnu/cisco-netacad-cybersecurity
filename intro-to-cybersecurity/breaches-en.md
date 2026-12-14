# Lab "What was taken?": analysis of real breaches

> 🇪🇸 [Versión en español](breaches.md)

The Module 1 lab asks you to research real security breaches and document what was stolen, how the attackers did it and what should be done so it does not happen again. These are the three cases I chose, all from 2025.

## Case 1: Qantas data breach (July 2025)

### What was taken?
- Personal data of ~5.7 million customers: names, emails, phone numbers, dates of birth and addresses (~1.7 M more sensitive records).

### What exploit did attackers use?
- Access to a third-party customer service platform in the Philippines through social engineering. Group possibly involved: "Scattered Spider".

### Actions recommended to prevent recurrence:
- Review and strengthen the security of outsourced providers (remote access, awareness).
- Enforce multi-factor authentication (MFA).
- Monitor anomalous activity on external platforms.
- Run continuous training and security audits of suppliers.

---

## Case 2: TalentHook – misconfigured Azure container

### What was taken?
- ~26 million exposed CVs: names, emails, work and education history.

### What exploit did attackers use?
- A public Azure Blob Storage configuration with no access restrictions.

### Actions recommended to prevent recurrence:
- Review cloud storage configurations (never expose containers publicly).
- Apply least-privilege access policies and RBAC.
- Run periodic environment audits and log monitoring.

---

## Case 3: Mega credential leak (Cybernews)

### What was taken?
- 16 billion recent credentials (usernames/passwords) collected by infostealers.

### What exploit did attackers use?
- Infostealer malware that pulled credentials directly from infected devices.

### Actions recommended to prevent recurrence:
- Enforce strong, unique password policies.
- Enable MFA wherever possible.
- Detect credential misuse through threat detection and dark web monitoring.
