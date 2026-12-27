
# Spatial Reasoning in Vision-Language Models

Undergraduate Research Proposal | University of Texas at San Antonio | Fall 2026

## Overview

Vision-language models (VLMs) have demonstrated capabilities in interpreting visual and textual information. However, understanding the spatial relationships and chronological structure of software engineering diagrams remains challenging.

This research proposal investigates whether explicitly incorporating positional information improves the ability of vision-language models to correctly determine the chronological order of messages in UML sequence diagrams.

## Research Question

Does using vertical positions improve Llama 3.2 Vision’s
accuracy in determining message order in UML sequence
diagrams?

## Proposed Methodology

The study proposes two experimental approaches using Llama 3.2 Vision.

### 1. Direct-Order Approach

The model receives a UML sequence diagram as an image and is prompted to extract and list its messages in chronological order.

### 2. Position-Based Approach

The model receives a UML sequence diagram and its message labels in a neutral order. It is prompted to estimate the vertical position of each message.

The estimated positions are then sorted programmatically using Python to reconstruct the chronological message order.

### Proposed Dataset and Evaluation

- 300 synthetic UML sequence diagrams generated using PlantUML.
- Varying numbers of participants and messages.
- Evaluation of message extraction and chronological ordering accurac

## Research Materials

- [Research Proposal](https://drive.google.com/file/d/1_Mkuhw0FYzBvX-nivkykKYVNeUeiE4G1/view?usp=sharing)
- [Research Poster](https://drive.google.com/file/d/1TgAu05BYAdtGtZj3DTurcETzeEuP13Gf/view?usp=sharing)

## Technologies

- Llama 3.2 Vision
- Python
- PlantUML
- Vision-Language Models

## Research Status

This project was developed as an undergraduate research proposal for the CS-CURE course at the University of Texas at San Antonio during Fall 2026.

The research proposal was presented at the undergraduate research symposium. The experimental methodology, dataset generation strategy, and evaluation framework were designed as part of the proposal. The proposed experiments have not been conducted.