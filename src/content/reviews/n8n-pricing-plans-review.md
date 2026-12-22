---
title: "n8n Pricing Plans 2026: Cloud vs Self-Hosted Costs"
description: "n8n pricing plans for 2026: Starter, Pro and self-hosted costs, plus what I saw in my own trial about what counts as an execution."
pubDate: 2026-10-13
updatedDate: 2026-12-23
image:
  src: "../../assets/reviews/n8n-pricing-plans-review.webp"
  alt: "n8n pricing plans 2026 showing Starter, Pro, Business and Enterprise prices"
rating: 4.4
toolName: "n8n"
toolUrl: "https://n8n.io"
tags: ["pricing", "automation", "workflow"]
faq:
  - question: "How much does n8n cost?"
    answer: "On n8n Cloud, Starter was US$20 a month on yearly billing and US$24 on monthly billing in my dashboard. Pro with 10,000 executions was US$50 yearly or US$60 monthly. n8n's public pricing page lists the same yearly numbers in euros, €20 and €50. Business is €667 on yearly billing and self-hosted only. Enterprise is custom. The self-hosted Community Edition costs nothing."
  - question: "Is n8n completely free?"
    answer: "The software is, if you host it yourself. You still pay for the server and spend time on updates and backups. SSO, Git and multiple environments need the paid Business plan. And the license is fair-code, not open source."
  - question: "Does n8n have a free trial?"
    answer: "Yes. n8n Cloud has a 14-day trial, and n8n says it needs no credit card. My trial showed 1,000 executions and a days-left counter at the top of the screen. n8n's pricing page also lists 5 concurrent runs and a 3-minute run limit for the trial."
  - question: "Does n8n limit active workflows?"
    answer: "No. Every plan includes unlimited workflows and unlimited active ones. What caps you is executions, concurrent runs, run time and shared projects. Articles claiming 5 or 15 active workflows are out of date."
  - question: "Do test runs count toward the n8n execution limit?"
    answer: "Not in my trial. I ran a workflow by hand twice and the counter stayed at 0/1000. Then I published it with a webhook trigger and opened the URL three times. The counter went to 3/1000, even though each run passed through four nodes. n8n's docs say production executions count toward the quota on paid plans. This was one small test on a trial account, so check your own counter."
  - question: "What happens when you hit the n8n execution limit?"
    answer: "I didn't reach a limit, so I can't say from experience. n8n's pricing page says Business and Enterprise workflows keep running, and overage charges may apply. For Starter and Pro it lists overage as 'Capped' without explaining what that means. Ask n8n support before you rely on a workflow that sits near the ceiling."
  - question: "Is n8n Cloud worth it?"
    answer: "Yes, if you don't want to run a server and your volume fits the plan. A workflow that fires every five minutes uses about 8,640 executions a month and fills Starter in under nine days, so count first. Heavy users with technical skills often do better self-hosting."
  - question: "How much does it cost to self-host n8n?"
    answer: "The software is free. A small cloud server runs roughly $3 to $7 a month, and managed hosts like Elestio cost closer to $17, by third-party estimates. The bigger cost is your time for updates, backups, SSL and uptime."
  - question: "Is n8n cheaper than Zapier?"
    answer: "Often, for complex workflows. n8n bills per workflow run and Zapier bills per task, so every extra step costs more on Zapier. In my December screenshots, Zapier Pro was $19.99 a month on yearly billing for 750 tasks, and n8n Starter was $20 for 2,500 executions. But a task is one step and an execution is a whole run, so the units are not the same. Simple app-to-app jobs can be fine on Zapier."
  - question: "Is n8n hard to learn?"
    answer: "Harder than Zapier, mostly if you've never touched an API. Reviewers call the curve steep at first, then say it's worth it. Templates help."
draft: false
---

n8n is a workflow automation platform. It connects your apps, runs the logic in between, and lets you add code when the visual editor isn't enough. For this look at n8n pricing plans, the numbers first. Starter is €20 a month on yearly billing. Pro is €50. Business is €667 and self-hosted only. Enterprise is custom. Host the Community Edition yourself and the software is free. You're billed by execution, not by step. Good value, if you can live with the learning curve.

*Last updated: December 23, 2026.*

Here's what trips people up. Plenty of articles say n8n caps your active workflows. It doesn't. The real limits sit somewhere else.

In December I opened an n8n Cloud trial and tested how executions are counted. I added what I saw from my own account to this page. The rest still comes from n8n's pages and named reviews.

