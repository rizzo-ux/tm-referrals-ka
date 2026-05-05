# 📘 Transaction Monitoring Referrals — Knowledge Article Update

> **Cash App · Banking Fraud | Risk Operations**
> Maintained by: [@carrissa](https://block.enterprise.slack.com/team/carrissa)
> Last Updated: April 2026

---

## 📋 Overview

This project covers the ongoing review, update, and maintenance of the **Transaction Monitoring (TM) Referrals Knowledge Article** used by Banking Fraud agents at Cash App. The KA serves as the primary reference guide for agents working Marqeta and Ticketing referral workflows within Notary on Toolbox.

The goal is to ensure agents have accurate, up-to-date guidance for completing **Account Based Reviews (ABRs)** and making sound, consistent fraud decisions aligned with Banking Fraud's policies and procedures.

---

## 🎯 Purpose & Scope

Marqeta has limited visibility into a customer's full account activity. This KA empowers agents to:

- Complete structured **Account Based Reviews (ABRs)** on every case
- Identify and apply **Adverse Action Criteria (AAC)** consistently
- Investigate using **Toolbox** (device, IP, event stream) and **Regulator** (transactions, identity, PII)
- Escalate edge cases and compliance violations appropriately

---

## 🗂️ Knowledge Article Structure

| Section | Description |
|---|---|
| **TM Referrals Overview** | Introduction to Marqeta and Ticketing referral workflows |
| **Account Based Review (ABR)** | Step-by-step structured review process for every case |
| **Edge Cases & SME Reviews** | Known edge case scenarios and escalation guidance |
| **Toolbox & Regulator Investigation** | How to use Toolbox (Event Stream) and Regulator for reviews |
| **Direct Deposits (ACHs)** | Investigation and actioning guidance including seasonal tax refunds |
| **Original Credit Transactions (OCTs)** | Gambling payouts and high-velocity OCT review guidance |
| **ACH Debit Activity** | Investigating suspicious ACH debit patterns |
| **Transaction Velocity** | High-velocity review types and actioning |
| **Refund Activity** | Refund velocity and volume case handling |
| **Force Post / Auth vs. Settlement** | Force post investigation and actioning |
| **Chargeback Velocity** | Chargeback pattern investigation |
| **Ticketing Referrals** | Handling cases where Marqeta Action is Closed |
| **Compliance Escalations** | UAR, TOSV, and UUP escalation standards |
| **Customer Not Found / Blank C-Token** | Handling missing customer cases |
| **General Case Actioning Definitions** | Definitions and examples for No Action, Suspension, Termination, Denylist |

---

## 🔍 Adverse Action Criteria (AAC) Summary

### Primary Attributes
| Attribute | Description |
|---|---|
| Suspected ID Theft | 2+ ID Theft Indicators with ≤1 ID Strengthening Indicators |
| High-Risk Inflows | Suspicious deposits with mismatching names/states without proper associations |
| High-Risk Outflows | Suspicious withdrawal patterns exceeding 70% of referred funds |
| Direct Loss of Funds | Force-posted transactions or disputed card transactions meeting specific criteria |

### Supplementary Attributes
- New or Dormant Account
- PII Mismatches / Suspicious Email Activity / High-Risk Location Discrepancies
- Payment Instrument Testing (Carding)
- ACH Recall Attempts or Reversals
- High-Risk Transfers / P2P Funding / Chargebacks
- Suspicious Access Patterns / Emulated Device Usage / Geolocation Spoofing
- 2+ High-Risk Direct Account Associations / Suspicious SSN Clusters

---

## ⚖️ Decision Framework

| Adverse Action Characteristics | Primary Attributes Present | Decision |
|---|---|---|
| Fewer than 3 | 0 | ✅ No Action |
| Fewer than 3 | 1+ | ⏸️ Suspension |
| 3 or more | 0 | ❌ Termination |
| 3 or more | 1+ | 🚫 Denylist |

> ⚠️ Always escalate uncertain cases to a SME via the **Banking Fraud Assistance Tool** in `#risk-ops-banking-bf` on Slack.

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Notary (Toolbox)** | Primary case management and actioning |
| **Toolbox Event Stream** | Device, IP, location, and prior dispute review |
| **Regulator** | Transactions, identity, PII, and account attribute review |
| **TLO** | Name associations, employer info, connected users |
| **Slack `#risk-ops-banking-bf`** | SME escalations and Banking Fraud Assistance Tool |

---

## 📌 Key Compliance Escalations

- **UAR (Unusual Activity Referral)** — Required for Termination/Denylist outcomes in applicable cases
- **TOSV (Terms of Service Violations)** — Escalated per UUP program standards
- **UUP (Unacceptable Use Program)** — Filed for gambling-related No Action outcomes where applicable

---

## 🔗 Related Resources

- [Adverse Action Criteria Document](#)
- [CF1 ABR Breakdown (SME 2024)](#)
- [TMT Patterns Document](#)
- [Case Note Requirements](#)
- [Banking Fraud Job Aid Hub](#)

---

*"Alignment starts with understanding, grows through data, and lands through communication."* 🌟
