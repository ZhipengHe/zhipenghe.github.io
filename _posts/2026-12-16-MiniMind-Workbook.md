---
layout: post
title: "MiniMind Workbook: Teaching Myself How an LLM Is Trained"
date: 2026-12-16 09:00:00+1000
description: I use large language models every day but had never trained one, so I built a course for myself from the code of MiniMind.
tags: LLM PyTorch Course
categories: AI
image: /assets/img/posts/minimind-workbook.jpg
og_image: /assets/img/posts/minimind-workbook.jpg
giscus_comments: true
related_posts: true
---

I use large language models every day. I build agents on top of them, wire them into frameworks and have tested almost everything around them. But at some point I had to admit something: I had never trained one. No pretraining, no fine-tuning, nothing. I know the architectures from papers, and my PhD was full of deep learning, yet how a model actually learns to talk was still a black box to me.

So I decided to get hands-on. I picked [MiniMind](https://github.com/jingyaogong/minimind){:target="\_blank" rel="noopener"} by jingyaogong, an open-source project that trains a small chat model, 63.9 million parameters, from scratch on a single GPU. It is small enough to read in full, and it still goes through the same stages a large model does.

To work through it, I built [**MiniMind Workbook**](https://minimind.zhipenghe.me){:target="\_blank" rel="noopener"}. I prepared it with Claude Fable 5.2, and had Gemini 4 Neon and GPT-6.2-Astra review it. It breaks the code into 14 lessons with plenty of visualisations, and every measured number on a page comes from actually running that code. The lessons start from the tokenizer and attention, go through pretraining, and then spend a good while on post-training: fine-tuning, LoRA, distillation, DPO, PPO, GRPO and tool use learned through reinforcement learning.

<div class="mt-3 mb-2">
  <a class="repo-frame" href="https://minimind.zhipenghe.me" target="_blank" rel="noopener" aria-label="Open MiniMind Workbook">
    <span class="repo-frame-bar"><span class="repo-frame-dots"></span>minimind.zhipenghe.me</span>
    <img src="{{ '/assets/img/posts/minimind-workbook.jpg' | relative_url }}" alt="MiniMind Workbook Overview page, with the 14 lessons listed in the sidebar" loading="eager">
  </a>
</div>
<div class="caption">The Overview page, with the 14 lessons in the sidebar.</div>

Fair warning: this is not a course for someone new to machine learning. It assumes you can read Python and already know how a neural network learns. It is for people like me, who already understand AI and use it a lot, but want to see what happens underneath when a model is trained.

One more thing: MiniMind is still moving. The course reads one fixed version of its code, and I plan to catch up with the new commits every month. Maybe. Just maybe.

<!-- prettier-ignore -->
> ##### Thanks
>
> A big thank you to jingyaogong and the MiniMind contributors. You wrote the model and the training code, published the data and the trained weights, and kept it all small enough for one person to read from start to finish. This course would not exist without that work.
{: .block-tip }

Start at [minimind.zhipenghe.me](https://minimind.zhipenghe.me){:target="\_blank" rel="noopener"}. The source is on the [`learn` branch](https://github.com/ZhipengHe/minimind/tree/learn/learn){:target="\_blank" rel="noopener"} of my copy of the repository.
