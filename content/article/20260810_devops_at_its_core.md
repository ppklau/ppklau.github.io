---
title: "DevOps at Its Core: What Manufacturing Can Teach IT (and Why NetDevOps Needs It Most)"
date: 2026-08-10
draft: false
tags: ["Network Automation", "NetDevOps", "DevOps"]
summary: "The root of DevOps was to increase efficiency by removing constraints."
---
When I first got into DevOps, I was introduced to The Phoenix Project. By that point I'd already come across plenty of explanations of what DevOps actually is — some purely technical, framed around automating build and test with CI/CD pipelines; others more ideological, framed around bridging the communication gap between development and operations. Both are valid. Neither resonated with me the way The Phoenix Project did.

The book opens with a car parts company falling apart at the seams, unable to keep pace with competitors. It doesn't take long to see that even a company that doesn't think of itself as a technology business is entirely dependent on one. What follows is the book's central move: it takes every dysfunction in this fictional IT department and shows that the discipline needed to fix it already exists — in how factories are run. Managing inventory. Managing constraints. Optimising for maximum output and minimum defects.

I found this genuinely intriguing, partly because I'd spent part of my career heading up operations for a manufacturing plant, and I know first-hand how many moving parts there are to running a factory efficiently. And like the book's protagonist, my first reaction was scepticism. Can you really compare a field as complex and intellectually demanding as IT to manufacturing?

## The unit of work
One of the first ideas the book introduces is deceptively simple: a unit of work. On a factory floor, this is easy to picture — a component, a sub-assembly, a finished product. Whatever it is, everyone on the line understands it, which means everyone's efforts point in the same direction.

In technology, this is far murkier than it should be. Are we optimising for the number of changes shipped? Commits merged? Deployments completed? This sounds like a semantic quibble until you notice how rarely it's actually discussed. We complain endlessly about IT projects running late and IT departments operating chaotically, but we almost never have a structured conversation about what "running efficiently" would even mean for a department like this. Success becomes a subjective judgement call rather than something you can point to.

I don't think there's one correct answer to "what is a unit of work in IT" — and there probably shouldn't be, because it likely looks different at different stages of the pipeline. But you have to start somewhere, and my suggestion is to start with something simple: a deployed change. Not a commit, not a merged pull request, not a ticket closed — an actual change that has shipped and is running in production. It's the closest proxy we have to what customers and clients actually experience, and it has the added benefit of encouraging the behaviour you want more of: shipping.

You can refine the definition later. What matters is picking a starting point everyone agrees on, rather than leaving it undefined and wondering why nobody's efforts line up.

## The TSMC objection, answered by TSMC
The usual pushback here is that technology is too complex, too novel, too intellectually demanding for factory thinking. Manufacturing is comparatively simple — you know your inputs, you know your outputs, you're optimising a known process. Software isn't like that.

TSMC is the cleanest rebuttal to this argument I know of, and it comes from within manufacturing itself. TSMC is a semiconductor foundry that, as of the most recent figures, holds close to 70% of the global foundry market — a share that's climbed from roughly 64% just a couple of years prior. Their fabrication process is arguably more intricate than most enterprise software systems will ever be. And critically: even with the resources of an entire nation behind the effort, the US has struggled to replicate what TSMC does on Taiwanese soil. This isn't a process other people can simply decide to copy.

So the "manufacturing is simple, software is complex" argument doesn't hold. If anything, it runs the other way — TSMC operates at a level of process complexity and precision that most software organisations aren't close to, and they still run it as a factory. The mindset isn't incompatible with complexity. It's what complexity demands.

## Designing for the factory, not just the product
So how do you turn an IT department into a TSMC? The starting point is realising that manufacturing plants optimise for scale from the very beginning — and that optimisation doesn't wait until production starts.

At design time, a good design doesn't stop at "this works as a proof of concept." It has to work for the manufacturing process too. There's no point in a design the production line has no realistic way of building at scale. This isn't a one-way handoff either — manufacturing constraints regularly feed back into design. The important part is that this conversation happens early, not as an afterthought once something's already built.

This is where the analogy lands most directly on NetDevOps. When engineers design a new piece of software, or a new data-centre network fabric, and don't simultaneously design how it gets deployed, secured, audited, and observed — that's a job half done. It might function. It might even pass every test in isolation. But if automation, security, auditability, and observability weren't part of the design from the outset, you end up with something that's fundamentally hard to scale, because everything downstream of "does it work" is still manual. A complete design includes the operational path, not just the artefact.

The second half of this is the feedback loop, and it's just as important as the design discipline. In a factory, when the outcome isn't what's expected, the design gets tweaked, the process gets tweaked, and this cycle never really stops — always chasing higher yield, fewer defects. In IT and network engineering, the equivalent is: when something is found broken in the field, it gets adjusted by engineers and redeployed — quickly, and in an automated manner. Not queued behind a change-approval process that takes longer than the fix itself.

## You can't improve what you can't measure
TSMC doesn't run on instinct. They track wafer yield, defect density, capacity utilisation, cycle time — metrics that tell them precisely when something is working and when it isn't, so they can act on it rather than guess.

Technology already has an equivalent, if we choose to use it properly: the DORA metrics — deployment frequency, lead time for changes, change failure rate, and mean time to recovery. These aren't arbitrary KPIs invented for a dashboard. They're the direct translation of "wafer yield and defect density" into IT terms: how fast can you ship, how long does a change take to land, how often does it break, and how quickly do you recover when it does. Track these consistently and you have exactly what TSMC has — an objective, continuously improving picture of whether your department is actually running well, instead of a subjective feeling about whether things seem chaotic or not.

## NetDevOps needs this too
Everything above is a DevOps argument, but it applies with at least as much force to NetDevOps — arguably more, because network engineering has historically been slower to adopt this discipline than application development has. Manual changes, tribal knowledge, config drift, and audits done after the fact are all symptoms of a team that has never agreed on its unit of work, never designed automation and observability in from the start, and has no equivalent of DORA metrics to know whether it's actually improving.

Agreeing on a definition of work. Understanding how that work actually flows. Designing automation, security, and observability in from day one rather than bolting them on. Building a feedback loop that closes quickly. None of this is glamorous. It's also exactly the mindset shift that takes a network organisation out of chaos and into something closer to what TSMC has built — not because the work is simple, but because even the most complex process in the world runs better with this discipline than without it.