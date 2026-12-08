---
permalink: /laip/
title: ""
author_profile: true
redirect_from: 
  - /md/
  - /markdown.html
---

<img src="/images/laip_logo-3.svg" alt="LAIP — Laboratory of AI for Physics">

_AI for Physics - Make Physics Great Again_

__New version of the LAIP-site can be found here [https://laip-science.org/](https://laip-science.org/)__

* _We work on applications of AI techniques in the physics of fluids, nuclear and particle physics, and supergravity._
* In particular, we focus on the development of:
    * Deep learning models for studies of porous media
    * Machine learning models for Monte Carlo simulations of neutrino-nucleus scattering
    * Bayesian methods for the analysis of electron and neutrino scattering data
    * Hopfield-like models
    * PINN in the Bayesian approach
* [The list of papers obtained within the initiative](https://kgraczyk.github.io/dlphysics/)

======

Seminar: Fridays, 10:15, room 416

---

___2026/2027___

* 30.11.2026 (this time Monday, 12:00)
  * title __Basics of AAE__, speaker Adrian Fernandez Duro
    **Abstract:** Introduction to Adversarial AutoEncoders.



* 23.10.2026 (this time 14:45)
  * title __A.I. Generative Models for Realistic Neutrino Simulation__, speaker dr Luis Bonilla
 
      **Abstract:** Precise measurements of neutrino oscillations will be used to probe physics beyond the Standard Model, but they rely on accurate models of neutrinos interactions with atomic nuclei — a notoriously difficult problem. We present an alternative approach: an A.I.-based event generator that learns neutrino–nucleus interactions from Monte Carlo simulation that later can be fine-tuned directly on experimental cross-section measurements. We show that a model calibrated on MicroBooNE data not only improves its description of observables it was never trained on but also remains consistent with measurements from a different neutrino beam. This opens a new route toward experiment-constrained interaction models that are portable across detectors and neutrino sources — a key ingredient for the next generation of long-baseline neutrino experiments such as DUNE and Hyper-Kamiokande.
 

* 16.10.2026 (this time 13:30)
  * title: __Computational Modelling with Single Prompts__, speaker dr hab. Maciej Matyka
    
      **Abstract:** Regardless of how we look at AI large language models (LLMs) - as a massive collection of data from which we can cleverly extract information, as an assistant who can perform simple tasks for us and write simple codes, or perhaps as a machine that randomly selects words, in a sense guided by what it have had has seen in the past - we are undoubtedly witnessing, and taking part, in a revolution in theoretical and computational sciences. In the talk, I will discuss selected aspects of using modern large language models and agentic systems, such as ChatGPT or Claude. I will develop the concept of a single prompts developed in my recent book [1] and use it to generate computer code for dozens of models across computational physics, statistical physics, computational fluid dynamics, far beyond [1]. I will illustrate the presentation with practical examples from statistical and soft-matter physics and include results from students in the modelling class, that I taught.

___2025/2026___


* 12.06.2026 (this time 11:05)
  * title: __Feature-based approach to classification of anomalous diffusion__, speaker dr hab. Janusz Szwabiński (PWr.)
    
    **Abstract:** The most popular method to identify the class of a single-particle tracking trajectory is based on the mean-square displacement (MSD).
However, due to its known limitations, several other approaches have already been proposed. With recent advances in algorithms and
developments in modern hardware, there is growing interest in machine-learning approaches to the classification of diffusion modes.
Among the available algorithms, deep neural networks seem particularly important, as they already constitute the state-of-the-art
classification methods in many domains. However, the traditional feature-based methods may still be worth considering, since they are
usually easier to interpret and work better on small data.

    In this talk, a feature-based algorithm will be adopted for the problem of trajectory classification. Different sets of features and
their impact on the performance of the classifier will be discussed. The resulting models will then be applied to real data for G
protein-coupled receptors and G proteins. Their results will be compared to recent statistical methods going beyond MSD.

* 29.05.2026
  * title: __Deep Generative Models for modeling neutrino interactions__, speaker Jan Szurczak
  
    **Abstract:** It has been shown that Generative Adversarial Network (GAN) models can be successful in simulating neutrino-carbon collisions. Those models belong to a broader family - Deep Generative Models. We investigate whether other models that belong to this group (Variational Autoencoders [VAE] and Normalizing Flow [NF] models in particular) are also suitable for this task.

    In this talk, I will present obtained NF and VAE models and compare their quality with the best of previously obtained GAN models.

* 15.05.2026
  * title: __Computer vision and deep learning for STM/EC-STM and LEED image analysis: from object detection to tracking in experimental image sequences__, speaker dr Rafał Lewandkow (IFD, UWr.)

    **Abstract:** In this talk, I will present ongoing work on applying computer vision and machine learning methods to image data acquired in STM/EC-STM and LEED experiments. The main challenge in these applications is the analysis of experimental data that are typically limited in size, noisy, variable in quality, and strongly dependent on measurement conditions.

    I will discuss three related directions: molecule detection in STM/EC-STM images, detection and tracking of nanoparticle evolution in EC-STM image sequences, and tracking of diffraction spots in LEED images. The presentation will deep learning-based methods, including object detection models and point or structure tracking methods for image sequences.

    The goal is to show how ML/CV methods can support scientific image analysis in cases where full automation is difficult, but well-designed computational tools can make the analysis more systematic, reproducible, and efficient.

* 17.04.2026:
  * title: __Generative adversarial networks as Monte Carlo simulation surrogate of electron-neutrino exclusive interactions at low energies__, speaker dr Luis Bonilla

* 10.04.2026:
  * title: __Quantum improved machine learning: a short tale on business and physics__, speaker dr Jakub Jankowski

* 06.03.2026:
  * title: __Neural Network Inference Using ONNX Runtime in C++__, speaker mgr Hemant Prasad

* 07.11.2025:
  * title: __AI in Physics__, speaker dr hab. K. Graczyk

* 17.10.2025:
  * title:  __Machine Learning Approach to Generating Neutrino Interactions__, speaker dr Luis Bonilla


---
___2024/2025___

* 11.04.2025:
  * title: __Automated Machine Learning and Interactive Apps from Notebooks – Tools for Physicists__, speaker: dr Piotr Płoński ([MLJAR](https://mljar.com), Inc.)
    
    **Abstract:** In this talk, I will show how physicists can use automated machine learning (AutoML) tools to quickly build models from data. I will present MLJAR-supervised – an open-source AutoML tool that automatically creates models, selects the best one, and generates easy-to-read reports.

    I will also introduce MLJAR Studio – a user-friendly IDE that combines code, data, and AI in one place. Finally, I will demonstrate Mercury – a tool that turns Jupyter Notebooks into interactive web apps that can be shared with others.

    The talk will be practical, based on real examples, and focused on tools that make everyday research work easier.

* 03.04.2025:
  * title: __Fluid flows with LLM's__, speaker: dr hab. M. Matyka


* 28.03.2025:
  * title: __AI in Academia cont.__, speaker: dr R. Durka


* 21.03.2025:
  * title: __Generative adversarial neural networks for simulating neutrino interactions__, speaker: dr L. Bonilla

    **Abstract:** We propose a new approach to simulate neutrino scattering events as an alternative to the standard Monte Carlo generator approach. Generative adversarial neural network (GAN) models are developed to simulate neutrino-carbon collisions in the few-GeV energy range. Two GAN models have been obtained: one simulating only quasielastic neutrino-nucleus scatterings and another simulating all interactions at given neutrino energy, trained on NuWro Monte Carlo simulation. The performance of both models has been assessed using two statistical metrics, and it is shown that both GAN models successfully reproduce the event distributions from the training data set.

* 07.03.2025:
  * title: __AI in Academia__, speaker: dr R. Durka

    **Abstract:** Artificial Intelligence (AI) has the potential to reshape teaching and scientific research. We will explore real-world applications of AI tools, from improving various academic aspects and optimizing workflows to enhancing scientific exploration. I will also highlight recent developments and features, including new tools like Canva, voice-enabled AI, autonomous AI agents, deep research, and recent reasoning models.

* 07.11.2024:
  * title: __AI okiem filozofa - nieco mniej konwencjonalnie__, speaker: dr Łukasz Mścisławski OP, Wroclaw University of Science and Technology

* 24.10.2024:
  * title: __Deep learning and Neutrino-Nucleus Scattering__, speaker: K. Graczyk

    
---
__2023/2024__


* 13.06.2024:
  * title: __Attention is all you need, transformer neural network basics__, speaker: B. Domański
   
* 06.06.2024:
  * title: __Diffusion Model for MC Simulations__, speaker: L. Bonilla

* 23.05.2024:
  * title: __Diffusion by Deep Learning__, speaker: D. Strzelczyk

* 16.05.2024:
  * title: __Empirical fits to inclusive electron-carbon scattering data obtained by deep-learning methods__, speaker: B. Kowal

* 09.05.2024:
  * title: __Image processing in associative memory. From Hopfield networks to HopfieldLayer__, speaker: B. Domański

* 25.04.2024:
  * title: __GANs for MC Generator of Events__, speaker: L. Bonilla

* 18.01.2024:
  * title: __Bayesian Neural Network C++ Library: Review__, speaker: C. Juszczak

* 30.11.2023:
  * title: __Hopfield model - neural network based associative memory__, speaker: B. Domański

* 09.11.2023:
  * title: __AI Feynman: A Physics-Inspired Method for Symbolic Regression__, speaker: R. Durka

* 26.10.2023:
  * title: __Physics Informed Neural Networks__, speaker: K. M. Graczyk
  
