---
title: n8n vs Zapier vs Make for small-business automation in 2026: what you pay for
seo_title: n8n vs Zapier vs Make: what a small business pays
description: Zapier counts tasks, Make counts credits, n8n counts runs. See what one 300-lead workflow costs on each, and when none of them is the right tool.
date: 2026-12-09
slug: n8n-vs-zapier-vs-make-small-business
service: /automation/
service_label: GoHighLevel and n8n automation
tags: n8n, zapier, make
---
The three tools bill for different things, so the cheapest one depends on how many steps your workflow has. Zapier charges per completed action step, Make charges per module run, and n8n charges per run of the whole workflow, however many steps it has.

I build in n8n and GoHighLevel, so I lean that way. Below are the official billing rules, one worked example you can redo with your own numbers, and the cases where n8n is the wrong pick.

## How does each tool count what you use?

**Zapier** counts tasks. Its [pricing page](https://zapier.com/pricing) says a task is counted "whenever Zapier successfully completes a unit of work for you". Trigger steps do not count. Neither do failed actions, or the built-in Formatter, Paths and Filter tools. Most actions cost 1 task, and AI steps can cost more.

**Make** counts credits. Its [credits page](https://help.make.com/credits) says the default rate is "1 operation equals 1 credit" for every module run, whatever the data size. Make's [pricing page](https://www.make.com/en/pricing) says Router modules and error handlers use no credits. The reading of data from an app or webhook counts, so the trigger costs a credit too.

**n8n** counts executions. Its [pricing page](https://n8n.io/pricing/) defines one as "a single run of your entire workflow". Step count and data volume do not change the total.

So a ten-step workflow that runs 100 times is roughly 1,000 billable units on Make, about 900 tasks on Zapier if nine steps are actions, and 100 executions on n8n.

## What does one workflow cost on each? A worked example

Take a lead follow-up workflow. This is my illustration, not a client. A form lead comes in, and the workflow does five things: looks up the contact, tags them, sends a text, waits, then creates a task for the office. Say 300 leads a month.

| Tool | What counts | Monthly usage | Entry plan that covers it |
|---|---|---|---|
| Zapier | 5 action steps, trigger free | 1,500 tasks | Pro, 1,500 tasks: $39 a month billed annually, $58.50 billed monthly |
| Make | 6 module runs including the trigger | 1,800 credits | More than the Free plan's 1,000 credits, so a paid plan |
| n8n | 1 run per lead | 300 executions | Starter, 2,500 executions: 20 euros a month billed annually |

Prices are from the three pricing pages above as I read them in December 2026. I did not find Make's paid prices on the pages I could open, so check its plan selector. It is the only gap in the table.

The pattern matters more than the figures. Double the steps, and Zapier and Make roughly double your usage. n8n's count does not move. At 300 leads and five steps all three are cheap. A longer workflow at higher volume widens the gap, so redo the sum with your own numbers.

## What the pricing pages do not show

Plan price is one line. The others are the time to build and the cost of changing it later.

Zapier and Make are quick to start. You click through a visual editor and connect apps in an afternoon. That is a real advantage for one simple workflow, such as "new form row, send a Slack message".

n8n gives you more control: branching, code steps, calling any API. The cost is that someone has to think like a developer, and if you self-host, someone has to keep the server updated and watch it. That someone is not usually the owner of a plumbing company.

## How I decide between them

My rule is to use the tool the business already has before adding another. GoHighLevel has native workflows for a lot of follow-up logic. I reach for n8n when a workflow needs something GoHighLevel's own builder does not do well, such as reading a document, matching records across two systems, or calling a custom API.

In my voice demos, the Blue Ridge recovery agent must call a `log_outcome` function before it hangs up, and a pipeline then moves the lead from Missed to Texted to Called to Booked. That kind of step-by-step logic is where the count-per-run model helps, because the pipeline has several steps behind one call. My post on [building a missed-call AI callback](/blog/retell-gohighlevel-missed-call-ai-callback/) shows the full chain, and you can hear the result on the [live recovery demo](https://voicedesk-h31g.onrender.com/agent/recovery).

## When n8n is the wrong choice

- **You need one or two simple connections.** Zapier's free tier gives 100 tasks a month, and its paid entry tier starts at 750. If your need is "new row in a sheet, send an email", pay for Zapier and move on.
- **You have no one to maintain it.** A cheap tool nobody watches fails silently. Budget for monitoring, whichever tool you pick.
- **Your CRM already does it.** If GoHighLevel can send the text and move the pipeline stage on its own, a second tool only adds a second thing to break.
- **Your volume is tiny.** At 20 leads a month the price difference between the tools is smaller than an hour of your time.

## What would it cost me to have it built?

The build is a separate bill from the tool. On my [automation page](/automation/) a single workflow is $400 and a system of 3 to 5 workflows is $1,200, with an optional $200 a month care plan. The tool fees go to the tool's vendor. The whole price list is on [pricing](/pricing/), and my post on [GoHighLevel automation costs](/blog/gohighlevel-automation-cost-setup/) breaks down each line.

## Checklist before you choose

1. Write the workflow as a list of steps and count them.
2. Estimate runs a month, and multiply by steps for Zapier and Make.
3. Check whether your CRM already does the job natively.
4. Decide who watches it, and who fixes it when an app changes.
5. Test it on five real, messy cases before turning it on.
6. Compare the three pricing pages again on the day you buy, since plans change.
