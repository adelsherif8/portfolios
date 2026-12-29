---
title: Property management maintenance calls: how to triage them with an AI phone agent
seo_title: Triage maintenance calls with an AI phone agent
description: An AI phone agent can sort tenant maintenance calls into emergency, urgent and routine, and hand the real emergencies to a person. Here is how to set it up.
date: 2026-12-29
slug: property-management-maintenance-calls-ai-phone-agent
service: /voice-agent-engineer/
service_label: AI voice agent build
tags: property management, maintenance calls, ai phone agent
---
Yes, an AI phone agent can triage maintenance calls, as long as it only sorts them. It asks a few fixed questions, puts each call in emergency, urgent or routine, logs it, and hands anything dangerous to a person. It should never diagnose a problem or promise a repair time.

A tenant calls at 11 p.m.: "There's water coming through my bathroom ceiling." That could be a burst pipe upstairs or a slow drip from a tub. Someone has to ask a few questions to tell which. That is the part an agent can do on every call, at any hour.

I have no property management clients and no results from one. This is how I would build it for a manager, using what I tested on plumbing calls. The [voice agent build](/voice-agent-engineer/) page covers the service.

## What should the agent sort calls into?

Three buckets are enough. Buildium's [maintenance response guide](https://www.buildium.com/blog/maintenance-response-times-tips/) suggests these targets:

- **Emergency** (flooding, no heat in cold weather, a gas smell, major electrical problems, major leaks): immediately to a few hours, at any hour.
- **Urgent** (a broken refrigerator, a minor leak, AC failure in hot weather): the same or next business day.
- **Routine** (a dripping faucet, a cosmetic repair): acknowledge in 24 to 48 hours, schedule within days.

Your lease and local rules may set different lines. FindLaw says a landlord [must respond in a reasonable amount of time](https://www.findlaw.com/legalblogs/law-and-life/no-heat-what-are-your-legal-options/), which can mean as soon as possible in freezing weather. Buildium notes that some states set specific windows, so check yours. I am not a lawyer.

Write your own list, and have the agent read it, not guess. My opinion: when the agent is unsure, it should go up one bucket, not down.

## Which calls should skip the agent and reach a person?

Some calls are not maintenance calls. Fire, smoke, a gas smell, or anyone feeling ill from fumes should go to 911 before any work order (check your local fire department's advice). On carbon monoxide, the U.S. Consumer Product Safety Commission says [get outside to fresh air immediately, and then call 911](https://www.cpsc.gov/Safety-Education/Safety-Education-Centers/Carbon-Monoxide-Information-Center).

Build the first sentence of the agent's answer around that: "If anyone is in danger, hang up and call 911 now." Then it transfers the call to your on-call person's phone, or texts them if they don't pick up, and logs it.

The same rule applies to a tenant who says someone is hurt, or that they feel unsafe in the unit. The agent does not collect a work order. It hands off.

My own test suite shows why. It has 38 simulated callers and makes 114 calls per run, at about $0.25 a run.

On its first run, a cheaper model missed 5 required emergency handoffs in 41 plumbing calls. Those were plumbing calls, not tenant calls, but the failure is the one I would check first here: the agent sounds fine and still skips the handoff. The method is in [how I test AI phone agents](/blog/how-we-test-ai-phone-agents/).

## What questions does the agent ask?

Keep it to four or five, in this order:

1. Is anyone in danger right now?
2. Which unit and address, and what is the best number to reach you?
3. What is happening, in your words?
4. Is water, smoke, or a smell spreading right now?
5. Is the unit without heat, water or power?

Then it says what happens next, using your wording: "I've logged this as an emergency and I'm paging the on-call technician now." It does not say when someone will arrive unless you load that rule.

The word "emergency" matters. If the agent says it, the tenant expects a fast response. Do not let the agent label a call an emergency unless your list says so.

## What should it write down?

A work order your team can act on without calling back. In my Blue Ridge recovery demo, a single-prompt Retell agent on GPT-4.1 must call a `log_outcome` function before it hangs up, so no call ends unrecorded. A maintenance version would log something like this:

```
priority: emergency
unit: 4B, 212 Oak St
issue: water through bathroom ceiling
spreading: yes
water_shutoff_known: no
callback: 555-0142
handoff: on-call paged
```

That is a proposal, not something I have built for a property manager. The demo's pipeline moves Missed, Texted, Called, Booked. A manager's would use stages like Reported, Triaged, Dispatched, Closed.

## How do you stop it leaking one tenant's details to another?

It should see only the caller's own unit. In my security tests, prompt rules and data delimiting cut cross-customer leaks from 14 to 6. Giving the agent only the current caller's record took them to 0 ([the write-up](/case-studies/voice-agent-security-evals/)).

For a manager, that means the agent knows the caller's unit and open tickets. It does not see the tenant list, other units, or owner contact details.

## How fast does a tenant expect an answer?

Fast. Buildium's survey of 1,500 renters, cited in its [response guide](https://www.buildium.com/blog/maintenance-response-times-tips/), found 84% expect a response within 24 hours and 61% expect the same day or faster. The guide also reports that renters who are satisfied with maintenance are 57% more likely to plan to renew their lease. These are survey answers, not proof an agent changes renewals.

My demo agent answers in about 1 second. In the demo, the missed-call text goes out in 8 seconds and the AI callback in 52 seconds. A tenant at 11 p.m. gets a real answer in a second, not a voicemail beep.

## When is an AI phone agent the wrong choice for a property manager?

- **You manage a few units.** If you rarely miss a maintenance call, count them for two weeks and compare that count with the cost of the agent.
- **Most calls are emergencies.** In older buildings, a human on-call line may be the better first answer, and the agent only a backup.
- **You have no on-call person.** An agent that pages nobody is worse than a ringing phone. The handoff needs a human who picks up.
- **Your lease sets legal response times you cannot meet.** An agent logs the call faster. It cannot send a plumber.
- **Tenants mostly use an app or portal.** Fix the portal first.

An agent also cannot judge a damaged ceiling it cannot see, and it cannot enter a unit.

## Checklist before you set it up

- Write your three buckets, with the exact problems in each.
- Name the on-call person for emergencies and a backup.
- Write the 911 sentence, and the list of phrases that trigger it.
- Limit what the agent can see to the caller's own unit.
- Call it ten times with a different problem each time, and count how many emergencies reach a person. See [how to measure whether your AI receptionist is working](/blog/measure-ai-receptionist-working/).

The [Missed-Call Recovery agent](/pricing/) goes live in 48 hours, with a guarantee of at least 10 missed calls caught in 30 days or you don't pay. The pricing page has the current price. To see how an agent logs an after-hours call, open the [receptionist demo dashboard](https://voicedesk-h31g.onrender.com/agent/receptionist), where you can also ask me for a private demo call.
