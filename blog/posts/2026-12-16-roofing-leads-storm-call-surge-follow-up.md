---
title: How to follow up roofing leads after a storm call surge
description: After a hailstorm every roofer's phone rings at once. How to answer each call, book inspections and follow up, and what an AI agent cannot do.
date: 2026-12-16
slug: roofing-leads-storm-call-surge-follow-up
service: /plumbing/
service_label: AI phone agents for plumbing, HVAC and roofing
tags: roofing, storm leads, missed calls
---
After a storm, answer every call and text within minutes, offer each caller one concrete inspection slot, and log every lead so nobody is forgotten. An AI phone agent can do the answering, the slot-offering and the logging. It cannot climb a roof, judge damage, or promise what insurance will pay.

I have no roofing clients and no roofing results. What follows is how I would set this up, built from what I have tested on plumbing calls, and where that carries over and where it does not.

## Why does a storm turn into a call surge?

Hail is common enough to plan for. The Insurance Information Institute, citing NOAA's Storm Prediction Center, [counts 5,432 hail events in 2025](https://www.iii.org/fact-statistic/facts-statistics-hail).

These are US-wide figures, not roofing-specific. The same page says State Farm alone paid out over $5.6 billion in hail claims that year. They show the size of the problem. They do not tell you how many calls your phone will get.

Imagine it. Your crew is on a roof in the next county. Your office manager is on a call with an adjuster. Every call after the second goes to voicemail. I wrote about [why voicemail loses leads](/blog/voicemail-where-leads-die/), and a storm day is the extreme case.

## What does a roofing lead want in the first few minutes?

My view, not a measured ranking:

1. **Proof that someone is coming.** Not a quote. A name and a time for an inspection.
2. **Help right now.** Is water coming in? Can a tarp go on tonight?
3. **Reassurance that you have done this before.** They do not need coverage advice from you.

In my view, a reply that covers the first two gives a caller a reason to wait for you. A voicemail box gives them neither.

## What should the first reply say?

Keep it short and put the next step in it. Here is a draft text for a missed call:

> Hi, this is Your Roofing Co. Sorry we missed you. Is water coming in right now? Reply YES or NO, and we'll offer you the next inspection slot.

Then design three branches. This is a design to build and test, not behaviour I have shown on roofing calls:

- **YES, water coming in.** A person is alerted and calls back. The agent does not decide whether a tarp can go on. It says a person will call, and says when.
- **NO, just damage.** The agent offers two inspection windows, takes the address, and records the name, number and what the caller saw (shingles, a dent in the gutter, a stain).
- **Someone asks about price.** Give a fixed number only if you loaded one, such as an inspection fee. A roof replacement price needs someone to look at the roof.

For the wording of the text itself, see [how to write a missed-call text-back message that gets a reply](/blog/missed-call-text-back-message-that-gets-a-reply/).

## What from my plumbing tests carries over to roofing?

Speed and logging carry over. A live agent answers in about 1 second. In my Blue Ridge recovery demo, a plumbing business (the [plumbing, HVAC and roofing page](/plumbing/) shows the offer), a missed call gets a text in 8 seconds and an AI callback in 52 seconds.

The demo is one AI agent, built on Retell (a voice-agent platform) with GPT-4.1, that must record the call's outcome in a `log_outcome` step before it hangs up. Its pipeline moves each lead through Missed, Texted, Called and Booked. The same stages fit a roofing lead, but I have not built a roofing version.

The emergency handoff is the part to test hardest.

My test suite runs 38 simulated callers and 114 calls per run, for about $0.25 a run. On its first run, a cheaper model missed 5 emergency handoffs in 41 plumbing calls. A caller saying "there is water coming through the ceiling" is the roofing version of that call, so call your own agent with it before a storm, not during one. I explain the method in [how I test AI phone agents](/blog/how-we-test-ai-phone-agents/).

## What will it cost, and what does a surge add?

My Missed-Call Recovery agent was priced at $0 setup and $397 a month, with 500 minutes included, then 15 cents a minute. That $397 was a founding price that ended on 15 December 2026, so confirm current terms on the [pricing page](/pricing/). The 500-minute allowance and 15 cent rate are what matter for a surge.

A surge can use more minutes than a normal month.

Say 200 storm callers talk to the agent for 3 minutes each. That is 600 minutes, and the 100 over the limit cost $15 at 15 cents. The arithmetic is mine, an example and not a result from a roofing client. Do the same sum with your own call counts.

## What should the follow-up look like after the first day?

The first reply gets the inspection booked. In my view, many jobs are lost in what comes after. This is a plan to build, not one I have run on roofing leads:

- **Same day, no answer to the first text.** One call attempt, then one more text with the inspection window. Stop there. In my view, more than that starts to feel like pestering.
- **Next morning.** Anyone still in "Texted" or "Called" gets one human call. A person calls the owner who wrote "YES" to the water question first.
- **After the inspection.** Send the written estimate the same day, and set a check-in call two days later. Ask what is holding it up and note the answer in the lead record.
- **No-shows.** Text once to move the slot. If they do not answer, mark the lead closed so it stops clogging the list.

The pipeline stages from the demo (Missed, Texted, Called, Booked) cover the first part. Estimate follow-up needs stages you add yourself.

## When is an AI agent not the right choice for a roofer?

- **It cannot inspect a roof.** It takes the details. A person still has to climb up.
- **It cannot tell a caller what insurance will pay.** That depends on the policy and the adjuster. The agent should say so, not guess.
- **It cannot promise a crew date you cannot keep.** Load only the inspection slots you really have. If your crews are full for three weeks, an agent makes the queue tidy, not shorter.
- **It may add little if you already answer every call.** If you pick up nearly every call, there is little for an agent to recover. Count your missed calls first.

## How should you talk about insurance and scam contractors?

Say as little as you must, and say it accurately.

The FTC warns that [weather emergencies attract scammers and unlicensed contractors](https://consumer.ftc.gov/consumer-alerts/2024/01/tracking-first-winter-storms-year-so-are-scammers), who "appear right after a storm." It advises that you never pay in cash and hire only licensed and insured contractors. That alert is from January 2024 and about winter storms, but the advice is about any storm.

The NAIC adds that [you are not required to sign an assignment of benefits](https://content.naic.org/article/consumer-insight-after-storm-read-fine-print-avoid-signing-away-your-insurance-benefits) to have repairs done, because once signed, the policy's rights go to a third party.

Your agent should not give legal or insurance advice. It can say a person will explain the paperwork on the inspection visit.

## Checklist for the next storm

- Count your missed calls in your last busy week. Note how many were new customers.
- Set the inspection slots you can really keep for the next 7 days.
- Write the three replies above: water coming in, damage only, price.
- Call your own number three times: once with water coming in, once with a price question, once asking about insurance. Check each reaches the right place.
- Work out your minute limit and what 200 callers would cost.
- Decide who reads the lead list each morning, and by what time.
- To hear how an agent answers a missed call, try the [recovery demo](https://voicedesk-h31g.onrender.com/agent/recovery). It is built for plumbing.
