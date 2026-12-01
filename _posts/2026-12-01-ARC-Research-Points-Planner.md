---
layout: post
title: "ARC Points Planner: Mapping Your Grants Under the 13-Point Cap"
date: 2026-12-01 15:00:00+1000
description: An unofficial, browser-only planner for modelling multi-year ARC NCGP grant pipelines against the 13-point Research Points cap from 2027 to 2032.
tags: ARC NCGP Grants Research Tools
categories: Research WebDev
image: /assets/img/posts/arc-points-planner.jpg
og_image: /assets/img/posts/arc-points-planner.jpg
giscus_comments: true
related_posts: true
---

From 2027, the Australian Research Council (ARC) National Competitive Grants Program (NCGP) moves to a set of reformed schemes, with each researcher's involvement measured in [Research Points](https://www.arc.gov.au/research-points) under a 13-point cap. Every application and every funded project takes up points, so planning which schemes to apply for, and when, means thinking several years ahead.

After sitting through a school presentation on the ARC changes, I wanted a visual way to reason about those multi-year limits. I started from a quick prototype with an AI coding agent (Gemini 4 Neon) and refined the rules into [**ARC Points Planner**](https://arc-points.zhipenghe.me){:target="\_blank" rel="noopener"}, a free, unofficial workbench that runs entirely in your browser.

<div class="mt-3 mb-2">
  <a class="repo-frame" href="https://arc-points.zhipenghe.me" target="_blank" rel="noopener" aria-label="Open ARC Points Planner">
    <span class="repo-frame-bar"><span class="repo-frame-dots"></span>arc-points.zhipenghe.me</span>
    <img src="{{ '/assets/img/posts/arc-points-planner.jpg' | relative_url }}" alt="ARC Points Planner showing a sample mid-career plan: a 2027 to 2032 grant timeline above a quarterly point-load chart with the 13-point cap line" loading="eager">
  </a>
</div>
<div class="caption">The sample mid-career plan: grants on the timeline above, quarterly point load against the 13-point cap below.</div>

## What it shows

The planner puts a quarterly grant timeline (2027 to 2032) directly above a point-load chart, with the 13-point cap drawn in red. In the sample mid-career plan above, an existing Legacy DP (0 points) sits alongside three planned NCGP bids: Explore Lead CI (5), Breakthrough Lead CI (5) and CIEF CI (2). Together they peak at 12 of 13 points, leaving no room for another 3-point CI role.

That is where Plan B matters. Click **If Funded** on any planned bid to switch it to **If Unfunded**: its points are released at the outcome date, and you see straight away what opens up. Click any quarter and **What Fits?** lists the scheme and role combinations that fit your free points without breaching the cap later.

## Comparing plans

- **Scenarios and templates:** compare strategies side by side, or start from the **Fresh Postdoc / ECR**, **Mid-Career Researcher (MCR)** or **Senior Lead** templates.
- **Team / Co-CI:** add co-investigators by hand, or import a colleague's share link, to check whether everyone has point headroom for a joint bid.
- **Eligibility:** enter your PhD conferral date and career interruptions to see your ECR cutoff on the timeline.

## Your plan stays on your device

The app is a static site with no backend. Plans, collaborator profiles and eligibility dates are stored only in your browser's local storage: no accounts, no cookies, no analytics and no server storage. Sharing works through a compressed link that carries only your active scenario in the URL itself (keeping your other drafts and collaborator profiles private), with custom grant titles stripped by default.

You can also export the timeline as a PNG or PDF, add round dates to your calendar, back up everything as JSON, or copy your plan into an AI assistant.

## Please check the official guidelines

This is an independent planning aid, not an ARC product. The scheme rules come from public ARC announcements, verified in November 2026, and each scheme is marked as **Confirmed** or **Indicative**. Always confirm eligibility, dates and point limits against the final Grant Opportunity Guidelines and the ARC Research Management System (RMS) before you apply.

## Try it

Open [arc-points.zhipenghe.me](https://arc-points.zhipenghe.me){:target="\_blank" rel="noopener"} and try the **Quick Tour (5 steps)** in the top banner, explore the sample plan, or start from a blank pipeline. The code is open source under the MIT License on [GitHub](https://github.com/ZhipengHe/arc-research-points){:target="\_blank" rel="noopener"}. If you spot a rule that has changed or something that does not match your situation, please open an issue or leave a comment below.
