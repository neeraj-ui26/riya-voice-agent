# Test and defect log: Riya (Nimbus Finance EMI collections agent)

Severity: Critical = compliance or wrong money info; High = wrong outcome or lost data; Medium = poor experience; Low = cosmetic.

## Round 1: 5 Dec 2026, version v3 (4 manual browser calls, tested by me)

| ID | Test | What happened | Expected | Severity | Root cause | Fix (v5) | Retest |
|---|---|---|---|---|---|---|---|
| D1 | All calls | Voice gender didn't match female script ("bol rahi hoon"); free-flowing replies sounded robotic and unclear | Consistent natural female Hindi voice | Medium | Voice choice; formal Devanagari Hindi from LLM is hard for TTS | Female Hindi voice selected; prompt forces everyday Hinglish words | Pending |
| D2 | All calls | Bot asked "Hindi ya English?" before verifying | Go straight to right-party check; follow caller's language | Low | Old first message | New first message; prompt: follow caller's language | Pending |
| D3 | Already paid | Bot escalated before verifying identity; officer would get unverified case | Verify last 4 digits first, then escalate | High | Escalation rule had no verification step | Prompt: verify first, whatever the caller says first | Pending |
| D4 | PTP call | Stacked 3 questions in one turn ("koi pareshani... payment mein? kab tak...?") | One question per turn | Medium | Prompt didn't enforce it strongly | "ONE question per turn" + split overdue flow into separate turns | Pending |
| D5 | PTP call | Caller said "baad mein karunga"; bot didn't try options, and didn't close when caller said thank you | Offer "kal ya parson?", then payment link + officer follow-up, then close | High | No rule for "no date" or for closing | Added no-date handling and "always close" rule | Pending |
| D6 | All calls | Formal/unnatural words (पुष्टि, कृपया, शुभ दिन) | Words real agents use ("confirm", "details match nahi ho rahe") | Medium | LLM default formal Hindi | Banned-words list + preferred phrases in prompt | Pending |

Passed in round 1: wrong person got no loan details; late fee answered correctly (₹500) from the knowledge base; re-asked for digits when caller only said "haan".

## Round 2: 5 Dec 2026, versions v4/v5 (post-call data check)

| ID | Test | What happened | Expected | Severity | Root cause | Fix (v6) | Retest |
|---|---|---|---|---|---|---|---|
| D7 | PTP "Friday" (call made Sat 5 Dec) | ptp_date saved as 2026-12-05 (today) instead of 2026-12-11 | Friday resolved to 11 Dec and read back to borrower | High (wrong follow-up date in CRM) | Bot didn't know today's date; can't convert "Friday" | Prompt now gets today's date in India time and must read the exact date back | Pending |
| D8 | Post-call data | Two copies of collections_call_result attached; every call returned the result twice | One structured output per call | Medium (duplicate data downstream) | Output created/attached twice during setup | Delete the duplicate output | Pending |

Passed in round 2: structured output captured verified=true, disposition=ptp, amount 4500, sentiment, language and a usable summary.

## Round 3: 6 Dec 2026, version v8 (payment-link tool test)

| ID | Test | What happened | Expected | Severity | Root cause | Fix | Retest |
|---|---|---|---|---|---|---|---|
| D9 | Payment link | Riya said "link nahi ja paya" (fallback) | n8n sends link, Riya confirms | High | Vapi tool Server URL pointed to the n8n TEST URL (/webhook-test/), which only listens while 'Listen for test event' is on; n8n had zero executions | Tool Server URL changed to production /webhook/vapi-payment-link; workflow published | Pending |
| D10 | Payment link | Riya spoke config notes aloud ("Fills the silence while N8N works", "Graceful fallback") | Speak only the Hinglish line | Medium | Explanation text pasted into Request Start / Failed message fields | Message fields contain only the spoken line | Pending |
| D11 | Language and gender | Caller said "Hello"; Riya switched to English and said "sir"; later used male form "samajh sakta hoon" | Stay Hinglish, "Rahul ji", female forms | Medium | Prompt treated one-word English as a language switch; no rule against "sir"/male forms | Prompt: switch only on full English sentences; "<name> ji"; female verb forms always | Pending |
| D12 | Reason capture | Caller said "haan, problem hai"; Riya skipped the reason and asked for a date | Ask the reason once, gently; escalate if hardship | High (hardship cases missed; non_payment_reason empty) | Flow went straight to date | Prompt: ask reason once, acknowledge, escalate hardship | Pending |

Passed in round 3: verification before details; "11" read back as "11 December, Friday" (date fix D7 works); asked SMS vs WhatsApp; tool was triggered with the right moment.

## Round 4: 6 Dec 2026, payment-link tool fix

| ID | Test | What happened | Expected | Severity | Root cause | Fix | Retest |
|---|---|---|---|---|---|---|---|
| D13 | Payment link | After URL fix, n8n Edit Fields failed: "Cannot access 'arguments' due to security concerns" | Read loan_last4, amount, channel from the tool request | High | n8n expressions block any property named "arguments" (security sandbox); Vapi uses that name | Replaced Edit Fields with a 10-line JavaScript Code node | Passed 6 Dec (row in payment_links: 4821, 4500, whatsapp) |

D9 retest: passed 6 Dec after tool URL changed to production.

## Day 2 (6 Dec 2026)

