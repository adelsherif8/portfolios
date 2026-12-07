---
title: How to write a missed-call text-back message that gets a reply
seo_title: Missed-call text-back message that gets a reply
description: A good missed-call text names the business, says what happens next and asks one easy question. Examples, mistakes to avoid and when a text is not enough.
date: 2026-12-07
slug: missed-call-text-back-message-that-gets-a-reply
service: /plumbing/
service_label: AI phone agents for plumbing and HVAC
tags: missed call text back, sms templates, lead recovery
target: missed-call text-back message
---
A good missed-call text-back message gets a reply when it says who you are, promises a specific next step, and asks one question the caller can answer in a few words. Send it within seconds, keep it short, and never make the caller type more than a few words to get help.

Below are messages to copy, the mistakes that kill replies, and the point where a text alone stops being enough. I have no reply-rate data of my own for these exact wordings, so treat them as well-reasoned templates, not proven winners.

## What should a missed-call text say?

Quo, a business phone vendor, lists [six things a missed-call text should do](https://www.quo.com/blog/how-to-respond-to-a-missed-call-by-text/): reply promptly, apologise briefly, explain why you missed the call, address why they called, say you will call back, and give a time for that callback. That is a sound checklist. For a plumber or HVAC shop, my opinion is that three jobs matter most:

1. **Say who this is.** The caller may have rung three companies. "Blue Ridge Plumbing" in the first words tells them which call this answers.
2. **Promise a next step with a clock on it.** "We will call you back in about a minute" beats "we will get back to you soon."
3. **Ask one question.** "What is going on, and is it urgent?" gives them a reason to reply.



## What does a good missed-call text-back message look like?

In our Blue Ridge Plumbing demo (a made-up business, not a client; the service is described on the [plumbing page](/plumbing/)), the missed-call text goes out in about 8 seconds and the AI callback follows in about 52. Those are demo figures, not client results. The two messages below are my own illustrative wording, not a copy of the demo's text.

For a business that has no AI callback yet:

> Hi, this is Blue Ridge Plumbing. Sorry we missed your call. What is going on, and is it urgent? Reply here and a person will call you by 9am.

And one for a business that does have a callback:

> Hi, this is Blue Ridge Plumbing. Sorry we missed you. We are calling you back in about a minute. If you would rather text, reply here.

If I had to send only one, I would send the first. It promises a person and a time, and I would only add the callback version once a callback exists. The second offers a choice, which suits people who cannot talk at work.

## What should the after-hours version say?

Do not pretend someone is at the desk. If a caller is told "we will call you right back" at 11pm and hears nothing until morning, the text did harm.

> Hi, this is Blue Ridge Plumbing. We are closed until 7am. If water is running and you cannot stop it, reply URGENT and we will call you. Otherwise tell us what you need and we will call at 7.

The word URGENT gives you a way to sort a burst pipe from a dripping tap. It only helps if something happens when someone replies URGENT. If nobody sees that reply until 7am, remove the offer. We wrote about how to hand emergencies to a person in [how an AI phone agent handles emergency calls safely](/blog/ai-phone-agent-emergency-calls/).

## What mistakes stop people replying?

- **A link instead of a question.** "Book here: link" asks the caller to leave the thread and fill in a form. Offer the link as a second option, not the first.
- **Two questions.** "What is the problem, what is your address and when are you free?" gets no answer. Ask one thing, then the next in the reply.
- **A long message.** Salesmsg, a texting vendor, reports on its own [platform data](https://salesmessage.com/sms-marketing-statistics-2026) that 50 to 99 character messages got a 68% response rate against 31% for messages over 500 characters. The page does not say how it counted a response or over what period, so read it as a hint, not a rule. The direction fits what you would expect from a person reading on a phone.
- **No name.** A text from an unknown number with no business name is easy to ignore.
- **Sounding like a robot.** "Your call is important to us" is the voicemail greeting in text form. Write the way you would write to a neighbour.
- **Promising what you cannot do.** If you write "a technician will call in 5 minutes" and the owner is under a sink, you have made the miss worse.

## Do I need opt-out wording?

Check this with whoever sends your texts, because rules differ by carrier and by country. In the US, the industry's CTIA messaging guidance uses STOP as the standard opt-out word and expects senders to honour natural phrases such as "end", "cancel" or "please opt me out", as [Kixie summarises it](https://www.kixie.com/sales-blog/ctia-guidelines/). The same page says the CTIA document is guidance, not law, and that the legal rules sit in a separate layer. This is not legal advice.

If someone replies STOP, the system should stop. Test it before launch by texting STOP from your own phone and checking that no second message arrives.

## When is a text alone not enough?

A text-back works best when the caller is happy to type. It works badly in three cases.

- **Emergencies.** Someone with water on the floor wants a voice, not a thread.
- **Callers on a landline.** Callers on a landline may never see your text, so those callers need a callback.
- **Drivers and people who prefer to talk.** Some will not text back.

In the Blue Ridge demo, the agent rings back and asks what is wrong and how urgent it is. It confirms the street name and offers two time windows. Before it hangs up it must call a `log_outcome` function, and the job moves from Missed to Texted to Called to Booked. All of that is demo behaviour, not a client result.

If you only miss a handful of calls a week and the owner replies to texts fast, the text alone may be all you need. An AI agent would be more than the job calls for. If you do want the callback, the [pricing page](/pricing/) shows what it costs.

## How do I know if my text works?

Count three things for two weeks: texts sent, replies, and jobs booked from those replies. Salesmsg reports an [11% average reply rate within 24 hours](https://salesmessage.com/sms-marketing-statistics-2026) across its own accounts, though it is a vendor figure with no stated method, so it is a loose reference, not a target. Your own number matters more. Change one thing at a time, such as the question, and compare.

If a callback sits behind your text, test it before real callers hear it. Our test suite runs 38 simulated callers, 114 calls per run, and we wrote it up in [how we test AI phone agents](/blog/how-we-test-ai-phone-agents/). For where unanswered calls go, see [voicemail is where leads go to die](/blog/voicemail-where-leads-die/).

## Checklist

1. Name the business in the first sentence.
2. Promise one next step with a time.
3. Ask one question the caller can answer in a few words.
4. Write a separate after-hours version that tells the truth.
5. Test STOP from your own phone.
6. Miss a call on purpose and time how long the text takes.
7. After two weeks, count replies and booked jobs.

The next step is to read your own last week of missed calls and see how many got any text at all. If you also want to see a callback, the [recovery demo](https://voicedesk-h31g.onrender.com/agent/recovery) shows the sample flow.
