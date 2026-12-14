---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D. candidate, Université Grenoble Alpes / CEA-LITEN, Grenoble, France <!-- TODO: ajouter l'année de soutenance prévue -->
  * Thesis topic: AI & data science for fuel cells — deep learning to optimize the structure and architecture of gas diffusion layers (GDL) in PEM fuel cells
<!-- TODO: * M.Sc. in ..., Université ..., 20XX -->

Research experience
======
* PhD research, CEA-LITEN, Grenoble <!-- TODO: ajouter les dates (20XX – present) -->
  * Deep learning for GDL design optimization
  * 3D CNN surrogate models for anisotropic transport properties (permeability, diffusivity, electrical conductivity)
  * Pore-scale simulations, REV analysis, validation on X-ray tomography

Skills
======
* Programming: Python (PyTorch, NumPy, SciPy), Git
* Scientific computing: pore-scale simulation, 3D image processing
* Scientific writing: LaTeX, TikZ

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

Languages
======
* French, English <!-- TODO: compléter -->
