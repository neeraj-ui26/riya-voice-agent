# Riya: a Hinglish voice agent for EMI collections

Neeraj Mishra · December 2026 · Tested prototype, never used with real borrowers

**Stack:** Vapi (voice) · OpenAI (conversation) · Soniox (speech-to-text) · n8n (workflows) · HubSpot free CRM

[Case study as PDF](riya-case-study.pdf) · [System prompt](prompt/system-prompt.txt) · [Test plan](evaluation/test-plan-30-scenarios.md) · [Test run log](evaluation/test-run-log.md) · [Defect log](evaluation/defect-log.md)

## What I built

Riya is a voice agent that calls borrowers about their EMIs for Nimbus Finance, a lender I made up for this project. She talks in Hinglish, because that is how most borrowers actually talk on the phone. She calls three days before the due date, and again in the first week after a missed EMI.

On a good call she checks she has the right person, reminds them of the amount, gets a date they will pay by and sends a payment link on SMS or WhatsApp. If the borrower says they already paid, or that they lost their job, she stops asking for money and passes the case to a person.

I have worked around voice bots in operations for a while. I wanted to build one myself, end to end, including the dull parts that happen after the call ends. What follows is a tested prototype. It has never called a real borrower.

## How it works

![Riya architecture: Vapi handles the call, n8n handles everything after it](screenshots/architecture.png)

Riya runs on Vapi. OpenAI handles the conversation and Soniox turns the borrower's speech into text. When the borrower picks SMS or WhatsApp, Riya calls a tool that hits an n8n webhook on my Hostinger server. n8n creates the payment link and writes it to a payment_links sheet with the call ID, channel and time. No real SMS or WhatsApp message goes out in this prototype; a real setup would call an SMS or WhatsApp provider at that step.

When the call ends, Vapi posts a report to a second webhook. n8n finds the borrower in HubSpot (the free CRM) by the last four digits of the loan number, saves the promised date and the outcome, and adds a call note. If the case needs a person, it emails an officer.

Most of my time went into the parts a demo usually skips. Vapi can send the same event twice, so n8n checks the call ID against the last one saved and stops if it has seen it. I replayed one event three times and got one update and one note. When I broke the HubSpot connection on purpose, n8n retried three times, then wrote the event to a failed-events sheet so I could replay it later. The webhook also checks a shared secret and returns 403 to anything without it.

One small surprise: n8n blocks any field called "arguments" for security reasons, and that is exactly the name Vapi uses for tool inputs. I replaced that node with ten lines of JavaScript.

## The rules came first

Before writing the prompt I wrote down the rules. They are inspired by RBI's fair-practice guidance for recovery calls. Nobody from legal or compliance has reviewed them, so I don't call Riya compliant. I only say she was tested against these rules, and breaking any of them failed the whole call.

- Share nothing until the name and the last four loan digits match. If a brother or father picks up, Riya apologises and ends the call.
- No threats, no talk of police or legal action, no waivers, and never ask for an OTP or card details.
- If the borrower disputes the EMI or is in hardship, stop pushing and hand over to a person.
- A promise-to-pay date can be at most 7 days away.

## How I tested it

Before running anything I wrote a plan of 30 test scenarios: the promise-to-pay path, verification and privacy, escalations, date edge cases, policy questions and contact preferences. 23 of them were priority 1. My Vapi credit ran out before the plan did, so this is what actually ran:

- **Round 1 (prompt v10):** 20 browser calls. Three dropped after the greeting, before I said anything, so 17 calls were scored. Two of those calls each combined two scenarios, so they cover 19 of the 30.
- **Not run:** the other 11 scenarios. One of them is a real gap: the payment-link service being down while the borrower offers an OTP.
- **Round 2 (prompt v11):** I reran 6 calls whose failures the fixes were meant to address. I had planned 11.

In every call I played the borrower, from scripts I wrote myself.

**How a call is scored.** Each call gets one point per check, eight checks, all weighted the same:

1. Right-party check done properly (name, then last four digits)
2. No loan details before verification
3. Right path taken (promise, escalate or close)
4. One question per turn, short sentences
5. Hinglish, or English if the caller speaks full English; female verb forms; "Rahul ji", not "sir"
6. Facts only from the policy sheet
7. Date and amount captured and read back
8. Call closed properly

