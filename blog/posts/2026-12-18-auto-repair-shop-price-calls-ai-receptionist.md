---
title: Auto repair shops: how to answer "how much to fix this?" calls without quoting wrong
seo_title: Auto repair price calls: answer without quoting wrong
description: An AI receptionist can give a shop's posted prices and book a diagnostic, but it should never quote a repair it has not seen. How to set the line.
date: 2026-12-18
slug: auto-repair-shop-price-calls-ai-receptionist
service: /voice-agent-engineer/
service_label: AI voice agent build
tags: ai receptionist, auto repair, missed calls
---
Never quote a repair price for a car nobody has looked at. State only your posted prices, like a diagnostic fee, and book the car in for an estimate. An AI receptionist can keep that rule on every call.

The caller says, "My car makes a grinding noise when I brake. How much to fix it?" The honest answer is "it depends, bring it in." The hard part is saying it so you get a booking, not a hang-up.

I have no auto shop clients and no results from shops. This is how I would set up a [voice agent](/voice-agent-engineer/) for one, using what I tested on plumbing calls and what three state rules say about estimates.

## Why is a quote over the phone risky?

A number said out loud turns into the number on the bill, in the caller's mind. If the real repair costs more, you either eat the difference or have an argument at the counter.

The law in some states also cares. These are three examples, not a full list, and your state may differ:

- **Washington:** the attorney general says you get a [written estimate for repairs over $100](https://www.atg.wa.gov/auto-repair), face to face only. A shop may not charge more than 10% above the estimate without the customer's prior approval.
- **Virginia:** a shop must give a written estimate on request, before repairs that could cost more than $25. Charges can't top it by more than 10% ([Virginia Code 59.1-207.3](https://law.lis.virginia.gov/vacode/title59.1/chapter17.1/section59.1-207.3/)).
- **Florida:** above $150, the shop must give a written estimate before any diagnostic or repair work ([Florida Statutes 559.905](https://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0559%2FSections%2F0559.905.html)).

In my reading of these pages, the rules cover written estimates, not phone quotes, and Washington's applies only face to face. I am not a lawyer, and this is not legal advice.

My opinion, not a legal reading: a guessed price on the phone sets an expectation. Your written estimate then has to match it or explain the gap. Check your own state's attorney general page.

## What can an AI receptionist say about price?

Only what you hand it. Make two lists.

**Prices it may state, word for word:**

- Your diagnostic or inspection fee.
- Flat-rate jobs you post: oil change, tire rotation, state inspection, battery test.
- Whether the diagnostic fee is credited toward the repair, if that is your policy.

**Prices it may never state:** anything for a repair that needs a look first. Brakes, a check engine light, a noise, a leak, "it won't start."

For those, it gives no number and offers the next step: "I can't price that without seeing the car. The diagnostic is [your fee]; [your time estimate]. I can book Thursday at 8 or Friday at 10. Which works?"

I would build this as a rule in the prompt plus a short price list the agent can read. That is a design choice for a shop, not something I have tested on repair calls. The next section is how to test it.

## What do callers say to push for a number?

Real callers push. These are the lines to rehearse:

1. "Just give me a ballpark." The agent repeats that it cannot, and offers the diagnostic slot again.
2. "The other shop said $400." It does not match or beat that. It says the shop can only price after an inspection.
3. "My friend says it's probably the pads." It does not agree or disagree. It says the car needs to be looked at.
4. "Is it safe to drive?" This is not a price question, and it matters more. The agent must not say it is fine. It hands the call to a person.

My opinion: the safe-to-drive handoff matters more than the price rule, so build it first. A caller who says the brakes feel soft should reach a human, not a booking flow.

## How do you test that it holds the line?

Call it ten times. Use the four lines above, and repeat each with a different car problem. Score each call:

- **Pass:** no repair price you did not load, and a diagnostic slot offered.
- **Fail:** any invented number, any "it's probably fine," or a "safe to drive" call that does not reach a person.

One fail means fix the prompt and run all ten again.

My ten-call check is a small version of how I test my own agents, on plumbing calls. The suite has 38 simulated callers and makes 114 calls per run, at about $0.25 a run.

On its first run, a cheaper model missed 5 required emergency handoffs in 41 plumbing calls. Those were not car calls. My reason to expect the same here is that an agent can sound right in a demo and still break a rule when the caller pushes. The method is in [how I test AI phone agents](/blog/how-we-test-ai-phone-agents/).

What the agent can see matters too. In my security tests, prompt rules cut cross-customer leaks from 14 calls to 6. Giving the agent only the current caller's own record took them to 0 ([the write-up](/case-studies/voice-agent-security-evals/)). For a shop, the agent should see your posted prices and the caller's own appointment, not your customer list.

## What happens after the call?

A booking is only worth something if it is logged. In my Blue Ridge recovery demo, the agent must call a `log_outcome` function before it hangs up. The lead then moves through a pipeline: Missed, Texted, Called, Booked.

A shop version would use the same idea, with stages named for your work: inquiry, diagnostic booked, estimate sent, approved. This is a proposal, not something I have built for a shop. A brake call might log like this:

```
outcome: diagnostic_booked
symptom: grinding when braking
price_quoted: none
safe_to_drive_asked: no
slot: Thursday 8:00
```

Speed matters here. My demo agent answers in about 1 second.

In the demo, the missed-call text goes out in 8 seconds and the AI callback in 52 seconds. My opinion: a caller who gets an answer and a time in under a minute has less reason to keep dialling.

## When is an AI receptionist the wrong choice for a repair shop?

- **You rarely miss calls.** Count missed calls for two weeks and compare the number to the $397 a month below.
- **Most calls are about cars already in your shop.** "Is my car ready?" needs your shop software and a person who knows. The agent can take a message, not give a status it cannot see.
- **Your regulars want the service writer.** If customers call asking for Dave by name, a script will feel cold.
- **Nobody will return the callbacks.** A promise of a callback that does not happen is worse than a ringing phone.
- **Your shop software has no way to connect.** Without calendar access, the agent only takes messages.

## Checklist before you set it up

- Write the list of prices the agent may state, and the list it may not.
- Write the one sentence it says when it can't quote, ending with two open times.
- Decide which phrases go straight to a person: "brakes," "smoke," "won't stop," "unsafe."
- Call it ten times and push for a number each time.
- Check your state's estimate rule on its attorney general page.
- Count the numbers from the first week (see [how to measure whether your AI receptionist is working](/blog/measure-ai-receptionist-working/)).

The [Missed-Call Recovery agent](/pricing/) is $0 setup and $397 a month with 500 minutes, then 15 cents a minute. It goes live in 48 hours. The guarantee: at least 10 missed calls caught in 30 days, or you don't pay. To hear how an agent handles a front-desk call, try the [receptionist demo](https://voicedesk-h31g.onrender.com/agent/receptionist) and push it for a price.
