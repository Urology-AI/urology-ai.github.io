---
layout: default
---

# Tewari Lab

Welcome to the Tewari Lab at the Icahn School of Medicine at Mount Sinai. We are a research lab focused on prostate cancer care, spanning pre-op risk prediction, robotic surgery, and post-op outcomes.

**Meetings:** The lab meets regularly at Mount Sinai to review project progress, discuss new research, and coordinate across the clinical and engineering sides of our work.

Meetings are open to students, trainees, and collaborators. We welcome beginners, practitioners, and researchers alike. Sessions typically cover project updates, clinical-research discussions, short technical tutorials, and coverage of the latest work in surgical AI and prostate cancer research.

## What do we do?

Our work spans two areas of AI in prostate cancer care:

**Clinical AI** — Tools that support decision-making before and after surgery, including risk calculators, individualized surveillance tracking, and 3D digital twin models for pre-operative planning.

**Surgical AI** — Computer vision and video understanding applied to robotic prostatectomy footage, including annotation platforms, phase recognition, and vision-language models for intraoperative analysis.

## Recent highlights

* **A shorter MRI for diagnosing prostate cancer.** The 22-center PRIME trial, which included Mount Sinai investigators, found that MRI without contrast was noninferior to the full scan for detecting clinically significant cancer. [*JAMA*, 2025](https://doi.org/10.1001/jama.2025.13722)
* **Ultrasound-guided nerve sparing.** In an interim analysis of our randomized SAFE trial, erectile function recovery at 6 months was not significantly different from standard robotic surgery. Exploratory results suggested earlier recovery with SAFE. [*European Urology Oncology*, 2026](https://doi.org/10.1016/j.euo.2026.07.015)
* **Priming the immune system before surgery.** In a 12-patient phase 1 trial, poly-ICLC injected into the tumor and muscle before prostatectomy caused no dose-limiting toxicity and increased immune cells in the tumor. [*Med*, 2025](https://doi.org/10.1016/j.medj.2025.100879)
* **Testing AI triage advice.** A structured evaluation of ChatGPT Health's triage recommendations, with collaborators across Mount Sinai. [*Nature Medicine*, 2026](https://doi.org/10.1038/s41591-026-04297-7)

[All publications →]({{ "/publications/" | relative_url }})

## How do we do it?

The lab is organized into three layers that work together:

**The data layer.** Handles clinical data collection and entry, cohort pulls from Mount Sinai's clinical databases, and creation of validation datasets for the lab's risk models. Every study, tool, and manuscript starts with this work.

**The machine learning layer.** Covers computer vision work on robotic prostatectomy videos and vision-language model work for surgical understanding, along with large language model work on clinical text.

**The software and infrastructure layer.** Turns the research into tools that surgeons and patients actually use, such as calculators and clinical tools, along with model validation and the data pipelines, storage, and access layers that tie everything together.

We use machine learning, computer vision, natural language processing, and deep learning across Python, JavaScript, SQL, and modern web stacks, running on Mount Sinai's Minerva HPC cluster with GPU compute.
