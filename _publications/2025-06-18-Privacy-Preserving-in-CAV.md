---
title: "Privacy-Preserving in Connected and Autonomous Vehicles Through Vision to Text Transformation"
collection: publications
category: preprints
permalink: /publication/2025-06-18-Privacy-Preserving-in-CAV
date: 2025-06-18
status: preprint
venue: "arXiv:2506.15854"
authors: "**Abdolazim Rezaei**, Mehdi Sookhak, Ahmad Patooghy, Shahab S. Band, Amir Mosavi"
excerpt: "Connected and autonomous vehicles depend on devices that process privacy-sensitive data, particularly AI-equipped roadside cameras used for applications such as violation detection. Face blurring and obfuscation leave individuals trackable through other features such as clothing. This paper introduces a privacy-preserving framework using feedback-based reinforcement learning and vision-language models to convert images into semantically equivalent textual descriptions, retaining scene-relevant information while preserving visual privacy. A hierarchical RL strategy iteratively refines the generated text for semantic accuracy and privacy. Evaluation shows Unique Word Count increasing by approximately 77% and Detail Density by around 50% relative to existing approaches."
figure: CAV_vision_to_text.png
figure_alt: "CAV vision-to-text diagram: a roadside image is described by a vision-language model, a PPO agent selects progressively finer prompts using a reward and retrieved feedback, and after three rounds the refined text goes to cloud analytics."
figure_caption: "<b>Method.</b> A vision-language model turns roadside images into scene descriptions. A PPO agent selects progressively more specific prompts over three rounds, guided by semantic relevance, a penalty for retaining reconstructable visual detail, and retrieval-augmented feedback. The refined text is sent to the cloud for transportation analysis."
links:
  - label: "arXiv:2506.15854"
    url: "https://arxiv.org/abs/2506.15854"
---
