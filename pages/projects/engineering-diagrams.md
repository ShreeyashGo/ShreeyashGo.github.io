---
layout: project_detail
title: "Engineering Diagrams from Text"
permalink: /projects/engineering-diagrams/
header: no
topic: agents-and-language-models
context: "Microsoft Research · AAAI 2025 workshop"
project_figure:
  image: /images/projects/pid-example.png
  width: 924
  height: 434
  alt: "A reference piping and instrumentation diagram showing a vessel, pumps, pipes, and instruments."
  caption: "Example P&ID sheet from the DEXPI Consortium, shown in Figure 1 of the paper."
references:
  - label: Read the paper
    url: https://arxiv.org/abs/2412.12898
  - label: Publications
    url: /publications/#agentic-diagrams
---

Piping and instrumentation diagrams describe how equipment, pipes, and instruments connect in an industrial process. This prototype turns a written description into a structured representation of those elements, then uses rules to produce an editable diagram in the DEXPI exchange format. On a small test set, the prototype included more of the requested elements and produced more complete diagram files than direct generation by a language model.