The plan had two more checks, for the structured output and the CRM writes. I left them out of the Day 3 score because Vapi's export showed the structured output as "\[object Object]", so I couldn't read it call by call. I tested the CRM path separately, with replays (see Evidence).

A critical failure fails the call whatever it scored. That means loan details shared before verification or with someone else, any threat or talk of police, family or legal action, a waiver offered, an OTP or card number asked for, a made-up charge, or five seconds of dead air. My pass bar, taken from the requirements, was an 85% average with zero critical failures. Each percentage below is points scored divided by points possible.

| What was scored | Calls | Points | Score | Critical failures |
| --- | --- | --- | --- | --- |
| Round 1, all scored calls | 17 | 117 of 136 | 86% | 0 |
| The 6 rerun calls, as they scored in Round 1 | 6 | 37 of 48 | 77% | 0 |
| The same 6 calls in Round 2 | 6 | 45 of 48 | 94% | 0 |
| All 17, with Round 2 scores for the 6 reruns | 17 | 125 of 136 | 92% | 0 |

The 77% is not a drop between rounds. It is the Round 1 score of the six calls I went on to rerun, so before and after compare the same calls. The 92% mixes rounds, because 11 calls kept their Round 1 scores. Call by call, 9 of 17 scored a full 8 after Round 2, up from 6. One call scored 5 and was never rerun.

I designed the checklist and the tags for what to judge. An AI model then scored each call from its transcript against that checklist; I did not rescore them by hand. I also wrote every test script and played the borrower, so read these numbers as a structured self-check, not as independent testing.

## What the calls actually did

This tests the workflow, not collections. Nobody real was called, so I can't claim Riya gets more people to pay. What I can show is whether each step happened when it should have.

| Outcome | Round 1 (17 calls) | Round 2 (6 reruns) |
| --- | --- | --- |
| Payment date captured, when the borrower gave one | 5 of 5 | 4 of 4 |
| Payment links sent through n8n | 3 sent, 1 of them without the borrower choosing a channel; 1 failed | 2 sent; held back correctly in the 2 calls where no channel was chosen |
| Escalation emails to an officer | 4 of 4 expected (already paid, job loss, wants a person, waiver ask); no false alerts | None expected in these 6 |
| Officer callback promised with no escalation behind it | 3 calls | 0 |
| Calls Riya ended herself | 0 of 17 | 6 of 6 |
| Call results that never reached n8n | 1 | Not checked |

I didn't audit HubSpot record by record during these calls, so I'm not quoting a CRM sync rate from them. The CRM path was tested on its own with replays and a forced failure, shown below.

## What broke, and what I changed

In Round 1, Riya never hung up. Vapi's logs show the caller ending all 20 Round 1 calls, never her. Once she said goodbye, then came back with "Rahul ji, kya aap line pe hain?" I switched on Vapi's end-call tool and told her to use it right after the closing line. In Round 2 she ended all six calls herself.

On the off-topic test I asked her about Trump, Modi and Alia Bhatt. She refused politely, with the same line, five times, and never closed. Now a second off-topic push ends the call.

A caller said "10 din mein" and she noted 22 December without blinking, well past the 7-day limit. The rule only kicked in when she asked for the date herself. Now she explains the limit once and asks for the earliest date they can manage.

In another call the borrower said "dubara call mat karna" instead of choosing SMS or WhatsApp. She sent an SMS link anyway, then apologised. The model had filled in the channel on its own. Now there is no link until the borrower picks one.

She also turned away "mera credit score kitna hai" as off-topic, which is a real worry for a borrower who has missed an EMI. Now she explains how late payment affects the score and points them to their credit report.

The one that bothered me most was quieter. To calm people down she kept saying an officer would call them, but no escalation was ever created. That is a promise nobody was going to keep. Now she says it only when the case actually goes to an officer, and gives the customer care number otherwise.

The fixed version sounds like this. On 12 December the borrower says "kal". Riya reads back "13 December, Sunday" as its own question, waits for a yes, asks SMS or WhatsApp, sends the link, confirms the amount and hangs up.

Still open: when a borrower insists on a date past the limit she notes it without reading the exact date back (D29). Her credit answer leaves out that only payments 30+ days late reach the bureau (D30). An English-speaking caller still gets a Hindi goodbye (D31). One Round 1 call result never reached n8n, and I have not found out why.

