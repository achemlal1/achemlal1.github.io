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
* **Ph.D. in AI & data science for fuel cells**, CEA-LITEN / Université Grenoble Alpes, Grenoble, France — *since October 2025*
  * Deep learning to optimize the structure and architecture of gas diffusion layers (GDL) in PEM fuel cells
* **M.Sc. in Artificial Intelligence and Advanced Control for Energy**, Université de Perpignan Via Domitia, France — *2023–2025*
* **State Engineering Degree in Industrial Engineering**, Faculty of Science and Technology (FSTT), Tangier, Morocco — *2020–2024*
* **International Baccalaureate in Physics–Chemistry** (French option), Nador, Morocco — *2020*

Research and professional experience
======
* **PhD candidate — AI applied to fuel cells**, CEA-LITEN, Grenoble — *since October 2025*
  * Reinforcement learning, 3D CNNs and AI-based optimization of gas diffusion layers
  * 3D CNN surrogate models for anisotropic transport properties (permeability, diffusivity, electrical conductivity), pore-scale simulations, REV analysis, validation on X-ray tomography
* **Data scientist intern — Deep learning**, Stellantis, Carrières-sous-Poissy — *February–August 2025*
  * Modelling of high-voltage Li-ion batteries with physics-informed neural networks (PINN) to reduce computation time
* **Research intern — Signal processing (optical fibres)**, CNRS PROMES laboratory, Perpignan — *April–July 2024*
  * Advanced digital filtering (low-pass, moving average, Gaussian convolution, L1 trend filtering) for radiation-induced attenuation measurements
  * Signal-processing algorithms in Mathematica; benchmarking of computation methods
* **Introductory internship**, Standard Profil, Tangier — *June–August 2023*
  * Analysis and optimization of industrial processes; plastic injection projects with automotive customers

Selected projects
======
* **Reinforcement learning** (UPVD, 2024–2025): training a robot in a custom environment with a deep Q-network (DQN)
* **Electric-vehicle battery charging optimization** (UPVD, 2024): PID control and optimization algorithms to improve efficiency and battery lifetime (MATLAB/Simulink)
* **IT team, electric-vehicle project** (FSTT, 2023): machine-learning algorithms for image segmentation and autonomous navigation; CNN and RNN training

Skills
======
* **Programming**: Python (PyTorch, TensorFlow, Keras, scikit-learn, Pandas, NumPy), MATLAB/Simulink, Mathematica, C/C++, SQL, Java
* **AI & data**: deep learning, reinforcement learning, physics-informed neural networks, image processing, data analysis and visualization
* **Tools**: Git/GitHub, LaTeX/TikZ
* **Project management**: project and event management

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
* Arabic, French, English
