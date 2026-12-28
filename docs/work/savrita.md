---
title: Savrita
description: A Java 25 library for building interactive forms, data browsers and dashboards in text terminals and consoles.
hide:
  - navigation
---
<div class="project-lead is-violet">
  <div class="project-art" aria-hidden="true"><img src="../../assets/img/savrita-terminal.webp" alt="" loading="eager" decoding="async"></div>
  <div class="project-lead-breadcrumb"><a href="../">← All projects</a><span>EGOTHOR · TERMINAL UI</span></div>
  <div class="lead-columns">
    <div>
      <p class="overline">JAVA 25 · TEXT TERMINALS &amp; CONSOLES</p>
      <h1>Savrita</h1>
      <p class="project-punchline">Build full-screen applications for the terminal.</p>
      <p>In the tradition of Turbo Vision, Savrita brings menus, forms and dialogs to the text console. Operators can browse records, edit a field and confirm a change using the keyboard.</p>
      <div class="lead-links"><a href="https://www.egothor.org/savrita/">Project documentation ↗</a><a href="https://github.com/Egothor/savrita">Source repository ↗</a></div>
    </div>
    <div class="big-mark" aria-hidden="true">&gt;_</div>
  </div>
</div>
<div class="project-prose" markdown="1">
## A shift handover

The operator enters a team name and reviews it in a confirmation dialog. In this example, the operator can press Enter to accept the Operations team or cancel and return to the form. [Build the form ↗](https://www.egothor.org/savrita/forms/)

![Shift handover form with the Operations team selected and the Confirm button in focus](../assets/img/savrita-handover.webp)

## A live queue monitor

The monitor plots the last 72 readings. When the connection drops, the application keeps the last reading visible and marks it as stale. Here the queue was at 86% capacity when the last update arrived.

![Dispatch queue monitor showing 860 of 1,000 jobs, a stale reading and a history of queue utilization](../assets/img/savrita-monitoring.webp)

## Building and testing an interface

Assemble reusable widgets into layouts that adapt to the terminal size. Tables and trees can load visible rows on demand. The Linux JLine adapter supports keyboard navigation and optional mouse input. Applications can use Unicode or ASCII and run in color or monochrome.

The in-memory driver lets you send keystrokes, resize the screen and inspect SVG snapshots in automated tests. [Explore the widget gallery ↗](https://www.egothor.org/savrita/gallery/) · [Test an interface ↗](https://www.egothor.org/savrita/automation/)

<!-- Content owner: Leo Galambos. Review by: 2027-12-28. Images and examples from the official Savrita documentation. -->
</div>
<div class="next-project"><a href="../">← Project overview</a><a href="../j7m/">Next: J7M →</a></div>
