---
title: What an AI phone agent can't do (and when you still need a person)
seo_title: What an AI phone agent can't do, and when to use a person
description: What an AI phone agent can't do: judge a job, confirm a transfer, update its own facts, or calm an angry caller. Limits from vendor docs and my tests.
date: 2026-12-11
slug: what-an-ai-phone-agent-cant-do
service: /plumbing/
service_label: AI phone agent for plumbing and HVAC
tags: ai phone agent, limits, human handoff
---
An AI phone agent can't judge a job it can't see, calm a caller who is angry, or know anything you did not give it. It also can't always tell you whether a transfer to a person actually connected. For those calls you still need a person, and the agent's job is to get them there quickly.

None of this means the technology is weak. It means the work splits cleanly: the agent takes routine calls, and a person takes the rest. Here is where the line sits, with the limits that vendors document and the ones my own tests found.

## Can it judge what is wrong from a description?

No. A caller says "the water heater is making a noise." A technician asks questions and may still need to see it. Say the quote could be a $90 fix or a full replacement (an example, not a real job). An agent can collect the make, the age, the address and a time that works. It cannot say which.

So the right agent does not diagnose or quote repairs. It quotes the one fee it was given, such as a dispatch fee, and books a visit. My [plumbing agent page](/plumbing/) describes exactly that: the agent quotes the dispatch fee and books the visit.

If your callers mostly ask "how much to fix this?", read my post on [what happens when the agent does not know](/blog/ai-receptionist-doesnt-know-the-answer/) before you buy anything.

## Can it always hand a call to a person?

Not reliably, and this is the limit I would check first. Two things go wrong: the handoff does not happen when it should, or it happens and nobody picks up.

On the first, my test suite found it. It has 38 simulated callers and runs 114 calls per run, for about $0.25.

On its first run, a cheaper model missed 5 required emergency handoffs in 41 plumbing calls. That is why handoff rules get tested, not assumed ([how I test](/blog/how-we-test-ai-phone-agents/)).

On the second, the vendors say so in their own docs. Vapi's [call forwarding page](https://docs.vapi.ai/call-forwarding) says that with a default blind transfer (the call is handed off without waiting for anyone to answer) on Twilio, Telnyx or Vonage, "a busy or unanswered call ends." It also says no server message reports a failed phone or SIP transfer, and that a call ending as forwarded "doesn't confirm the destination answered or even received the call."

The agent says "I'm connecting you to the on-call tech." The line goes quiet. Per those docs, your logs may not show that the handoff failed.

Retell has its own limits. Its [transfer docs](https://docs.retellai.com/build/single-multi-prompt/transfer-call) say transfer works on phone calls only, not web calls, and that the caller ID shown to your tech depends on provider support. If override is not supported, the transfer fails. Twilio supports it on warm and cold transfers; Telnyx only on cold ones.

One more limit of my own: my test agents have no live transfer tool yet. A "handoff" in my suite means an escalation outcome, not a ringing phone. If a live transfer matters to you, ask the builder to show it on a real phone with your real on-call number, including the case where nobody answers.

## Does the person get the context?

Often not. Vapi's docs say the transfer destination receives no transcript, variables or assistant context. The tech picks up cold and asks "what's the problem?" again.

The caller has just explained it once. Asking twice is the part that feels like bad service.

The fix is outside the call. Have the agent send the summary to the person by text or into your CRM before it transfers, and test that it arrives. In my recovery demo, a single-prompt Retell agent on GPT-4.1, the agent must call a `log_outcome` function before it hangs up, so every call ends with a saved record. That is a prompt rule, not a guarantee, but a missing record is easy to spot.

## Does it keep its facts up to date?

No. It knows what you wrote down. If your hours, prices or service area change and nobody updates it, it keeps quoting the old ones.

Retell's [knowledge base docs](https://docs.retellai.com/build/knowledge-base) are blunt about this. Uploaded documents and pasted text can't be refreshed, so a changed file needs a fresh upload. They also say retrieval may be less reliable for tabular or image-heavy content.

Picture a plumber who raises the dispatch fee from $89 to $109 in January. If the agent still says $89, every caller is quoted a price the business will not honor. That is a new problem the agent created, and a voicemail would not have.

Someone should own the agent's data and check it when prices change.

## Can it handle an upset caller?

It can stay polite. It can't repair the relationship. Say the caller opens with "your guy was here Tuesday and the leak is back." Politeness does not help. That customer wants a person to say "I'm sorry, I'll fix it."

Retell's [turn-taking guide](https://www.retellai.com/learn/how-ai-voice-agents-handle-interruptions-and-natural-turn-taking) calls a caller's repeated attempts to reach a person "not a tuning problem" but a "handoff signal." I agree. If a caller says "representative" twice, the agent should stop trying to help and route the call.

## Can it take emergencies on its own?

It should not run them. For danger to people, my post on emergencies argues the agent should say one safety sentence telling the caller to leave and call 911, and nothing more. I cover the full script, in [how an AI phone agent handles emergency calls](/blog/ai-phone-agent-emergency-calls/).

## When is an AI phone agent the wrong choice?

- **Most of your calls are unusual.** If nearly every caller has a custom question, the agent escalates nearly every call. You have bought an expensive message taker.
- **Nobody will answer the handoff.** If your on-call phone often goes unanswered, a transfer only moves the silence from one place to another. Fix the on-call routine first.
- **Your data changes weekly and nobody owns it.** The agent will drift out of date.
- **Your calls are mostly complaints, sensitive news or long consultations.** A human [answering service may fit better](/blog/ai-receptionist-vs-answering-service/).
- **You miss very few calls.** If your phone is answered nearly every time, there is little to recover. Count your missed calls for two weeks before you pay for anything.

## What does it do well, then?

The routine calls. A missed call gets a text in 8 seconds and an AI callback in 52 seconds in my Blue Ridge demo, and the agent answers in about 1 second. It books the job and logs an outcome, and in my test suite, a hard call ends in an escalation outcome.

## Checklist before you rely on one

- Write down which calls a person must always take, and put that list in the prompt.
- Ask the builder to demo a live transfer on a real phone, including nobody answering.
- Check that a call summary reaches your team before the transfer, not after.
- Name the person who updates the agent's data when prices change.
- Call the agent ten times with a question it cannot know, and count the guesses.
- Read the first week of call logs. See [what to check](/blog/measure-ai-receptionist-working/).

If the numbers look right for your business, my [pricing](/pricing/) shows what it costs: $0 setup and $397 a month with 500 minutes, then 15¢ a minute, and you don't pay if it catches fewer than 10 missed calls in the first 30 days.
