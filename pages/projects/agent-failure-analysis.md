---
layout: project_detail
title: "Diagnosing Failures in Production AI Agents"
permalink: /projects/agent-failure-analysis/
header: no
topic: agents-and-language-models
context: "DoorDash · Summer 2026"
project_figure:
  image: /images/doordash-failure-mining.webp
  width: 768
  height: 221
  alt: "A two-stage diagram showing failure mining followed by a loop that tests proposed fixes."
  caption: "Failure mining and tuning. Figure 9 from the DoorDash Engineering write-up."
  remove_black_background: true
references:
  - label: DoorDash Engineering write-up
    url: https://careersatdoordash.com/blog/2026-summer-engineering-intern-projects-part-one/
  - label: Field Notes
    url: /blog/
---

Diagnosing a production AI agent failure often means piecing together evidence from transcripts, prompts, and code. This project explores how to do that systematically by grouping recurring failures, testing hypotheses against the source sessions, and checking proposed fixes for regressions. In a comparison using production traffic, both the structured pipeline and general-purpose agents found real issues. The structured pipeline made it easier for engineers to trace a diagnosis back to its evidence.
