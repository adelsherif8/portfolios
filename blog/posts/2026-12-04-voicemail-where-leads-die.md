---
title: Voicemail is where leads go to die: the numbers for local businesses
seo_title: Voicemail is where leads die: the numbers
description: Only 15% of callers leave a voicemail, and 69% of missed calls get no callback within 48 hours. What the data says and what to do about it.
date: 2026-12-04
slug: voicemail-where-leads-die
service: /plumbing/
service_label: AI phone agents for plumbing and HVAC
tags: voicemail, missed calls, lead recovery
---
About 85% of callers to a missed call never leave a voicemail (Quo, 18 million calls), so for a local business the lost leads are the ones that left nothing.

Here is what the numbers say, where they are weak, and what a small business can do about it.

## How many callers actually leave a voicemail?

About one in seven. [Quo analysed over 18 million missed calls](https://www.quo.com/blog/why-callers-dont-leave-voicemail/) from July to September 2026. Only 2.8 million ended in a voicemail, a rate of 15%.

The rate barely changes by time of day: 16% during business hours and 14% after hours. For home services it is 16%, and for healthcare providers 20%. Quo is a phone vendor, so treat this as a large observation, not a neutral study.

An older source points the same way. A report from Moneypenny, [published in 2016](https://moneypenny.com/us/resources/news/small-business-call-report/), found that 69% of callers who reached voicemail hung up without leaving a message. That is a much older, smaller sample (300 micro businesses plus call data from 10,000), but it lands in the same range.

## Why do people say they leave messages and then not do it?

The two numbers measure different things: one is what people say, the other is what happened. [CallRail's 2025 survey](https://www.callrail.com/blog/missed-calls-cost-businesses-more-than-ever) of 1,000 US consumers found that 42% say they leave a voicemail and 21% say they immediately call another business. Quo's observed rate was 15%.

The two come from different samples, so I would trust the observed 15% for planning, and read the survey only as what callers say they intend.

## What happens to missed calls after that?

Most get no call back. [Quo's callback analysis](https://www.quo.com/blog/small-business-callback-statistics/) of 16.7 million missed calls found that 69% got no callback within 48 hours. This covers all missed calls, not only voicemails.

Quo defines a callback as an outbound call to the caller's number, so a text reply does not count. If your shop texts back, the real figure may be lower.

The [same article](https://www.quo.com/blog/small-business-callback-statistics/) says nearly all callbacks happen within 24 hours.

CallRail's survey adds the cost of waiting: 82% of consumers [say they will call a competitor](https://www.callrail.com/blog/missed-calls-cost-businesses-more-than-ever) if the business does not answer. That is stated intent too, so it shows direction, not an exact loss.

## What does this look like for one shop?

Here is a made-up example, not a client. A plumbing company misses 40 calls in a month. At Quo's 15% rate, about 6 callers leave a voicemail. The other 34 leave nothing: no name, no job description, only a caller ID if you are lucky.

The 69% figure is an all-calls average, so I will not apply it to the 6. But the shape holds. Checking voicemail twice a day cannot help the 34 who never left a message. My post on [how many calls a plumber misses](/blog/plumbing-missed-calls-cost/) shows how to count your own, and the [after-hours post](/blog/after-hours-calls-home-service/) covers the evening and weekend share.

## What does a lost call sound like?

Here is a made-up scene. It is 4:50pm on a Friday and a homeowner's water heater is leaking. She calls a plumber and hears a two-minute greeting about office hours. She hangs up at the beep and dials the next name on the search results.

The first plumber's phone shows one missed call and no message. Nothing in his records says a job was lost, which is why the loss never shows up on a report.

## What should replace voicemail?

You have four options. From cheapest to most capable:

1. **A better greeting.** Say what to do next: "Text us your address and the problem, and we reply within the hour." Only worth it if you reply.
2. **An automatic text-back.** The caller gets a message within seconds that asks what they need.
3. **A text plus a callback.** In my Blue Ridge demo the text-back goes out in 8 seconds and an AI callback connects in 52 seconds. You can [hear that agent](https://voicedesk-h31g.onrender.com/agent/recovery).
4. **Answering the call.** My agent picks up in about 1 second, so there is no voicemail to abandon.

The [speed-to-lead post](/blog/speed-to-lead-callback-under-a-minute/) covers why the minutes after a missed call matter.

## What can an AI agent do here, and what can't it?

It can answer when you cannot, take the details, and log the call. In the Blue Ridge build, a single-prompt Retell agent on GPT-4.1, the agent must call a `log_outcome` function before it hangs up. The lead then moves through Missed, Texted, Called, Booked. In plain words, it must record how every call ended before it hangs up.

It cannot fix a business with nobody to act on the result, and it cannot judge a messy job the way a person on site can. See my post on [what the agent does when it doesn't know](/blog/ai-receptionist-doesnt-know-the-answer/).

## When is voicemail good enough?

An agent is probably not worth it if:

- you miss fewer than a couple of calls a week;
- your customers are mostly repeat clients who know your cell number;
- you already return every missed call within minutes;
- nobody will read the callback list.

In those cases, a clear greeting and a text reply may cost nothing and do the job.

## Checklist: your voicemail audit this week

- Count last month's missed calls from your phone log.
- Count how many left a voicemail. Expect roughly one in seven.
- Check how many of those you called back, and how fast.
- Change your greeting to tell callers exactly what to do next.
- Set up a text reply to missed calls, even a manual one.
- Re-count in 30 days and compare.

If the gap is big, my [AI phone agents for plumbing and HVAC](/plumbing/) start at $0 setup and $397 a month with 500 minutes, then 15 cents a minute, and you do not pay if fewer than 10 missed calls are caught in 30 days (see [pricing](/pricing/)).
