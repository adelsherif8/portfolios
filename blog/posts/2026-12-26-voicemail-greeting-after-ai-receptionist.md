---
title: Should a small business keep a voicemail greeting once it has an AI receptionist?
seo_title: Keep a voicemail greeting after adding an AI receptionist?
description: Keep one, but make it a short backup. Your carrier's voicemail can answer before the AI does, so ring timing matters more than the greeting wording.
date: 2026-12-26
slug: voicemail-greeting-after-ai-receptionist
service: /voice-agent-engineer/
service_label: AI voice agent build
tags: voicemail, ai receptionist, call forwarding
---
Keep a voicemail greeting, but shrink it to a short backup that almost nobody should hear. If the AI receptionist answers first, callers never reach voicemail. The bigger risk is the opposite: your carrier's voicemail answers before the AI does, and the agent never gets the call.

So the order in which things answer matters more than the wording of the greeting.

## Why does the voicemail greeting still matter?

Voicemail is the safety net under the agent. A forwarding setting is wrong, a call fails to reach the agent, or the agent's phone service has an outage. In that moment the caller hears your greeting.

It is also a weak net. [Quo analysed 18 million missed calls](https://www.quo.com/blog/why-callers-dont-leave-voicemail/) and found that only 15% ended in a voicemail.

Quo is a phone vendor, so read that as a large observation, not a neutral study. The [voicemail numbers post](/blog/voicemail-where-leads-die/) covers the rest of that data.

So write the greeting for the rare failure, not the normal call.

## Who answers first: your carrier or the AI?

This is the part most owners miss. There are three possible setups:

1. **The AI answers every call.** You forward all calls from your business number to the agent's number, or move the number to the agent's phone provider. Your own phone never rings, so there is no voicemail race. The cost is that you stop hearing calls live, and every call, including a call from your spouse's cell, goes to the agent unless you set exceptions.
2. **Your phone rings first, then the AI answers.** You forward only the calls you do not answer. Your carrier's voicemail and the forwarding rule now compete, and whichever answers after fewer rings wins, and the other never hears the call.
3. **Voicemail only.** What you have today.

For setup 2, [Verizon's forwarding page](https://www.verizon.com/support/call-forwarding-faqs/) gives the code `*71` plus a 10-digit number to forward only the calls you do not answer. That page does not say how many rings pass first, so ask your carrier.

[ElevenLabs' call-handling documentation](https://elevenlabs.io/docs/reception-ai/receptionist/call-handling) says the carrier, not the AI vendor, controls how many rings pass before forwarding. It also warns that the "stop forwarding" code `##002#` on many carriers turns off voicemail too. That is one vendor's guidance, so check your own carrier, but it shows the trap: forwarding and voicemail settings are linked.

My recommendation: use setup 1 if you cannot answer most calls anyway, such as a one-person trade on a job site. Use setup 2 only if you often do answer live and want the agent as backup, and then test it.

## What goes wrong when voicemail answers first?

Here is a made-up example with made-up numbers. A plumber's phone rings in his pocket. His carrier sends unanswered calls to voicemail after four rings, and his forwarding to the agent waits for six.

A homeowner with a leaking water heater calls at 4:50pm. At ring four she hears a greeting, hangs up at the beep and calls the next plumber. The agent never heard the call, and nothing in the call log shows a lost job.

The fix is to make voicemail wait longer than forwarding, or to turn carrier voicemail off for that line. I have not run a ring-count test across carriers, so I cannot give you a number that fits all of them. Ask your carrier what your current setting is and whether you can change it. It is usually a carrier-account change, not a hardware one, but I have not checked every carrier.

My own test suite (38 simulated callers, 114 calls per run) tests the agent, not your carrier, so the phone path needs real calls on your real line. That is what the checklist below is for. My post on [using your existing business number](/blog/ai-receptionist-existing-business-number/) covers the forwarding types in more detail.

## What should the backup greeting say?

Short, and it must tell the caller what to do next. Aim for under 15 seconds when read aloud. For example:

> "You've reached Smith Plumbing. We can't take your call right now. Please text your address and the problem to this number, and we will reply. If water is coming through a ceiling, call 555-0100."

The name and phone number are made up. Three rules:

- **Say what to do next.** Few callers leave a message, so give them a path that works from the same phone, such as a text.
- **Keep the urgent line.** If you have an emergency number, say it early.
- **Do not promise a callback time you cannot meet.** "We reply within the hour" is only good if you do.

If you also run an automatic text-back, make the greeting and the text agree. In my Blue Ridge demo the text-back goes out in 8 seconds, so the caller's phone already has a reply. My post on [writing the text-back message](/blog/missed-call-text-back-message-that-gets-a-reply/) covers what it should say.

## Should the AI take the message instead of voicemail?

Mostly yes. An agent that answers and takes the details can ask the follow-up question a recording cannot, and in the Blue Ridge demo it answers in about 1 second. In the Blue Ridge demo, a Retell agent on GPT-4.1, the agent must record how every call ended before it hangs up. A voicemail box records nothing of the kind.

But keep your own voicemail as the last stop. If the agent's service is down, a plain recording still beats a dead line.

## When is the greeting all you need?

An AI agent is probably not worth it if:

- you miss fewer than a couple of calls a week;
- most callers are repeat clients who have your cell number;
- you already return every missed call within minutes;
- nobody will read the call list the agent produces.

In that case, a good greeting and a manual text reply may cost nothing and do the job. The [pricing page](/pricing/) lists what the agent costs, so you can compare it with the jobs you miss.

## Checklist: set the order of answering

- Pick a setup: AI first, phone then AI, or voicemail only.
- Ask your carrier how many rings pass before voicemail and before forwarding.
- Make voicemail wait longer than the forwarding delay, or switch it off for the forwarded line.
- Rewrite the greeting to under 15 seconds: who you are, what to do next, the urgent number.
- Call from a phone that is not yours and let it ring out. Note who answers and how many seconds pass.
- Call again at night and on a weekend, in case the settings differ.
- Re-test after any change to your phone plan.

If you want the agent built and tested on your own number, see the [AI voice agent build](/voice-agent-engineer/) page.
