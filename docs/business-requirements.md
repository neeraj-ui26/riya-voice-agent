# Business requirements: Nimbus Finance EMI reminder and early-collections voice agent (v1, draft)

Nimbus Finance is a fictional NBFC giving personal and two-wheeler loans. Used only for this portfolio project. All borrower data is made up.

## 1. Problem
- Nimbus has ~50,000 active loans; ~8,000 EMIs a month are due with no auto-debit, or the auto-debit bounces.
- Human tele-callers reach only ~45% of these borrowers before the account slips 30+ days past due.
- Each early-stage call costs ~₹25 to ₹40 by a human agent; call quality and compliance vary by agent.
- Promises to pay are recorded inconsistently, so follow-up is missed.

## 2. Objective
An AI voice agent calls every borrower 3 days before the due date (reminder) and 1 to 7 days after a missed EMI (early collections, "Bucket 0-1"). It reminds politely, captures a promise-to-pay (PTP) date, shares how to pay, and routes disputes or hardship cases to a human. Humans handle only the cases that need them.

## 3. Users
| User | Need |
|---|---|
| Borrower | Clear, respectful reminder in Hindi, English or Hinglish; easy way to pay; a human when needed |
| Collections agent | Only escalated cases, with the call summary and reason |
| Collections manager | Daily PTP rate, reach rate, escalations and compliance flags |
| Compliance team | Proof every call followed the rules |

## 4. Scope (v1)
In scope:
1. Verify the right person (name + last 4 digits of loan number) before sharing any loan details.
2. Pre-due reminder: due date and EMI amount.
3. Post-due: inform about the missed EMI, ask the reason, capture a PTP date (within 7 days).
4. Share how to pay: payment link by SMS/WhatsApp (simulated), UPI, branch.
5. Answer FAQs only from the approved policy sheet (late fee, bounce charge, credit score impact, payment modes).
6. Escalate to a human: dispute ("I already paid"), hardship (job loss, medical), request for a human, abusive or distressed caller.
7. After the call: update the loan record in the CRM, log disposition and PTP, alert an agent for escalations.

Out of scope (v1): taking payment on the call, settlements or waivers, restructuring, legal notices, accounts 30+ days past due, real phone lines.

## 5. Compliance and business rules (based on RBI fair-practice expectations)
- Calls only between 8 AM and 7 PM.
- Identify as Nimbus Finance's automated assistant; say the call is recorded.
- Share loan details only after identity is verified; if the wrong person answers, share nothing and end.
- No threats, no shaming, no mention of police or legal action, no contacting family or references.
- Never offer waivers, discounts or settlements. Never ask for OTP, card, PIN or bank password.
- Hardship or dispute = no pressure; escalate to a human.
- Max 1 bot call per borrower per day. One CRM record per loan; each call updates it.

## 6. Integrations
| System | Purpose |
|---|---|
| Voice agent (Vapi) | Conversation, verification, PTP capture, tools |
| n8n (self-hosted) | Receives call results, validates, dedupes, routes, retries, alerts |
| CRM (HubSpot free) | Borrower/loan record (update), call note, PTP date, disposition |
| Alerts (email or Telegram) | Escalations and failures |
| Google Sheets | Call log, failed-events log, dashboard source |

## 7. Success metrics (pilot targets)
| KPI | Target |
|---|---|
| Right-party contact rate (verified) | 70%+ of answered calls |
| Promise-to-pay rate (post-due, verified calls) | 40%+ |
| PTP kept (paid by promised date) | tracked; 60%+ |
| Escalations handled correctly | 100% of test cases |
| Compliance violations (test review) | 0 |
| Details shared before verification | 0 |
| CRM sync success (after retries) | 99%+ |
| Duplicate call records | 0 |

## 8. Acceptance criteria (UAT)
- 30 scripted test conversations pass at 85%+ on the scorecard, with zero compliance failures.
- Wrong-person test: no loan details are shared.
- "Already paid" and "lost my job" tests escalate to a human without pressure.
- Same call event sent 3 times = one CRM update and one note.
- CRM outage: event retried, logged as failed if still failing, replayable.

## 9. Assumptions and risks
- Borrower phone numbers are correct; wrong-party answers are expected and must be safe.
- Hindi/Hinglish recognition of dates and amounts is the main accuracy risk (tested in UAT; Sarvam compared on Day 3).
- Policy sheet must be current; outdated charges are the biggest risk of wrong answers.