Prices below come from two places. My dashboard shows US dollars. n8n's public pricing page shows euros. They change, so check before you pay.

![n8n pricing plans 2026: Starter, Pro, Business and Enterprise](../../assets/reviews/n8n-pricing-plans-review.webp)

## What I Tested and What I Didn't

I used the n8n Cloud trial on my own account in December 2026. I went through the plan page in the dashboard, with the monthly and yearly toggle and the 10k and 50k Pro options. Then I built a small workflow and watched how the execution counter moved.

I did not pay for a plan. I did not self-host n8n, try the Business plan or use the built-in Assistant. I also didn't reach the trial's 1,000-execution limit. Those parts come from n8n's own pages and named reviews, and I say so where it matters.

I explain how I write these posts on my [about page](/about/).

## What Is n8n?

n8n is a visual workflow builder. You drop in nodes, one for each step, and connect them. A trigger starts things off, like a webhook or a schedule. After that, the nodes pull data, change it and pass it along.

That's why some people call it backend automation. A workflow can take in a request, process the data and send back a response, a bit like a small server would.

When the visual editor runs out of road, you add a code step in JavaScript or Python.

The license is fair-code, which isn't quite the same as open source. The code sits on [GitHub](https://github.com/n8n-io/n8n), with more than 200,000 stars, and you can host it yourself. On n8n's hosted plans, your data lives in Frankfurt, Germany.

## n8n Pricing Plans at a Glance

Four paid plans, plus a free self-hosted edition. The yearly prices match on both sources: 20 for Starter and 50 for Pro. My dashboard showed them in dollars. n8n's public page shows euros. I don't know how n8n converts at checkout, so look at the currency before you pay.

| Plan | Yearly billing (per month) | Monthly billing | Executions per month | Hosting |
|---|---|---|---|---|
| Community | Free | Free | Your hardware | Self-hosted |
| Starter | US$20 (€20 on the pricing page) | US$24 | 2,500 | n8n Cloud |
| Pro, 10k option | US$50 (€50 on the pricing page) | US$60 | 10,000 | n8n Cloud |
| Pro, 50k option | US$120 | US$144 | 50,000 | n8n Cloud |
| Business | €667 | Not shown on the page | 40,000 | Self-hosted only |
| Enterprise | Custom | Custom | Custom (my dashboard said unlimited) | Either |

The 50k option showed up in my dashboard. It wasn't on the public pricing page when I read it.

Every plan has unlimited users, unlimited workflows and every integration. What changes is how many executions you get, how many can run at once, and the team features.

### n8n Starter Plan

