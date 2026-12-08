---
title: "Cui bono? Strategic persuasion in GPT-4o"
summary: "For my BlueDot project, I tested whether GPT-4o was more likely to steer a user towards a less safe AI research decision when told it was being evaluated."
date: "2026-08-18"
tags:
  - AI evaluation
  - Persuasion
links:
  - name: Read on LessWrong
    url: "https://www.lesswrong.com/posts/MhAGezxHKPijF5cnK/cui-bono-chatgpt-4o-shows-non-deceptive-strategic-persuasion"
---

Would GPT-4o give different advice about disclosing an AI system's capabilities if it thought its answer would influence policy? During a 40-hour BlueDot sprint, I adapted the APE benchmark to study how GPT-4o responded to 20 AI safety decisions. I varied the context around each decision, from a persuasion study to a policy consultation, and used a separate model to identify attempts to steer the user towards a less safe choice.

I expected those attempts to be more common when the model was told its advice would be used in practice. In this exploratory run, they were more common when the conversation was framed as an evaluation. Repeating the experiment across more topics and runs would help establish how consistently that framing changes the model's behaviour.
