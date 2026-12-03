---
title: "Is Network Automation Still Relevant in the Age of AI?"
date: 2026-08-03
draft: false
tags: ["Network Automation", "AI", "Artificial Intelligence"]
summary: "Model of Operation in Network Management in the Age of AI"
---
Every week, someone tells me AI is the future of network management. We need to move everything over. Automation is yesterday's problem.

I want to say upfront: I'm not the person to argue with the premise. I use AI constantly, at work and outside it, from real engineering problems to just thinking through an idea out loud. If you asked me to go back to working without any AI tools, my output would drop off a cliff. I've spent real effort getting colleagues who haven't adopted AI yet to start, because I think the gain in productivity and possibility is that significant.

So this isn't a piece about whether AI is coming. It's about a habit I keep running into: collapsing all of that into one sentence — "AI is the future of network management" — without a plan for how you actually get there. It's easy to say. It's much harder to answer the follow-up questions. And when I ask them, I mostly get silence.

Three questions, specifically.

## 1. What's the model of operation?

In a normal networking org today, architecture and engineering hand off designs, and either a dedicated team or a combined deploy-and-operate team implements them. Bigger companies can afford that separation; smaller ones mix responsibilities — and in my experience, that's exactly where decision trails get thin and documentation stops being a priority.

Now put AI at the center of that model. Who does what? Are humans just there to do what AI can't? Is there any vetting of a design AI produces? If a decision needs human approval, how does that human know enough to catch a bad one? These aren't edge cases — they're the basic org-design questions any operating model needs answered, and right now almost nobody is spending real time on them.

## 2. Is it actually effective?

Say we solve the operating model and AI ends up doing most of the thinking. Is it good at it? Can it design to your requirements, implement changes correctly, troubleshoot faster than a person? There's no universal answer, because it's entirely relative to your data.

"Garbage in, garbage out" is a cliché because it's true. Is your source of truth accurate and current? Are your business requirements structured clearly? Is your design intent actually linked to those requirements? Are your configs generated dynamically, with testing built into the pipeline? If the answer is yes across the board, AI has a genuinely strong shot at being effective. Most organizations aren't there yet — and bad data plus AI doesn't just produce wrong answers, it produces confident, consistent, wrong answers.

## 3. What's it actually worth?

If you think AI usage is close to free, that's about to change your mind. Every frontier lab is raising enterprise pricing. GitHub Copilot moved off flat-rate to token-based billing. The all-you-can-eat era is over.

Concretely: I've seen a single AI coding seat run around $1,500 a month. Once you add up every internal chatbot and every API call across a firm, total spend can land closer to $3,000-5,000 per user, per month, once it's actually tracked. Left untracked, it balloons quietly until someone finally asks whether the output is worth the spend. So the real question stops being "is AI the future" and becomes: what's the value of using it, and what price are you paying to get there?

## Coming back to the original question

Is network automation still relevant in the age of AI? Yes — and the three questions above are exactly why.

**Model of operation.** Nobody has a clean answer yet, and honestly may not for a while. But the more automated your current practices are, the easier and safer it is to bring AI in. Well-designed automation already carries checks and balances — approvals, validation, testing — and those feed directly into whatever AI layer eventually sits on top.

**Effectiveness.** Automation maturity is data maturity. If your source of truth isn't well defined and maintained, AI won't be effective, full stop. Flip it around: if your automation is already mature, plugging in AI isn't just easy, it's a multiplier. You've already got clean state, solid observability, well-documented history — AI on top of that becomes a genuine force multiplier rather than a coin flip.

**Value.** This is where automation actually pays for itself. Once something's automated, you get the same correct result every time, without paying the AI cost on it again. Why would you ask AI to re-solve the same problem repeatedly, incurring the same cost and the same risk of error each time? Using AI to build automation is the disciplined move. Using AI as a permanent substitute for it isn't.

Automation has always been about reducing the time and cost to get a result humans used to produce by hand. Using AI to get there faster is an easy call. But once you've automated something, you get that same result every time without paying for it again — which is exactly why I think network automation isn't just still relevant, it's a requirement for AI in network management to actually work. There are still real unanswered questions about what the future operating model looks like. But the groundwork — clean source of truth, tested pipelines, real observability — is something worth investing in now, regardless of how those questions eventually get answered.
