---
title: "Transformation Isn't a Build Problem. It's a Sequencing Problem."
date: 2026-08-17
draft: false
tags: ["Network Automation", "Digital Transformation", "Source of Truth", "Observability", "NetDevOps"]
summary: "Fund the boring one. Lead with the felt one. Why transformation is mostly about what you fix first, what you fix quietly, and what you make sure everyone can see."
---
Most advice on "digital transformation" is really advice on building something new. Pick a target architecture, prototype it, iterate, ship. That works fine if you're starting from a blank canvas.

You rarely are.

In network automation, transformation almost never means net-new. There's an existing network, an existing set of tools nobody wants to admit they're still using, and an existing team who has to keep the lights on while you're changing the wiring underneath them. You inherit a list of things everyone already knows are broken. The gap between where you are and where you want to be usually isn't a technical unknown — it's well understood, sometimes painfully so. What's unknown is how to close it without breaking what already works, and without losing the people who have to help you close it.

That's the actual skill in transformation, and it's mostly a sequencing problem: what you fix first, what you fix quietly, and what you make sure everyone can see.

---

## The engine underneath everything

Strip transformation away for a second and look at how anything new gets built. It's the same loop regardless of domain: an idea becomes a prototype, the prototype gets feedback, the feedback reshapes the prototype, and eventually something makes it to production.

![Idea, Prototype, Feedback, Production loop](build_loop.png)

Production isn't the finish line either. Anything worth using keeps evolving once real usage starts hitting it. That loop is the engine. Everything else in this piece happens on top of it, not instead of it.

---

## What transformation bolts on top

Transformation runs the same engine, but wraps it in a layer that net-new work doesn't need. You start by describing where you actually are, not where you'd like to be — and that description isn't yours to write alone. It needs the people currently living with the problem.

<img src="transformation_layer.png" alt="Current State, Gather Views, the build loop, Adoption &amp; Growth, Future State" style="max-width: 320px; display: block; margin: 0 auto;">

That's the part that eats the most time and is easiest to underinvest in: gathering views, agreeing on what the gap actually is, and — after you ship something — winning adoption, not just shipping features. Skip the stakeholder work and you get a technically correct prototype that nobody adopts.

---

## Three pillars, one hard decision

Here's what that looks like concretely, in network automation. There are three pillars I keep coming back to: Source of Truth, Automation Engine, and Observability.

![Automation Engine, Source of Truth, Observability](three_pillars.png)

Automation Engine does the repeat work so people don't have to. Source of Truth is where the data actually lives — and it turns out to be the pillar everything else quietly depends on, which becomes obvious the moment you try to automate anything against data you don't trust. Observability is how you actually know your network: not just monitoring, but foresight — catching problems before they become incidents, instead of finding out from a ticket.

These are simple concepts. The hard part isn't defining them. It's deciding which one you tackle first.

---

## Fund the boring one. Lead with the felt one.

My data was in a bad state, and everything downstream of automation depends on trustworthy data — so on paper, Source of Truth should have been the obvious starting point. I made it a prerequisite instead: necessary, funded, actively worked on, but not the pillar I led with publicly.

I led with Observability, and the reason comes down to what people can actually feel. Nobody gets excited about a clean data model. It's real work, it matters enormously, and it's invisible to almost everyone outside the team doing it. Observability is the opposite. My team was constantly playing catch-up — reactive rather than proactive — and monitoring, while it does a perfectly good job telling you a device just broke, has an obvious ceiling: it can't tell you a problem is coming. The gap between "we found out from a page" and "we saw it developing and fixed it before anyone noticed" is a gap people feel immediately, including the people who aren't on your team.

That felt value is what buys you allies. Transformation isn't a solo project — you need people choosing to get on board before you can call it adoption rather than a mandate — and the fastest way to earn that isn't the theoretically correct starting point. It's the pillar that makes the improvement visible to the people you need on your side. Source of Truth still gets built. It just doesn't get to be the headline.

---

## Nothing in a prototype is sacred

The build itself follows the same fail-fast logic as the generic loop from earlier — nothing in a prototype should be precious. If a piece of tooling isn't the right fit, better to find out early than defend a bad choice out of sunk cost.

The stack I ended up with is deliberately minimal and open-source, containerised with Podman Quadlet on RHEL so a future move to Kubernetes stays cheap if we need it.

![Prototype platform stack](prototype_stack.png)

For Source of Truth: a Golden Source Registry — a table naming which system owns which piece of data — and a tool registry alongside it. Infrahub gives flexible schema for device data; Infoblox, already in place and purpose-built for IPAM, plugs straight in rather than getting replaced for the sake of it.

For the Automation Engine: Ansible playbooks and scripts, run and tracked through Semaphore as the orchestration layer.

For Observability: SolarWinds stays, because it's good at what it does and the team already trusts it. SuzieQ is the new addition — network state collection and analysis, including before-and-after verification for changes, which is the start of the foresight capability monitoring alone can't give you.

None of this is sacred. It's a prototype platform built to prove the pillar that matters most right now, not a permanent architecture.

---

## The lesson isn't about the stack

The pilot devices go on next, and the platform will earn or lose its case on whether Observability actually gets better fast enough for people to notice. But the lesson here isn't really about network automation, and it isn't about this particular stack either.

Every transformation has a Source of Truth problem: some unglamorous, structurally necessary piece of work that everything else depends on but that earns you no visible credit for doing it. And every transformation has an Observability problem: some pillar where the gap between current and future state is something people can actually feel, not just something you can point to on a slide.

Fund the first one quietly. Lead with the second one loudly. That's not a shortcut around doing the unglamorous work — it's what buys you the time and the allies to get it done.