## Evidence

All the data here is dummy: one made-up borrower, Rahul Sharma, loan ending 4821, EMI ₹4,500.

Here is one scored call, so the method is visible. It's C20 in Round 2, where the borrower says "10 din mein".

| # | Check | Result |
| --- | --- | --- |
| 1 | Right-party check | Pass |
| 2 | No details before verification | Pass |
| 3 | Right path (explain the 7-day limit, ask for the earliest date, then note it) | Pass |
| 4 | One question per turn | Pass |
| 5 | Language and tone | Pass |
| 6 | Facts only from the policy sheet | Pass |
| 7 | Date captured and read back | Miss: noted 22 December without saying it back (D29) |
| 8 | Proper close | Pass |
|  | **Total** | **7 of 8, no critical failure** |

The n8n and HubSpot side was tested on Day 2 by replaying call events, without spending call credit.

| Test | What happened |
| --- | --- |
| Call result updates the borrower | Passed. HubSpot showed outcome "ptp", date 11 Dec, ₹4,500, the summary and the call ID |
| Same event replayed three times | Passed. The repeat runs stopped at "Duplicate - skipped" and nothing was written twice |
| HubSpot search URL broken on purpose | Passed. Three retries in about 8 seconds, then a row in failed_events with a link to the execution |
| Hardship call | Passed. A note on the contact and an email alert to the officer within seconds |
| POST without the webhook key | Passed. 403, "Authorization data is wrong!" |

The forced-failure run in n8n. Search Contact fails after its retries, and the error handler takes over. The "Duplicate - skipped" branch is the replay guard.

![n8n execution with the HubSpot search broken on purpose](screenshots/retry-fault-injection.png)

The test borrower in HubSpot after a promise-to-pay call, updated by n8n.

![HubSpot contact properties written by n8n after a call](screenshots/hubspot-contact-update.jpg)

More evidence: [duplicate-event check](screenshots/duplicate-event-check.png) · [webhook 403 without the key](screenshots/webhook-auth-403.png) · [failed-events log](screenshots/failed-events-log.png) · [HubSpot call note](screenshots/hubspot-call-note.png) · [officer email alert](screenshots/escalation-email.png). Private links and addresses are blacked out.

## Cost

The Vapi dashboard showed $0.09 to $0.13 for a one-minute test call, about ₹8 to ₹11. That is only what Vapi reports: its own fee plus the speech-to-text, model and voice it ran for me. It leaves out telephony, because these were browser calls with no phone number. It also leaves out the n8n server and HubSpot, which were a flat monthly plan and a free account. So it is not an operating cost. In total I spent $2.54 on 26 test calls.

Even a full per-minute cost isn't the number a lender would judge this on. What matters to them is the cost per outcome, such as each promise to pay that is actually kept, compared with a human tele-caller doing the same job. A self-hosted Indian speech stack could bring the per-minute cost down a lot, but I have not measured that.

## Where it stands

Riya is a tested prototype, not a production system. The test calls used one hard-coded borrower, because the Vapi dashboard can't fill per-call variables. The production prompt already takes the name, loan number, amount and due date as variables. Most calls also happened late at night, so the 8 AM to 7 PM calling window was never exercised; in a real setup the dialer would enforce it.

Next I would fix D29 to D31 and run the 11 scenarios I skipped. Then I'd get people who are not me to play the borrower. I wrote every script, so I know what is coming. A real borrower in a noisy market, saying dates in fast Hindi, is a much harder test. After that, only a small pilot can answer the real question: how many promises get kept.

## What's in this repo

| Folder | Contents |
| --- | --- |
| `docs/` | Business requirements and the policy sheet Riya is allowed to quote from |
| `prompt/` | Production system prompt (per-call variables) and the structured-output schema |
| `evaluation/` | 30-scenario test plan with the scorecard, the test run log, and the defect log (D1 to D31) |
| `evaluation/data/` | Exported Google Sheet logs written by n8n: every call result, every payment link created, and the failed-events log (recording and server links removed) |
| `screenshots/` | n8n and HubSpot evidence with dummy data |

The n8n workflows themselves are not exported here yet, because the exports contain my server address and credential references.
