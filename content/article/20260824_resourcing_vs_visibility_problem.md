---
title: "You Don't Have a Resourcing Problem. You Have a Visibility Problem."
date: 2026-08-24
draft: false
tags: ["Network Automation", "Digital Transformation", "Resource Planning", "Jira", "WIP Limits"]
summary: "Before you argue about capacity, make it visible. A simple Jira flow and a few dashboards turn \"we're too busy\" from a feeling into a finding."
---
You're mid-transformation, trying to move something forward, and you need someone else's time. They tell you they're too busy. Your first instinct is to see them as a blocker.

That instinct is usually wrong, or at least aimed at the wrong target. The actual problem is that nobody in the organisation — not you, not them, not their manager — can currently answer the question "how loaded is this person, really, and why?" You're not arguing about capacity. You're arguing without data, which is a different and much worse argument to be having.

---

## "There's too much work" is not the problem statement it sounds like

The most common sentence in a transforming team is some version of "there's too much work, we'll never finish it." Treated as a factory, that sentence describes the norm, not a crisis. A factory running flat out, with more demand than it can currently clear, is a factory doing its job. Whether you expand capacity to meet that demand is a separate business decision — a real one, worth having — but it's not evidence that something's broken.

What is worth addressing directly is the feeling of being overwhelmed, because that feeling shows up regardless of whether the team is actually efficient or not, and for different reasons each time. When people can't tell what to focus on — when the signal of "what actually matters right now" is buried under everything that's merely possible — that's noise, and noise is what produces the overwhelmed feeling. A team that's genuinely efficient still feels swamped if nothing filters that noise out, because they can't see their own output clearly enough to feel productive rather than buried. A team that's genuinely under strain feels it more acutely because the noise is dragging them into constant context-switching on top of the load. Same feeling, two different mechanisms, two different fixes — good prioritisation and WIP discipline for the first, noise reduction for the second. Keep that distinction in mind; it's going to matter later, because the same system ends up solving both.

---

## What a resource constraint actually looks like

Back to the factory floor. What you don't want to see is some stations running under capacity or sitting idle while others get hammered. That imbalance is the signal — but the signal alone doesn't tell you what's causing it, and there are at least three different causes hiding under the same symptom:

- The team is already efficient and genuinely needs more hands to meet demand. The tell: the queue of ready, actionable work keeps growing week over week even though throughput is steady — people are clearing work at a normal rate, there's just more coming in than they can absorb.
- Too much time is being lost to context-switching, and output drops as a result. The tell: work-in-progress sits consistently above the agreed limit, lots of items get touched briefly and set back down, and total throughput is flat or falling despite everyone looking busy.
- Skill differences mean some people are running hot while others on the same team coast. The tell: the overload isn't spread across the team, it's concentrated on one or two specific people, sprint after sprint, while their teammates sit comfortably within their limits.

You can't tell these apart by feel. You need the data, and closer investigation once you have it — which is exactly what makes this worth setting up deliberately rather than trusting your gut.

---

## Why this bites hardest in networking teams specifically

In a networking environment, project work and unplanned work — fire-fighting — compete for the same people, constantly. Prioritisation, left unmanaged, defaults to whoever's loudest.

Planning makes it worse. Multiple project managers, each running their own Gantt chart, each asking the same people the same question: what tasks do you expect, and how long will they take? People answer with high-level items and high-level guesses, because that's all anyone can offer — nobody asking the question has visibility into what else that person is already carrying, across every other project and every piece of unplanned work competing for the same hours. You end up with finger-in-the-air dates that everyone quietly knows they'll struggle to hit.

The fix isn't a better estimating technique. It's a mindset shift: the further out you try to forecast, the less reliable that forecast gets. The realistic move is to accept that things will change, and focus your confidence on near-to-mid-term milestones instead of long-range certainty you were never going to have anyway.

---

## One way to build the visibility: a deliberately simple Jira flow

This isn't the only way to use Jira — it's a flexible tool, and there are plenty of valid setups. Here's the one I'd propose, kept intentionally minimal:

![Jira workflow statuses: New, Backlog, Ready, In Progress, Done, Won't Do — and which are shown on the active board](jira_flow.png)

A few deliberate design choices in there:

Whoever owns a work item owns its triage — they decide whether it's real work, not whoever raised it. Anything that isn't "Ready" doesn't show up on the board at all, which is the noise filter doing its job: the team isn't staring at a wall of maybe-work, only at what's actually actionable and ranked. The team sets its own WIP limit, because there's no point loading up concurrent work when context-switching is expensive — and that limit has to explicitly leave room for unplanned work, or the first fire that comes in blows the whole system up.

This is also where the overwhelm point from earlier gets resolved, not just diagnosed. The Ready-queue filter cuts the noise immediately — nothing lands in front of anyone until it's genuinely actionable. The WIP limit gives people back their focus immediately — nobody's holding six things loosely instead of two things properly. Both of those effects show up in how the work feels within days, well before you have enough history to say anything about actual resourcing.

---

## The slower payoff: let it run, then look at the data

Run this for a few weeks and set up dashboards. Here's roughly what that starts to show, using illustrative mock data rather than anything from a real team:

A ready-queue runway view — queue size divided by trailing throughput, roughly how many weeks of already-actionable work already exist per team — turns "we're slammed" into a number. In this mock-up, most pods sit under two weeks (healthy); one, Network Engineering, sits at 6.4 weeks and climbing.

![Ready-queue runway in weeks per pod](ready_queue_runway.png)

A capacity-planning view plots queue size against throughput directly. A pod with a lot ready and low throughput isn't just busy — it's short on hands relative to demand. That's the difference between "everyone's working hard" and "this specific team cannot keep up," made visible instead of argued about.

![Capacity planning: ready-queue size against throughput per pod](capacity_planning.png)

A trend view answers whether each pod's ready queue is growing or burning down — because a snapshot alone can't tell you if this week is unusual. Network Engineering's queue doubling over six weeks while every other pod trends flat or down is the earliest confirmation that something structural is going on, not a rough patch.

![Ready-queue trend per pod over six weeks](ready_queue_trend.png)

A per-person WIP view answers a narrower, more operational question: who's overloaded today, not which team needs more people. Useful for a stand-up. Not, on its own, evidence of anything long-term.

![Current WIP against limit per person](wip_per_person.png)

And the sharpest view of the five asks the question this whole piece has been circling: is that a busy week, or a pattern? The same WIP-versus-limit numbers, read back across eight weeks per person. One person chronically over limit six weeks out of eight looks nothing like someone who had one bad sprint — even though, in any single snapshot, they'd look identical.

![WIP against limit per person across eight weeks](wip_pattern_8_weeks.png)

---

## That distinction is the whole point

Without the trend, "Network Engineering is overloaded" is a feeling — the same feeling everyone on every team has always had about being too busy, and it will keep changing depending on who you ask and what week it is. With six weeks of ready-queue growth, a team sitting at 6.4 weeks of runway against a healthy 2, and one person chronically — not occasionally — over their limit, it stops being a feeling and becomes a finding.

That's the finding that finally makes the earlier conversation possible — the one no Gantt chart, no high-level estimate, and no loudest voice in the room could ever produce: do we add headcount to Network Engineering, rebalance skills toward it, or accept that its milestones need to move? None of those are comfortable questions. But they're now questions you can actually answer, instead of ones you can only argue about.
