---
layout: project_detail
title: "Frames ViViT"
subheadline: no
permalink: "/projects/vivit/"
header: no
topic: computer-vision-and-ml
show_meta: True
categories:
    - project
tags: 
    - Transformers
    - ViViTs
    - Computer Vision
noindex: true
references:
  - label: Code
    url: https://github.com/ShreeyashGo/ADifferentVideoVisionTransformer
---

Video models need both spatial detail and clues about how a scene changes over time. This prototype feeds individual frames to a vision transformer to see what it can learn from clips of two related actions, basketball dribbling and dunking. In a small YouTube-8M experiment, the model reached 71.6% training accuracy after one epoch.

<div class = "row">
<div class ="small-12 large-12 column">
    <figure>
        <img src="/images/projects/ViVit/model_plot.jpg" style="width:40%" alt="Architecture of the frame-based video vision transformer.">
        <figcaption>The model figure</figcaption>
    </figure>
</div>
</div>
