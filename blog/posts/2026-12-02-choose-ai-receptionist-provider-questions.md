---
title: How to choose an AI receptionist provider: 10 questions to ask
seo_title: Choosing an AI receptionist provider: 10 questions
description: Ten questions to ask before you sign with an AI receptionist provider, what a good answer sounds like, and the red flags that should end the call.
date: 2026-12-02
slug: choose-ai-receptionist-provider-questions
service: /voice-agent-engineer/
service_label: AI voice agent build
tags: ai receptionist, buying guide, vendor questions
---
Ask the provider to put a live agent on the phone for you to call, show how they test it, and tell you in writing who owns the number and the call recordings. A provider who can answer those three plainly will probably answer the other seven well too.

Here are the ten questions, what a good answer sounds like, and the answers that should end the conversation.

## 1. Can I call a live agent right now?

A demo video proves nothing. You want a number you can dial, interrupt, and confuse.

I keep seven demos live, including a [missed-call recovery agent](https://voicedesk-h31g.onrender.com/agent/recovery). Call one, talk over it, give a messy address, ask something odd.

**Red flag:** only a recorded demo, or a "demo" that is a person reading a script.

## 2. How do you test it before real callers hear it?

"We tried it a few times" is not testing. Ask how many different callers they simulate, and what they check.

My suite uses 38 simulated callers and 114 calls per run, at about $0.25 a run. Its first run caught 5 missed emergency handoffs in 41 plumbing calls on a cheaper model. There is more in [how I test phone agents](/blog/how-we-test-ai-phone-agents/).

Re-testing matters because edits have side effects. Retell's own [prompt guide](https://docs.retellai.com/build/prompt-engineering-guide) notes that changing task instructions "often requires more testing".

**Good answer:** a list of what is checked (handoffs, wrong answers, odd callers) and a re-run after every change.

## 3. What does the agent do when it doesn't know?

A good agent says it doesn't know, takes a name and number, and logs the call. A bad one guesses. Ask them to put an unanswerable question to the agent while you listen.

A good reply sounds like this (my illustration, not a client call): "I'm not sure we service that model. I can have the office call you back this afternoon. What's the best number?" A bad reply names a price nobody gave it. My post on [what happens when the agent doesn't know](/blog/ai-receptionist-doesnt-know-the-answer/) shows what to listen for.

## 4. How does a call reach a real person?

Name your worst call: a burst pipe, an angry customer, a caller who says "representative" twice. Ask what happens, step by step, and who gets the call.

Try a concrete test: say "water is coming through my ceiling" and see whether the agent offers a person or just a message slot.

If the answer is "it takes a message", that may be fine for some calls. It is not fine for an emergency.

## 5. What is the full monthly cost, including silence?

Platform prices are public, so you can check a quote against them. [Retell lists](https://www.retellai.com/pricing), as of December 2026, $0.07 to $0.31 a minute for its agents, with the model, voice and phone line priced separately, and says billing covers the whole call including silence and hold time. [Vapi lists](https://vapi.ai/pricing) a $0.05 a minute hosting fee, with speech, model and phone costs passed through at cost.

So ask for one monthly figure that covers minutes, number, monitoring and changes. And ask what happens past the included minutes. As one worked example, my Missed-Call Recovery is $0 setup and $397 a month with 500 minutes, then 15 cents a minute ([pricing](/pricing/)).

**Red flag:** a per-minute rate with no estimate for your call volume.

## 6. Who fixes it at 9pm, and who changes it when I add a service?

An agent nobody maintains drifts. Prices change, hours change, a new service launches. Ask who edits the prompt, how fast, and whether that is in the monthly fee or billed by the hour.

Test it: ask for one change, such as new Saturday hours, and see how long it takes to hear the new hours on a call.

## 7. Whose number, whose data, and can I leave?

Ask three things, and get the answers in writing: whether the phone number is yours to take, who owns the call recordings and transcripts, and what notice you must give to cancel.

**Red flag:** no clear answer to any of the three.

## 8. Does it write into the tools I already use?

An agent that books a slot but does not touch your calendar or CRM creates a second job: someone retyping. Ask exactly what it writes, and where.

In my Blue Ridge demo the agent must call a `log_outcome` function before it hangs up, and a pipeline moves each lead from Missed to Texted to Called to Booked. That is the sort of detail to ask for: what gets recorded, and when.

**Red flag:** "it integrates with everything" without naming the system.

## 9. How will we know it is working?

Ask for the count of calls answered, booked, and handed off, with the time each came in. Then check a sample yourself.

Some providers back this with a guarantee. Whatever the offer, ask how the count is measured, and by whom. Mine is at least 10 missed calls caught in the first 30 days, or you do not pay. My post on [measuring an AI receptionist](/blog/measure-ai-receptionist-working/) lists what to track.

## 10. Is it the right tool for my business at all?

Ask the provider whether you need one at all. An honest one will say so when you do not.

An AI phone agent is probably not worth it if you miss only a couple of calls a week, if most calls are upset customers or complex quotes, or if nobody will read the callback list. A clear voicemail greeting and a fast callback may be enough. In those cases a human [answering service](/blog/ai-receptionist-vs-answering-service/) can suit you better.

**Red flag:** a provider who never says no.

## How should you compare two providers?

Make the same five test calls to each: a plain booking, an interruption, a question the agent cannot know, a messy address, and "is this a robot?". Write down what each did. Then compare the monthly figure from question 5 and the exit terms from question 7.

Listen for gaps too. My agent answers in about 1 second, so a long silence on someone else's line is easy to hear.

## Checklist before you sign

- I called a live agent and tried to break it.
- I know how they test, and how often they re-test.
- I heard what happens on an unanswerable question.
- Emergency and angry calls have a named human path.
- I know who changes the agent, and how fast.
- I have one monthly figure and the overage rate.
- The number, recordings and exit terms are in writing.
- I know which system it writes into.
- I know how the results are counted.
- I checked that I need one at all.

If you want to try these questions on me, see my [AI voice agent work](/voice-agent-engineer/).
