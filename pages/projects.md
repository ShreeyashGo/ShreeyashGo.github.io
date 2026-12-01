---
layout: project_landing
title: "Projects"
meta_description: "Selected projects by Shreeyash Gowaikar on AI reliability, responsible AI, and computer vision."
teaser: "Research and engineering projects on making AI systems easier to understand, evaluate, and trust."
permalink: "/projects/"
header: no

project_groups:
  - id: agents-and-language-models
    title: Agents & language models
    projects:
      - title: Diagnosing failures in production AI agents
        url: /projects/agent-failure-analysis/
        year: 2026
        image: /images/doordash-failure-mining.webp
        diagram: true
        remove_black_background: true
        description: Built and evaluated a prototype that traces production agent failures back to their evidence.
        tags: [DoorDash, Agent reliability]

      - title: Selective behavioral control in language models
        url: /projects/behavioral-control/
        year: 2026
        ongoing: true
        image: /images/gt_logo.webp
        mark: true
        description: Exploring how to change specific model behaviors while preserving broader capabilities.
        tags: [Georgia Tech, Thesis in progress]

      - title: COSMIR
        url: /projects/cosmir/
        year: 2025
        image: /images/projects/cosmir-workflow.png
        diagram: true
        description: Co-developed a shared-memory framework for reasoning over long documents.
        tags: [Microsoft Research, Long-context reasoning]

      - title: Engineering diagrams from text
        url: /projects/engineering-diagrams/
        year: 2025
        image: /images/projects/pid-example.png
        diagram: true
        description: Built a prototype that turns natural-language descriptions into editable piping and instrumentation diagrams.
        tags: [Microsoft Research, P&IDs]

      - title: ANALOGICAL
        url: /projects/analogical/
        year: 2023
        image: /images/projects/analogical-taxonomy.png
        diagram: true
        description: Helped benchmark how language models recognize analogies in text.
        tags: [Language models, Benchmarking]

  - id: responsible-ai
    title: Responsible AI & public spaces
    projects:
      - title: From Efficiency to Equity
        url: /projects/preference-fairness/
        year: 2025
        image: /images/projects/preference-voting-patterns.png
        diagram: true
        description: Studied how evenly preference models perform across the people whose preferences they learn.
        tags: [Preference learning, Fairness]

      - title: AI for Public Spaces
        url: /projects/ai4public/
        year: 2024
        image: /images/projects/ai4public/results.jpg
        description: Co-designed a street-view dataset that captures different perspectives on public space quality.
        tags: [AI-EDI-SPACE, Computer vision]

  - id: computer-vision-and-ml
    title: Computer vision & machine learning
    projects:
      - title: Micro-expression analysis
        url: /projects/microExp/
        year: 2023
        year_note: Added
        image: /images/projects/MicroExp/cover.jpg
        description: Tested image-to-video transfer learning to classify brief facial movements.
        tags: [Vision transformers, Transfer learning]

      - title: Image inpainting
        url: /projects/inpainting/
        year: 2022
        image: /images/projects/Inpainting/results.jpg
        description: Tested a partial-convolution U-Net for restoring damaged regions of mural images.
        tags: [U-Net, Image restoration]

    experiments:
      - title: Video vision transformer
        url: /projects/vivit/
        year: 2022
        image: /images/projects/ViVit/thumbn.jpg
        description: Prototyped a video transformer that processes individual frames to study temporal learning.
        tags: [Video, Vision transformers]

      - title: Image super-resolution
        url: /projects/superRes/
        year: 2022
        image: /images/projects/SuperRes/thumbn.jpg
        description: Compared learned image upsampling with bicubic and Lanczos interpolation.
        tags: [Super-resolution, Image processing]

      - title: Bayesian neural network
        url: /projects/bayesNN/
        year: 2022
        image: /images/projects/Bayesthumbn.jpg
        description: Used a Bayesian neural network and Metropolis–Hastings sampling to model noisy XOR.
        tags: [Bayesian ML, MCMC]
---