| ID | Test | What happened | Expected | Severity | Root cause | Fix | Retest |
|---|---|---|---|---|---|---|---|
| T1 | CRM upsert | PTP call (Friday) updated Rahul in HubSpot: ptp, 11 Dec 2026, 4,500, positive, summary, call ID | Contact updated from call result | - | - | - | Passed (../screenshots/hubspot-contact-update.jpg) |
| T2 | Idempotency | Same call replayed 3x in n8n: each run ended at "Duplicate - skipped", CRM not re-written | No double write | - | - | - | Passed (../screenshots/duplicate-event-check.png) |
| D14 | Idempotency, sheet | 3 replays added 3 extra rows to the call log sheet | One row per call | Medium | Sheet node used Append, no dedupe | Append or Update Row, match on call_id | Fixed 6 Dec, confirm on next call |
| D15 | Idempotency, new borrower | "Already processed?" reads results[0] before Found; no contact found would error | Unknown borrower goes to Create | Medium | Check placed before Found | Optional chaining: results[0]?.properties?.last_call_id ?? '' | Fixed 6 Dec, confirm with new-borrower test |
| T3 | CRM note + hardship | Fresh call, borrower said lost job: note on Rahul's timeline "Outcome: hardship", summary says escalated to senior officer, recording link included | Dated note attached to contact | - | - | - | Passed (../screenshots/hubspot-call-note.png). Cosmetic: note shows "PTP: 0" when no promise; could hide PTP part when disposition is not ptp |
| T4 | Fault injection | Search Contact URL broken on purpose (/searchX). Node retried 3x (~8s), failed with "Method not allowed"; error handler wrote row to failed_events with workflow, node, error, execution link. Call log sheet still written (Append or Update). | Failure is retried, then logged, not lost | - | - | - | Passed (../screenshots/retry-fault-injection.png, ../screenshots/failed-events-log.png). URL restored after test |
| T5 | Escalation alert | Hardship call replayed: Gmail alert "Riya escalation: hardship - loan 4821" with reason job_loss, summary, recording, call ID, within seconds | Officer alerted on needs_human | - | - | - | Passed (../screenshots/escalation-email.png; crop own email address before publishing). Cosmetic: line breaks lost (Gmail node sends HTML); set Email Type = Text |
| T6a | Webhook auth (negative) | Fake POST to production call-results URL without x-riya-key header | Rejected | - | - | - | Passed: 403 "Authorization data is wrong!" (../screenshots/webhook-auth-403.png) |
| T6b | Webhook auth (positive) | Real call with x-riya-key header processed end to end (sheet, HubSpot, alert) | Accepted | - | - | - | Passed |
| D16 | Escalation logic | Borrower gave PTP (11 Dec, ₹4,500) but said "don't call again" out of frustration; needs_human=true, reason "other", escalation email sent | PTP recorded, no escalation; stop-calls captured as a contact preference | Medium (false alerts waste officer time) | needs_human had no definition in the structured output schema, so the model treated frustration as escalation | Defined needs_human strictly; added contact_request field (none/do_not_call/call_later/whatsapp_only) | Pending retest |

## Prompt v9 (6 Dec 2026): lessons from past audits of other bots (consolidated into final v10 the same evening: shorter, Top Rules first, same rules)

Not defects found in Riya. Preventive rules added from my earlier QA audits (a Ringg AI sales bot and a live admissions bot audited on Convin), before the 30-call test run. Previous versions are in (earlier prompt versions not included).

| Lesson from audits | Added to prompt / schema |
|---|---|
| Bot ignored what the customer said and kept to the script | LISTEN FIRST section: answer the latest statement first; listed "call changers" apply at any step |
| Repeated questions and closing lines | Never re-ask answered items; never repeat a sentence; close exactly once |
| Talked over the customer | Stop on "ruko / ek minute / wait"; respond to every part of a multi-part answer (main fix is Vapi turn-taking settings) |
| Confident wrong facts, "we don't have it" | Not in knowledge base means "officer will confirm", never "nahi hai"; no guessed numbers; EMI-only scope |
| Wrong assumption about speaker / channel | Family member with correct digits gets no details; "this is a phone call"; respectful "aap" even if caller uses "tu" |
| Request acknowledged but not saved | Busy: ask time and repeat it; don't-call acknowledged calmly; schema summary now must carry callback time and who spoke |
| Misheard words acted on | Ask to repeat when unsure; never guess a name, number, date or amount (main fix is transcriber settings) |
| Bot dodged "are you AI?" | Answers honestly: Nimbus Finance's automated assistant |

## Prompt v10 final (6 Dec 2026, before the 30-call run)

Consolidated v9 into one shorter prompt with six Top Rules first. Additions: strict off-topic guardrail (politics, advice, marketing etc.) and no role change on request; no bot-initiated follow-up calls (collections is not sales), except loan number not handy, borrower's own request, or officer callbacks; loan-number-not-handy flow (stay on line or call back); only one silent wait per call (loan-number search), any other dead air is a test failure. Archive: (earlier prompt versions not included).

## Day 3 test run (11-12 Dec 2026)

Round 1 (prompt v10): 17 tests, 86% on conversation checks, 0 critical failures. D16 retest passed (no escalation email for C28). Full results and defects D17-D28: voice-agent/day3/2-test-run-log.md.

Prompt v11 (12 Dec): fixes D19 (end call with endCall tool after one closing), D21 (7-day check on any date), D22 (send link only after channel chosen), D23 (switch to English on first full English sentence), D24 (second off-topic ask = close), D25 (credit-score impact is in scope), D26 (customer care number and 48 hours spelled out), D27 (date read-back as its own turn), D28 (officer call only for real escalations). v10 archived.

Round 2 (prompt v11, 12 Dec): 6 reruns, same tests 77% -> 94%; overall 86% -> 92%; 0 critical failures in both rounds; Riya ended all 6 calls herself. Remaining low-severity defects D29-D31 (see day3/2-test-run-log.md).
