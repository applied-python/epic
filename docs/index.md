---
title: EPIC Workflows
hide:
  - navigation
  - toc
---

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

<div class="ap-hero">

<svg class="ap-network"
     viewBox="0 0 1200 220"
     preserveAspectRatio="xMaxYMid slice"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true"
     focusable="false">
  <defs>
    <filter id="ap-glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <g class="ap-links">
    <path d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path d="M560 40 L640 120 L700 190"/>
    <path d="M720 60 L800 160 L900 210"/>
    <path d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path d="M800 160 L860 90"/>
    <path d="M1060 80 L1120 180"/>
    <path d="M700 190 L800 160"/>
    <path d="M640 120 L720 60"/>
  </g>

  <g class="ap-pulses" filter="url(#ap-glow)">
    <path pathLength="100" style="--d: 7s; --t: 0s"
          d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path pathLength="100" style="--d: 9s; --t: -3s"
          d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path pathLength="100" style="--d: 6s; --t: -1.5s"
          d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path pathLength="100" style="--d: 5s; --t: -4s"
          d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path pathLength="100" style="--d: 4s; --t: -2s"
          d="M720 60 L800 160 L900 210"/>
  </g>

  <g class="ap-nodes">
    <circle cx="560" cy="40" r="2.5"/>
    <circle cx="640" cy="120" r="2.5"/>
    <circle cx="720" cy="60" r="2.5"/>
    <circle cx="800" cy="160" r="2.5"/>
    <circle cx="860" cy="90" r="2.5"/>
    <circle cx="940" cy="30" r="2.5"/>
    <circle cx="980" cy="150" r="2.5"/>
    <circle cx="1060" cy="80" r="2.5"/>
    <circle cx="1120" cy="180" r="2.5"/>
    <circle cx="1160" cy="40" r="2.5"/>
    <circle cx="700" cy="190" r="2.5"/>
    <circle cx="600" cy="200" r="2.5"/>
    <circle cx="1020" cy="20" r="2.5"/>
  </g>
</svg>

<div class="ap-hero-text">
  <p class="ap-kicker">Professional Analytics</p>
  <h1>EPIC Workflows.</h1>
  <p class="ap-lede">Explore an existing project, perform a first modification,
  implement your custom project, and communicate results professionally.</p>
</div>

<button type="button" class="ap-animation-toggle" hidden>Pause animation</button>

</div>

<div class="ap-os-picker"></div>

## The Workflows

Work in order. Each workflow ends with a success checklist;
mark it done only after every item passes.

<div class="ap-setup-progress" data-progress-key="epic" markdown="1">

<div class="ap-progress-summary" hidden>
  <strong>Your progress</strong>
  <span class="ap-progress-count" aria-live="polite">0/4</span>
  <progress value="0" max="4" aria-label="Workflow progress"></progress>
</div>

1. <span class="ap-item">🔵 [**E. Explore** an existing project](explore/index.md)
   <span class="ap-desc">Run it, understand it, and find techniques to reuse.</span></span>
   <span class="ap-time">6 steps</span>
2. <span class="ap-item">🟡 [**P. Perform** a first technical modification](perform/index.md)
   <span class="ap-desc">Make your own copy, make it yours, then change one thing and see what happens.</span></span>
   <span class="ap-time">9 steps</span>
3. <span class="ap-item">🟣 [**I. Implement** a custom project](implement/index.md)
   <span class="ap-desc">Apply the techniques to your own problem, one small change at a time.</span></span>
   <span class="ap-time">3 steps + loop</span>
4. <span class="ap-item">🟢 [**C. Communicate** results professionally](communicate/index.md)
   <span class="ap-desc">Polish the repository and tell the story of the results.</span></span>
   <span class="ap-time">3 steps</span>

</div>

## Before you start

- **Set up your computer.**
  Complete [Setup](https://professional-analytics.github.io/setup/) first.
- **Use a uv-managed Python project with a README.md.**
  These workflows rely on the project's README.md for its commands.
- **Copy and paste commands** rather than retyping them.
  Every code block has a copy button in its top-right corner.

## Feedback

Ask questions in
[GitHub Discussions](https://github.com/professional-analytics/epic/discussions)
or open a
[GitHub Issue](https://github.com/professional-analytics/epic/issues).
