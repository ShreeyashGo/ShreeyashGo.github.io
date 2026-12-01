---
layout: project_detail
title: "COSMIR"
permalink: /projects/cosmir/
header: no
topic: agents-and-language-models
context: "Microsoft Research · NeurIPS 2025 workshop"
project_figure:
  image: /images/projects/cosmir-workflow.png
  width: 1560
  height: 868
  alt: "A planner, worker, and manager use shared structured memory to answer a long-context question."
  caption: "The COSMIR workflow. Figure 1 from the paper."
references:
  - label: Read the paper
    url: https://arxiv.org/abs/2510.04568
  - label: Publications
    url: /publications/#cosmir
---

Answering questions about long documents often requires connecting clues that appear far apart. COSMIR processes the document in chunks while maintaining a shared record of evidence, inferred facts, and open questions. On the HELMET long-context question-answering benchmark, this design improved answer scores over the Chain of Agents baseline. The quality of evidence extraction remained a bottleneck.
