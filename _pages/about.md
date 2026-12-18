---
permalink: /
layout: home
title: "Adrian Enders"
author_profile: false
description: "Adrian Enders is a PhD student in Finance at London Business School working on financial econometrics and machine learning in finance."
redirect_from:
  - /about/
  - /about.html
# Short bio shown beside the photo at the top of the page (Markdown).
intro: |
  I work on financial econometrics and machine learning in finance, with interests in extreme price moves, how shocks spread across firms, and robust causal inference.

  Before my PhD, I was an Economist Apprentice at Amazon, where I worked with Amazon Scholars on forecasting research and evaluated seller policies using causal inference. Outside research, I enjoy cycling, cooking, and yoga, and I rowed for Cal Men's Rowing (national champions in 2022 and 2023).
---

## Education

<div class="education-list">
  <div class="education-item">
    <div class="education-item__main"><strong>PhD in Finance</strong>, London Business School</div>
    <div class="education-item__date">Expected 2032</div>
  </div>
  <div class="education-item">
    <div class="education-item__main"><strong>Master of Analytics</strong>, UC Berkeley</div>
    <div class="education-item__date">2023–2024</div>
  </div>
  <div class="education-item">
    <div class="education-item__main"><strong>BA in Economics and Data Science</strong>, UC Berkeley</div>
    <div class="education-item__date">2020–2023</div>
  </div>
</div>

<style>
.education-list { margin: 0.6rem 0 1.5rem; max-width: 620px; padding-left: 1.1rem; }
.education-item {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 1rem;
  padding: 0.4rem 0;
}
/* Timeline line: a 2px segment from each dot's centre to the next one's, so it starts and
   ends exactly at the first and last dots even when entries wrap. */
.education-item:not(:last-child)::after {
  content: "";
  position: absolute;
  left: -1.1rem;
  width: 2px;
  top: calc(0.4rem + 0.825em);
  bottom: calc(-0.4rem - 0.825em);
  background: #d5dde8;
}
/* 10px dot centred on the line (1px in from the list edge) and on the first text line. */
.education-item::before {
  content: "";
  position: absolute;
  box-sizing: border-box;
  left: calc(-1.1rem - 4px);
  top: calc(0.4rem + 0.825em - 5px);
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #fff;
  border: 2px solid var(--global-base-color);
  z-index: 1;
}
.education-item:first-child::before { background: var(--global-base-color); }
.education-item__date { color: #666; font-size: 0.9rem; white-space: nowrap; }
</style>
