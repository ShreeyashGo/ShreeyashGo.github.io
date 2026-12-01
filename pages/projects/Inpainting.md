---
layout: project_detail
title: "Image Inpainting Techniques for Cultural Heritage Preservation and Ancient Image Restoration"
subheadline: no
permalink: "/projects/inpainting/"
header: no
topic: computer-vision-and-ml
show_meta: True
categories:
    - project
tags: 
    - U-Nets
    - Computer Vision
    - Generative Networks
noindex: true
---

Wear and deterioration can leave parts of a historic mural unreadable even after it has been digitized. This project tests a partial-convolution U-Net for filling those gaps in a digital image. A mask marks the damaged area so the model can use intact pixels to predict the missing region. The examples below show how the model is applied and what the resulting fills look like.

Summer research internship at [CSIR-CEERI Pilani](https://www.ceeri.res.in/), supervised by Dr. Dhiraj Sangwan, Principal Scientist.

<div class = "row">
<div class ="small-5 large-5 column">
    <figure>
        <img src="/images/projects/Inpainting/Model.jpg" style="width:100%" alt="Workflow showing an image and mask as inputs to the inpainting model.">
        <figcaption>The Model and the workflow</figcaption>
    </figure>
</div>
<div class ="small-5 large-5 column">
    <figure>
        <img src="/images/projects/Inpainting/Arch.jpg" style="width:100%" alt="Partial-convolution U-Net architecture.">
        <figcaption>The PConv U-Net Architecture</figcaption>
    </figure>
</div>
</div>
<div class="row">
<div class ="small-5 large-5 column">
    <figure>
        <img src="/images/projects/Inpainting/pconv.jpg" style="width:100%" alt="Equation for a partial convolution, which uses the unmasked pixels.">
        <figcaption>The Partial Convolutional Layer Equation</figcaption>
    </figure>
</div>
<div class ="small-5 large-5 column">
    <figure>
        <img src="/images/projects/Inpainting/results.jpg" style="width:100%" alt="Sample images with missing regions filled by the inpainting model.">
        <figcaption>A few of our Results</figcaption>
    </figure>
</div>
</div>
