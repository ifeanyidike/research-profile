---
layout: about
title: about
permalink: /
subtitle: >
  Founding AI Engineer, <a href="https://datastrut.ai" target="_blank">Datastrut AI</a> &nbsp;·&nbsp;
  MSc Financial Engineering (in progress), <a href="https://wqu.edu" target="_blank">WorldQuant University</a> &nbsp;·&nbsp;
  Researcher

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Port Harcourt, Nigeria</p>
    <p><a href="mailto:ifeanyi@ifeanyidike.com">ifeanyi@ifeanyidike.com</a></p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 3

latest_posts:
  enabled: false
  scrollable: false
  limit: 3
---

I'm an AI engineer and applied mathematician interested in **how machine learning systems learn reliable structure from complex, temporally-ordered data** — whether that data is spoken dialogue, video, or financial time series. My primary research focus is conversational AI — specifically the problems of turn-taking, multi-speaker dynamics, and real-time speech understanding that arise when voice AI systems meet the messiness of actual human speech.

This interest is grounded in production experience. As founding AI engineer at [Datastrut AI](https://datastrut.ai), I've built voice AI agents and multi-speaker collaboration systems for the construction industry. At [Cenphi](https://cenphi.io), I built multimodal pipelines that jointly reason over speech, video, and language. These systems work, but they expose hard research gaps — particularly around evaluation methodology for interactive voice agents and robustness to domain-specific disfluency — that engineering alone cannot close.

My current research investigates **ATR (Acoustic Turn-over Rate)** ([paper](https://doi.org/10.5281/zenodo.24562516), [code](https://github.com/ifeanyidike/atr-metric)), a VAD-based endpoint rate for overlap scenarios in full-duplex dialogue. The corrected version shows that ASR-based endpoint rates depend heavily on transcript coverage: one ASR system returned no words for about half of the clips, and the rule for those clips decided which system scored higher. It withdraws my earlier claim that ATR is about three times more consistent than ASR-based rates; that comparison mixed scenarios and events. Earlier work includes two preprints reproducing the Full-Duplex-Bench pipeline for Gemini: the [v1.0 reproduction](https://doi.org/10.5281/zenodo.20305268) examines ASR backend sensitivity, and the [v1.5 reproduction](https://doi.org/10.5281/zenodo.20354457) evaluates overlap handling and prosodic adaptation across four scenarios.

I hold a **First Class Honours degree in Applied Mathematics** (GPA 4.63/5.0) from the Federal University of Technology Akure and co-authored four IEEE-indexed publications in 2018. I'm currently pursuing an MSc in Financial Engineering at WorldQuant University and actively seeking a PhD position in ML.

I'm particularly interested in connecting with faculty working on speech-language models, full-duplex dialogue systems, multimodal AI, and related areas involving temporal structure in complex data. If that intersects your work and you are considering students, feel free to reach out.