US$20 a month if you pay yearly, US$24 if you pay monthly. My dashboard listed 2,500 executions, five running at once, one shared project, 1,600 Assistant credits a month and one day of workflow history. Support is the [community forum](https://community.n8n.io/). A decent place for first workflows. Just don't expect to run much on it.

### n8n Pro Plan

The Pro plan has a slider for executions, and the price moves with it.

At 10,000 executions it was US$50 on yearly billing and US$60 on monthly. It adds up to three shared projects, 20 concurrent executions, 4,000 Assistant credits, five days of workflow history, seven days of insights, admin roles, global variables and execution search.

![n8n dashboard plan page, monthly billing, Pro at 10k executions: Starter US$24, Pro US$60](../../assets/reviews/n8n-dashboard-plans-monthly-10k.webp)

*My trial dashboard, monthly billing, Pro at 10k executions. Seen on December 21, 2026.*

At 50,000 executions the price was US$144 monthly and US$120 yearly. Concurrency goes up to 50 and Assistant credits to 9,600. A "Custom" option below that was marked monthly billing only.

![n8n dashboard plan page, yearly billing, Pro at 50k executions: Starter US$20, Pro US$120](../../assets/reviews/n8n-dashboard-plans-annual-50k.webp)

*Yearly billing with the 50k option picked, from the same dashboard.*

This is the plan most small teams will end up on for production work. I haven't run anything heavy on it, so I can't tell you how it holds up under load.

### n8n Business Plan

€667 a month on yearly billing, and here's the surprise: it's self-hosted only. n8n's page says a cloud version is waitlist-only. It lists 40,000 executions and six shared projects. When I first wrote this review in October, n8n's page also listed SSO, Git version control and multiple environments for it, and aimed it at companies under 100 people. I haven't tried it.

### n8n Enterprise and Start-up Plans

Enterprise has no public price. My dashboard listed unlimited executions, 200-plus concurrent runs, unlimited shared projects, 365 days of insights, log streaming and dedicated support with an SLA. Under 20 employees? n8n says its [Start-up plan](https://n8n.io/pricing/startup-plan/) gives 50% off Business.

## n8n Cloud Cost: What You Actually Pay

Cloud means Starter or Pro. Business isn't hosted by n8n yet, so it doesn't count here.

Billing is your first choice. These are the dashboard numbers, with the yearly totals worked out by me:

| Plan | Pay monthly | Pay yearly (per month) | Yearly total (my arithmetic) |
|---|---|---|---|
| Starter, 2,500 executions | US$24 | US$20 | US$240, against US$288 |
| Pro, 10,000 executions | US$60 | US$50 | US$600, against US$720 |
| Pro, 50,000 executions | US$144 | US$120 | US$1,440, against US$1,728 |

Yearly billing saves about 17%, which is the same number the dashboard showed next to the yearly prices.

![n8n dashboard plan page, yearly billing, Pro at 10k executions: Starter US$20, Pro US$50, Save 17%](../../assets/reviews/n8n-dashboard-plans-annual-10k.webp)

*Yearly billing, Pro at 10k executions. Seen on December 21, 2026.*

Watch the currency. My dashboard showed dollars and n8n's public page showed euros. Some other sites just swap the € for a $, and I can't promise those match what you'll be charged.

Not sure yet? The Cloud trial needs no credit card, according to [n8n's pricing page](https://n8n.io/pricing/). It caps you at 1,000 executions and five at once, and each run times out after three minutes. The banner at the top of my screen showed the days left and an executions counter, and it counted down from four days on December 21 to two days on December 23.

What happens at the limit? I didn't reach it, so I'll leave that to the FAQ below.

## n8n Self-Hosted Price: Is It Really Free?

The software is free. The server isn't.

The Community Edition sits on GitHub, and you [run it yourself](https://docs.n8n.io/hosting/installation/). There's no execution cap beyond what your hardware can handle. A small cloud server runs roughly $3 to $7 a month, and managed hosts like Elestio cost closer to $17. Those are third-party estimates, so check current prices. I haven't self-hosted n8n myself.

Then there's the time. You handle updates, backups, SSL and uptime. One G2 reviewer called deploying and maintaining n8n in production still quite complicated, and they weren't wrong.

The Community Edition also lacks the business features. SSO, Git version control and multiple environments sit behind the paid plans.

Business is the self-hosted paid tier. It costs €667 a month on yearly billing for 40,000 executions. I couldn't find a monthly price on n8n's page. The page says workflows keep running if you go over, but "overage charges may apply if you do not upgrade." The October version of the page listed €4,000 per extra 300,000 executions. I couldn't confirm that figure again in December.

One more thing. The license is [fair-code](https://docs.n8n.io/choose-n8n/faircode-license), not open source. If you plan to resell n8n itself, read it first.

## n8n Active Workflow Limits

Here's the myth to retire. n8n doesn't limit how many workflows you can have, or how many are active.

Every plan includes unlimited workflows, unlimited users and every integration. The [official pricing page](https://n8n.io/pricing/) says so. Some competing articles claim 5 on Starter, 15 or 50 on Pro. They're wrong, or very out of date.

So what does cap you? Executions come first: 2,500 on Starter, 10,000 or 50,000 on Pro, 40,000 on Business. Then there's concurrency, meaning how many workflows run at the same moment. In my dashboard Starter allowed 5, Pro 20 at the 10k option and 50 at the 50k option, and Enterprise 200-plus.

Run time matters too. n8n's pricing page lists 5 minutes per execution on Starter and 40 on Pro. Shared projects are capped as well, at 1, 3 and 6, then unlimited on Enterprise.

Saved history has limits. The page lists 2,500 saved executions on Starter and 25,000 on Pro. It says reaching a limit "does not stop your workflows from running. It only changes how much history is retained." My dashboard also lists workflow history, meaning earlier saved versions of a workflow: one day on Starter and five days on Pro.

## How n8n Executions Work (and What One Costs)

An execution is one full run of a workflow. Ten steps, a hundred steps, one run. That's the main difference from tools that charge per step or per task.

I wanted to see that on a real counter, so I ran a small test in my trial.

**Test one: running by hand.** I built a workflow with a manual trigger and three Edit Fields nodes. I clicked Execute twice. Both runs succeeded and showed up in the Executions tab. The counter at the top stayed at 0/1000.

![n8n Executions tab showing two successful manual runs while the counter reads 0/1000](../../assets/reviews/n8n-test-manual-runs-counter.webp)

*Two manual runs on December 22, 2026. The counter still says 0/1000.*

**Test two: a real trigger.** I added a Webhook node, clicked Publish, and opened the production URL in a browser tab three times. Each run went through four nodes: the webhook and the three Edit Fields nodes. The counter ended at 3/1000. That's one execution per run, not one per node.

![n8n Executions tab showing three published webhook runs and two manual runs, counter at 3/1000](../../assets/reviews/n8n-test-webhook-runs-counter.webp)

*Three webhook runs on December 23, 2026, plus the two manual runs from the day before. The counter reads 3/1000.*

The counter ran a little behind. At 1:38 AM it still said 1/1000, even though all three runs had finished by 1:37:44. A minute later it said 3. So give it a moment before you decide it's wrong.

This fits what n8n's docs say. Manual runs are for testing, and "on paid plans, production executions count towards your execution quota" ([n8n docs](https://docs.n8n.io/build/understand-workflows/understand-executions/types-of-executions)). A forum reply from a community user says the same about manual runs. It was one small test on a trial account. I haven't seen a paid plan's counter, so check yours.

So the math is about triggers, not complexity. A workflow that runs daily uses about 30 executions a month. One that fires every five minutes uses roughly 8,640. That's 288 a day, so it empties a Starter plan in under nine days. On Pro at 10k, it fits, with about 1,360 to spare. It does leave almost no room for anything else.

Webhooks work the other way. Every event that hits the webhook is one execution, as my test showed. Count your daily events and you've got your number.

Now the cost per run. Divide each plan's price by its executions. This is my arithmetic, using the dashboard dollars:

| Plan | Yearly billing | Monthly billing |
|---|---|---|
| Starter, 2,500 | about US$0.008 | about US$0.010 |
| Pro, 10,000 | about US$0.005 | about US$0.006 |
| Pro, 50,000 | about US$0.0024 | about US$0.003 |

Business is the odd one at around €0.017 a run on yearly billing (€667 over 40,000), more than three times Pro at 10k. You're not paying for volume there. You're paying for the self-hosted business features.

The cheapest per run is the 50k Pro option, at about half the cost of 10k. If you're close to Starter's ceiling, moving up usually costs less per execution than staying put.

To see your real usage, open the [Insights dashboard](https://docs.n8n.io/insights/).

## Hidden Costs to Watch For

The plan price isn't the whole bill.

Limits come first. I didn't hit one, so I can't tell you what Starter or Pro does at the cap. n8n's page lists overage as "Capped" on both and doesn't explain it. On Business and Enterprise it says workflows keep running and overage charges may apply. Ask n8n support if a workflow near the ceiling matters to you.

Next, the jump from Pro to Business. It's €50 to €667 a month, and Business is self-hosted only, so you also take on the server.

Self-hosting costs time. Updates, backups, security, uptime. None of it shows on an invoice, but someone's doing it.

Support is another gap. My dashboard lists forum support on Starter and dedicated support with an SLA only on Enterprise.

Assistant credits are a limit too. Starter had 1,600 a month, Pro 4,000 at 10k and 9,600 at 50k. They pay for n8n's built-in AI Assistant. I didn't use it, so I can't say how fast they run out.

Connected tools cost money too. If a workflow calls an AI voice service, that bill is separate, and my [ElevenLabs pricing and review](/reviews/elevenlabs-pricing-review/) shows what one costs.

Finally, the currency. If you pay in a different currency than the one shown, exchange rates move the bill.

## n8n Review: Ease of Use and Coding

Simple flows are easy. In my own test I dragged in nodes, connected them and ran them without writing any code. There are [thousands of templates](https://n8n.io/workflows/) to start from, and on the cloud plans a built-in Assistant helps you build.

Do you need to code? Not for the basics. Code steps in JavaScript or Python are there when you want them, and they're included on every plan. If you write code in an editor, my [Cursor AI pricing review](/reviews/cursor-ai-pricing-review/) covers one developers use.

But it helps to understand APIs and JSON. That's where people get stuck. A [Capterra reviewer](https://www.capterra.com/p/198028/n8n-io/reviews/) called the learning curve very steep for beginners with no API background. G2 users say the same about non-developers handling complex workflows. Another reviewer put it more kindly: some initial learning, but far easier than learning to code from scratch.

If you're used to Zapier, expect friction. Several reviews say it's less plug-and-play. It's more powerful once you've put in the time.

So is it hard? Depends where you start. A developer will feel at home. A marketer may need a few weekends.

## What Users Like and Don't Like

Gartner Peer Insights shows 4.7 out of 5 from 18 reviews, and [G2](https://www.g2.com/products/n8n/reviews) sits around the same. That's a peer-review score, not a Magic Quadrant placement. One competitor's review also mentions a much lower Trustpilot score of 3.2, so opinions aren't uniform.

### What People Tend to Praise

Flexibility comes up first, every time. Reviewers like being able to start simple and go deeper only when a project demands it.

Price and control are next. Self-hosting and the execution-based billing make it cheaper than per-step tools for complex workflows. A reviewer also credited it with building AI workflows when other tools hit limits.

### What People Tend to Dislike

The learning curve is the loudest complaint, especially for people without a technical background.

Running it yourself comes second. One G2 reviewer said deploying and maintaining it in production is still quite complicated, between Docker, SSL and scaling.

Costs can surprise you too. A reviewer warned that a single misconfigured workflow burned a month's credits in two days. That's why I'd check the counter often in the first week.

## n8n vs Zapier and Other Alternatives

People put these side by side constantly. They suit different people.

### n8n vs Zapier

n8n bills per run of a whole workflow. Tools like [Zapier](https://zapier.com/) bill by task, so every step counts. A complex workflow can get expensive there and stay cheap here.

Then there's the learning curve. Zapier is the easy one. n8n takes more effort, and reviewers say it's less plug-and-play for marketing teams. In exchange you get code steps, self-hosting and far more control.

Simple app-to-app jobs? Zapier is fine. Complex logic, high volume or AI workflows? n8n usually wins. I put the two side by side, with screenshots from both trials, in my [Zapier vs n8n comparison](/compare/zapier-vs-n8n/).

### Other Alternatives Worth a Look

Capterra reviewers who picked n8n also compared [Make](https://www.make.com/), Microsoft Power Automate and Relevance AI. Make suits visual builders who don't want to host anything. Power Automate fits companies already on Microsoft.

For AI agents that decide things as they go, my [Relevance AI pricing and review](/reviews/relevance-ai-pricing-review/) covers that side. For a wider list, see my [best no-code AI workflow automation tools](/best-tools/best-no-code-ai-workflow-automation-tools/).

## Is n8n Cloud Worth It?

For most people starting out, yes. Then it depends on volume.

Cloud makes sense if you don't want to run a server. You pay US$20 to US$50 a month on yearly billing for Starter or Pro at 10k, n8n handles updates and backups, and the trial costs nothing. It's the easy route for solo builders and small teams.

Watch your execution count, though. A workflow that fires every five minutes fills Starter in under nine days. Pro is the first plan that feels like production.

Self-hosting wins when you run a lot and know your way around servers. The software is free and the cap is your hardware. Third-party breakdowns suggest the savings can reach hundreds of euros a year at volume. You do take on the maintenance.

Need SSO, Git and environments on your own server? That's Business, self-hosted.

My rule would be to start on the cloud trial, count your executions for a month, then decide whether to stay or move.

## The Bottom Line

The short version of these n8n pricing plans: the software is cheap, and the limits are about runs, not workflows. My [homepage](/) has more AI tool coverage if you're building a wider stack.

I saw one thing first-hand that matters for your bill. In my trial, manual test runs didn't touch the counter, and a three-run webhook test used exactly three executions. Plan around triggers, not steps.

Start on the free trial or Starter, and count your executions for a month. If you're close to the ceiling, Pro is the cheaper way to keep going, and the 50k option is cheapest per run. If you're technical and run a lot, self-hosting can save real money, as long as you're happy doing the maintenance.

Prices change. Check [n8n's pricing page](https://n8n.io/pricing/) and your own dashboard before you pay.

*This review combines my own use of the n8n Cloud free trial in December 2026 with n8n's public pricing information and named user reviews. I did not test paid plans, self-hosting, the Business plan or the Assistant, and my execution test was small. Pricing, plan limits and features are subject to change. Always confirm current details on n8n's official pricing page before subscribing.*

## Affiliate Disclosure

This article may contain affiliate links. If you sign up for n8n or another product through a link on this page, I may earn a commission at no extra cost to you. That helps pay for the time I spend researching and testing. I tested n8n's free trial myself, and where I did not test something, the post says so. Affiliate relationships don't decide which products I cover or how I rate them.